# Лаба: обычная маршрутизируемая фабрика
***Стэк технологий***

1) iBGP (full-mesh), VRF, VRRP, M-LAG
2) Сервер ubuntu: NetBox, netdisco, ixidized - в отдельном VRF-mgmt
3) Контейнеры **Arista cEOS**
4) Позже добавляем Zabbix


## Схема

![Схема LLD](topology2.drawio.png)

## IP-план
| Устройство | Интерфейс | Назначение | Адрес/сеть | VRF |
|---|---|---|---|---|
| **Core-1** | Loopback0 | Router-ID / BGP source | `172.16.16.1/32` | global |
| | Eth1 | к access-1 | `192.168.1.1/30` | global |
| | Eth2 | к access-2 | `192.168.1.5/30` | global |
| | Eth3 | К core-2 | `192.168.3.1/30` | global |
| **Core-2** | Loopback0 | Router-ID / BGP source | `172.16.16.2/32` | global |
| | Eth1 | к access-1 | `192.168.2.1/30` | global |
| | Eth2 | к access-2 | `192.168.2.5/30` | global |
| | Eth3 | К core-1 | `192.168.3.2/30` | global |
| **Access-1** | Loopback0 | Router-ID / BGP source | `172.20.20.1/32` | global |
| | Eth1 | к core-1 | `192.168.1.2/30` | global |
| | Eth2 | к core-2 | `192.168.2.2/30` | global |
| | Eth3-4 | MLAG peer-link (Port-Channel1) | L2 trunk, VLAN 4094 | — |
| | Vlan4094 | MLAG control SVI | `10.255.255.1/31` | global |
| | Vlan10 | ten_a VLAN10 gateway | `10.10.10.2/24`, VRRP VIP `10.10.10.1` | ten_a |
| | Vlan20 | ten_a VLAN20 gateway | `10.10.20.2/24`, VRRP VIP `10.10.20.1` | ten_a |
| | Vlan100 | ten_b VLAN100 gateway | `10.10.10.2/24`, VRRP VIP `10.10.10.1` | ten_b |
| | Vlan200 | ten_b VLAN200 gateway | `10.10.20.2/24`, VRRP VIP `10.10.20.1` | ten_b |
| | Eth5 | к серверу управления (LACP) | trunk, VLAN 300 | — |
| **Access-2** | Loopback0 | Router-ID / BGP source | `172.20.20.2/32` | global |
| | Eth1 | к core-1 | `192.168.1.6/30` | global |
| | Eth2 | к core-2 | `192.168.2.6/30` | global |
| | Eth3-4 | MLAG peer-link (Port-Channel1) | L2 trunk, VLAN 4094 | — |
| | Vlan4094 | MLAG control SVI | `10.255.255.0/31` | global |
| | Vlan10 | ten_a VLAN10 gateway | `10.10.10.3/24`, VRRP VIP `10.10.10.1` | ten_a |
| | Vlan20 | ten_a VLAN20 gateway | `10.10.20.3/24`, VRRP VIP `10.10.20.1` | ten_a |
| | Vlan100 | ten_b VLAN100 gateway | `10.10.10.3/24`, VRRP VIP `10.10.10.1` | ten_b |
| | Vlan200 | ten_b VLAN200 gateway | `10.10.20.3/24`, VRRP VIP `10.10.20.1` | ten_b |
| | Eth5 | к серверу управления (LACP) | trunk, VLAN 300 | — |
| **mgmt VRF** | Vlan300 | management gateway | `172.30.0.2/24` (access-1), `172.30.0.3/24` (access-2), VRRP VIP `172.30.0.1` | mgmt |
| **Server** | bond0 | dual-homed к access-1/2 | `172.30.0.10/24`, GW `172.30.0.1` | — |