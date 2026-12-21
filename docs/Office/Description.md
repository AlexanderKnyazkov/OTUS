# Центральный офис

Центральный офис (AS 1001) — центральный узел сети. Он объединяет филиал 1 и филиал 2 через DMVPN, выходит в глобальную сеть через двух провайдеров (AS 101 и AS 301) и содержит основную пользовательскую и управляющую инфраструктуру.

| Узел | Роль |
|---|---|
| R14, R15 | Пограничные маршрутизаторы: eBGP с провайдерами, NAT, DMVPN-хабы, NTP-источники stratum 3 |
| R12, R13 | Магистральные маршрутизаторы, OSPF area 0 / area 10 |
| SW4, SW5 | Распределённые L3-коммутаторы: OSPF area 10, HSRP, DHCP |
| SW2, SW3 | Коммутаторы доступа (L2) |
| R19 | Изолированный сегмент в OSPF area 101 (totally stubby) |
| VPC1, VPC7 | Клиенты пользовательских VLAN 10 и 20 |

## 1. Применённые технологии

| Технология | Где | Назначение |
|---|---|---|
| OSPF (мультизонный, area 0/10) | R12–R15, SW4, SW5 | Внутренняя маршрутизация офиса |
| OSPF totally stubby (area 101) | R14, R19 | Изоляция сегмента R19 от внешних маршрутов |
| DMVPN (хаб) с NHRP и IPsec | R14, R15 | Туннельная связность с филиалами |
| eBGP с фильтрацией prefix-list | R14, R15 | Два uplink'а к AS 101 и AS 301 |
| IP SLA + track | R14, R15 | Контроль доступности провайдера для дефолта |
| Null0-маршруты | R14, R15 | Якори для анонса серых сетей через BGP |
| NAT (пулы, overload) | R14, R15 | Трансляция офисных сетей в «серый» блок |
| HSRP | SW4, SW5 | Резервирование шлюза пользовательских VLAN |
| EtherChannel (LACP) | SW4 ↔ SW5 | Агрегирование линков |
| DHCP (split-pool) | SW4, SW5 | Отказоустойчивая раздача адресов |
| Rapid-PVST+, portfast, bpduguard | SW2–SW5 | L2-уровень офиса |
| NTP (master stratum 3) | R14, R15 | Первичные источники времени всей сети |
| VLAN 99 | SW2–SW5 | Управление |

## 2. OSPF: архитектура зон

Внутри офиса применён мультизонный OSPF. Магистральные маршрутизаторы R12 и R13 соединены между собой и с пограничными R14/R15 линками в area 0; коммутаторы SW4/SW5 подключены в area 10 (ABR — R12 и R13, по два линка на каждый свитч).

```
R12:
interface Ethernet0/1
 ip address 10.20.46.1 255.255.255.0
 ip ospf network point-to-point
interface Ethernet0/2
 ip address 10.20.40.2 255.255.255.0
 ip ospf network point-to-point
interface Ethernet0/3
 ip address 10.20.42.2 255.255.255.0
 ip ospf network point-to-point
interface Ethernet1/0
 ip address 10.20.44.1 255.255.255.0
 ip ospf network point-to-point

router ospf 1
 router-id 10.20.255.12
 passive-interface Loopback0
 network 10.20.40.0 0.0.0.255 area 0
 network 10.20.42.0 0.0.0.255 area 0
 network 10.20.44.0 0.0.0.255 area 0
 network 10.20.45.0 0.0.0.255 area 10
 network 10.20.46.0 0.0.0.255 area 10
 network 10.20.255.12 0.0.0.0 area 0
```

Аналогично настроен R13 (10.20.41.2, 10.20.43.2, 10.20.44.2 — area 0; 10.20.47.0, 10.20.48.0 — area 10). На каждом транзитном интерфейсе задан режим `ip ospf network point-to-point`, что исключает выбор DR и ускоряет сходимость. У SW4/SW5 используется `passive-interface default` с явным выводом транзитных интерфейсов.

Сегмент R19 выделен в отдельную зону 101.

## 3. OSPF area 101: totally stubby

Зона 101 объявлена totally stubby на границе (R14) и обычной stub-зоной на внутреннем маршрутизаторе R19. R19 не получает внешних маршрутов: вся таблица заменяется единственным межзонным дефолтом от ABR.

```
R14:
router ospf 1
 area 101 stub no-summary
 network 10.20.49.0 0.0.0.255 area 101

R19:
router ospf 1
 area 101 stub
 network 10.20.32.0 0.0.0.255 area 101
 network 10.20.49.0 0.0.0.255 area 101
 network 10.20.255.19 0.0.0.0 area 101
```

Директива `stub no-summary` применяется только на ABR (R14), `stub` — на всех маршрутизаторах зоны (R19). За R19 остаётся единственная сеть 10.20.32.0/24, что оправдывает применение stub-архитектуры: таблица маршрутизации R19 сокращается до одной записи дефолта.

## 4. Дефолт в OSPF

R14 и R15 анонсируют дефолтный маршрут во внутренний OSPF с метрикой 20:

```
R14:
router ospf 1
 default-information originate metric 20
```

Именно этот дефолт доставляется по DMVPN в филиалы (R18, R28) и приходит от них как внешние маршруты EIGRP (D EX) — филиалы маршрутизируют трафик в офис на его основе.

## 5. DMVPN-хабы

R14 и R15 являются двумя хабами NBMA-сети DMVPN (`10.20.250.0/24`, network-id 1). Споуками выступают R18 (филиал 1, 10.20.250.18) и R28 (филиал 2, 10.20.250.28).

```
R14:
interface Tunnel0
 description dmvpn_hub1
 ip address 10.20.250.14 255.255.255.0
 no ip redirects
 ip mtu 1400
 ip nhrp map multicast dynamic
 ip nhrp map 10.20.250.15 198.51.100.15
 ip nhrp map multicast 198.51.100.15
 ip nhrp network-id 1
 ip nhrp redirect
 ip tcp adjust-mss 1360
 ip ospf network broadcast
 ip ospf priority 110
 tunnel source Loopback1
 tunnel mode gre multipoint
 tunnel protection ipsec profile prof_dmvpn
```

Пояснения по конфигурации:

- `ip nhrp map 10.20.250.15 198.51.100.15` — статическая NBMA-привязка второго хаба: туннельные адреса R14 и R15 связаны напрямую через host-маршруты (раздел 7), что образует резервирующую пару хабов;
- `ip nhrp map multicast dynamic` — динамическая регистрация споуков для рассылки мультикаста (OSPF hello);
- `ip nhrp redirect` — включение DMVPN Phase 3: споуки устанавливают прямые туннели между собой (shortcut) без транзита через хаб;
- `ip ospf network broadcast` с `priority 110` — R14 выступает DR в туннельной сети, R15 (priority 100) — BDR, споуки имеют priority 0 и не претендуют на выбор;
- `ip mtu 1400` и `adjust-mss 1360` — учёт инкапсуляции GRE+IPsec, исключающий фрагментацию;
- `tunnel source Loopback1` — в качестве NBMA-адреса используется Loopback1 (198.51.100.14/15), анонсируемый через BGP как внешне достижимый;
- `tunnel protection ipsec profile prof_dmvpn` — шифрование GRE-трафика (AES-256, SHA-HMAC, transport mode, PSK `dmvpn_lab_key`).

## 6. eBGP с провайдерами и фильтрация

Каждый пограничный маршрутизатор имеет собственный uplink: R14 — к AS 101 (R22), R15 — к AS 301 (R21). Между R14 и R15 настроен IBGP сессия через Loopback0 (`update-source Loopback0`, `next-hop-self`).

```
R14:
router bgp 1001
 network 198.51.100.0
 network 198.51.100.192 mask 255.255.255.240
 neighbor 10.20.255.15 remote-as 1001
 neighbor 10.20.255.15 update-source Loopback0
 neighbor 10.20.255.15 next-hop-self
 neighbor 172.30.40.1 remote-as 101
 neighbor 172.30.40.1 prefix-list offis_out out

ip prefix-list offis_out seq 5 permit 198.51.100.0/24
ip prefix-list offis_out seq 10 permit 198.51.100.192/28
ip prefix-list offis_out seq 15 permit 198.51.100.208/28
```

Анонсируются только «серые» префиксы офиса: агрегат /24 и собственный NAT-пул /28. Внутренние сети (10.20.0.0/16) наружу не выходят — они скрыты NAT. Аналогичный конфиг применён на R15 (uplink к 172.30.41.1, AS 301).

## 7. Статическая маршрутизация: SLA + track, Null0, host-маршруты

Статика офиса решает три задачи.

### 7.1. Дефолт с контролем доступности провайдера

```
R14:
track 1 ip sla 1 reachability
 delay down 10 up 10

ip sla 1
 icmp-echo 172.30.40.1 source-interface Ethernet0/2
 threshold 800
 timeout 1000
 frequency 3
ip sla schedule 1 life forever start-time now

ip route 0.0.0.0 0.0.0.0 172.30.40.1 track 1
```

Дефолт привязан к трекеру: зонд ICMP с частотой 3 с и порогом 800 мс контролирует доступность соседа-провайдера. При достижении провайдера по BGP, но отказе самого линка (eBGP-сессия может сохраняться дольше, чем работает канал) маршрут удаляется из RIB, не дожидаясь сходимости BGP. Задержки переключения (`delay down 10 up 10`) гасят «дребезг» при кратковременных потерях.

### 7.2. Null0-якоря для серых сетей

```
R14:
ip route 198.51.100.0 255.255.255.0 Null0
ip route 198.51.100.192 255.255.255.240 Null0
```

Команды `network` в BGP требуют наличия префикса в RIB. Null0-маршруты обеспечивают присутствие агрегата /24 и NAT-пула /28 без вывода пакетов «в никуда»: более специфичные реальные маршруты (host-маршруты, статика) всегда вытесняют Null0 при совпадении.

### 7.3. Host-маршруты до NBMA-адреса второго хаба

```
R14: ip route 198.51.100.15 255.255.255.255 10.20.50.2
R15: ip route 198.51.100.14 255.255.255.255 10.20.50.1
```

Loopback1 хабов совпадает с «серой» сетью, анонсируемой через BGP, поэтому без более специфичного маршрута трафик на NBMA-адрес соседа мог бы уйти во внешний путь через провайдера. Host-маршрут /32 направляет его по внутреннему линку R14–R15 (10.20.50.0/30).

## 8. NAT

```
R14:
ip nat pool pool_r14 198.51.100.200 198.51.100.207 netmask 255.255.255.240
ip nat inside source list offis_net pool pool_r14

ip access-list standard offis_net
 permit 10.20.0.0 0.0.255.255
```

Вся офисная адресация (10.20.0.0/16) транслируется в пул R14 (.200–.207) или R15 (.208–.223) в зависимости от исходящего пограничного маршрутизатора. Пулы не пересекаются, что исключает коллизии трансляций при работе через обоих провайдеров. Режим без overload (нет ключевого слова) — адреса выдаются из пула поэтапно; при исчерпании пулов применяется PAT-резервирование внутри пула.

## 9. HSRP и L2-уровень

На пользовательских VLAN 10 и 20 шлюз 10.20.30.1/10.20.31.1 резервируется протоколом HSRP. Активным для обеих групп является SW4 (приоритет 110), SW5 — резервным (105); `preempt` на обоих гарантирует возврат роли после восстановления.

```
SW4:
spanning-tree vlan 10,20,99 priority 4096

interface Vlan10
 ip address 10.20.30.2 255.255.255.0
 standby 10 ip 10.20.30.1
 standby 10 priority 110
 standby 10 preempt
interface Vlan20
 ip address 10.20.31.2 255.255.255.0
 standby 20 ip 10.20.31.1
 standby 20 priority 110
 standby 20 preempt
```

SW5 настроен аналогично с приоритетами 105 и STP-приоритетом 8192. Согласование ролей HSRP и STP (у активного HSRP-свитча минимальный STP-приоритет) исключает «непрямой» путь трафика через резервный свитч.

Между SW4 и SW5 настроен EtherChannel LACP:

```
SW4:
interface Port-channel1
 description int_sw5
 switchport trunk allowed vlan 10,20,99
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Ethernet0/2
 channel-group 1 mode active
interface Ethernet0/3
 channel-group 1 mode active
```

Режим `active` на обеих сторонах обеспечивает контроль согласования: однонаправленный линк не может быть ошибочно включён в канал.

## 10. DHCP: split-pool

Оба L3-свитча раздают адреса в одних и тех же сетях, но диапазоны разделены: SW4 выдаёт нижнюю половину (.10–.129), SW5 — верхнюю (.130–.254).

```
SW4:
ip dhcp excluded-address 10.20.30.1 10.20.30.9
ip dhcp excluded-address 10.20.30.130 10.20.30.254

ip dhcp pool vlan10
 network 10.20.30.0 255.255.255.0
 default-router 10.20.30.1
 dns-server 203.0.113.21
 lease 0 8
```

Адресация шлюза (.1), и адреса до .9 исключены. DNS-адреса — Loopback0 провайдеров (203.0.113.21 и .22), распределённые по VLAN. При отказе одного из свитчей клиенты, получившие адрес от работающего, сохраняют связность; диапазоны не пересекаются, конфликтов выданных адресов не возникает.

## 11. Коммутаторы доступа SW2/SW3

Коммутаторы доступа работают на L2: транки к SW4 и SW5 (VLAN 10, 20, 99), access-порты к VPC1/VPC7 с `portfast` и `bpduguard`:

```
SW3:
interface Ethernet0/0
 description to_sw4
 switchport trunk allowed vlan 10,20,99
 switchport trunk encapsulation dot1q
 switchport mode trunk
interface Ethernet0/2
 description VPC1
 switchport access vlan 10
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
interface Vlan99
 ip address 10.20.251.3 255.255.255.0

ip default-gateway 10.20.251.4
```

Портфаст переводит клиентский порт в состояние forwarding немедленно, bpduguard защищает от случайного подключения коммутационного оборудования в клиентский порт. Управление SW2/SW3 доступно только из VLAN 99, шлюзом выступает Vlan99 SW4 (10.20.251.4).

## 12. NTP

R14 и R15 являются первичными источниками времени (stratum 3, `ntp master 3`). Все устройства офиса, включая L2-свитчи и R19, синхронизируются с обоих хабов (резервирование пары NTP-серверов):

```
SW2/SW3/SW4/SW5:
ntp source Vlan99
ntp server 198.51.100.14 prefer
ntp server 198.51.100.15

R12/R13/R19:
ntp source Loopback0
ntp server 198.51.100.14 prefer
ntp server 198.51.100.15
```

Использование `ntp source` фиксирует исходящий адрес запросов — Vlan99 для свитчей (сеть 10.20.251.0/24 доступна хабам через OSPF) и Loopback0 для маршрутизаторов, что упрощает контроль на NTP-серверах и сохраняет идентичность источника независимо от исходящего интерфейса.

## 13. Сводная таблица статических маршрутов

| Устройство | Маршрут | Next-hop | Назначение |
|---|---|---|---|
| R14 | 0.0.0.0/0 | 172.30.40.1 (R22) | Основной uplink, привязан к track 1 (SLA-зонд ICMP) |
| R14 | 198.51.100.0/24 | Null0 | Якорь для BGP-анонса агрегата |
| R14 | 198.51.100.192/28 | Null0 | Якорь для анонса NAT-пула R14 |
| R14 | 198.51.100.15/32 | 10.20.50.2 (R15) | Host-маршрут до NBMA-адреса второго хаба |
| R15 | 0.0.0.0/0 | 172.30.41.1 (R21) | Основной uplink, привязан к track 1 |
| R15 | 198.51.100.0/24 | Null0 | Якорь для BGP-анонса агрегата |
| R15 | 198.51.100.208/28 | Null0 | Якорь для анонса NAT-пула R15 |
| R15 | 198.51.100.14/32 | 10.20.50.1 (R14) | Host-маршрут до NBMA-адреса первого хаба |

Резервирование пограничной пары: при отказе линка R14 (SLA-зонд теряет доступность 172.30.40.1) офисный трафик перенаправляется к R15 через внутренний OSPF/IBGP и выходит через uplink AS 301, и наоборот. Двойной NTP-master (R14/R15) и двойной DMVPN-хаб завершают отказоустойчивую конфигурацию офиса.