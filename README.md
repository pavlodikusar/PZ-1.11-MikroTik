# ПЗ 1.11. Налаштування мережевого екрану на маршрутизаторі MikroTik

Обладнання: MikroTik `M-R1` (RouterOS 7.17), комутатор Cisco `SW1`, віртуальні ПК `Admin-PC`, `User`, `Boss`, `AAA` (сервер), `Outside` (комп'ютер з боку зовнішньої мережі).

У лабораторії не було готового прикордонного маршрутизатора Cisco з VLAN для заміни, тому мережу побудовано одразу на MikroTik.

![Топологія](01-topology.jpg)

Рис. 1. Топологія мережі: ліворуч хмара NAT4 (вихід в Інтернет) і Outside, посередині M-R1, праворуч SW1, внизу зліва направо Admin-PC, User, Boss, AAA.

## Адресація

| VLAN | Призначення | Мережа | Вузол |
|---|---|---|---|
| 10 | Management | 10.10.10.0/24 | SW1 — 10.10.10.2 |
| 20 | Користувачі | 10.10.20.0/24 | User — .10 |
| 30 | Керівництво | 10.10.30.0/24 | Boss — .10 |
| 40 | Сервери | 10.10.40.0/24 | AAA — .10 |
| 50 | Адміністратор | 10.10.50.0/24 | Admin-PC — .10 |

Шлюз у кожній мережі — адреса `.1` на MikroTik. Зовнішній інтерфейс `ether1` отримує адресу по DHCP, `ether2` — trunk до `SW1`.

## Комутатор SW1

```
vlan 10,20,30,40,50
interface Ethernet0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50
interface Ethernet0/1
 switchport access vlan 50
interface Ethernet0/2
 switchport access vlan 20
interface Ethernet0/3
 switchport access vlan 30
interface Ethernet1/0
 switchport access vlan 40
interface Vlan10
 ip address 10.10.10.2 255.255.255.0
no ip routing
ip default-gateway 10.10.10.1
ip domain-name lab.local
crypto key generate rsa modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
```

![SW1](02-switch.jpg)

Рис. 2. VLAN і trunk на SW1; шлюз доступний, Інтернет з комутатора недоступний.

## Маршрутизатор M-R1

```
/interface bridge add name=br1 vlan-filtering=no
/interface bridge port add bridge=br1 interface=ether2
/interface bridge vlan add bridge=br1 tagged=br1,ether2 vlan-ids=10,20,30,40,50
/interface vlan add interface=br1 name=vlan10-mgmt vlan-id=10
/interface vlan add interface=br1 name=vlan20-users vlan-id=20
/interface vlan add interface=br1 name=vlan30-boss vlan-id=30
/interface vlan add interface=br1 name=vlan40-servers vlan-id=40
/interface vlan add interface=br1 name=vlan50-admin vlan-id=50
/interface bridge set br1 vlan-filtering=yes
/ip address add address=10.10.10.1/24 interface=vlan10-mgmt
/ip address add address=10.10.20.1/24 interface=vlan20-users
/ip address add address=10.10.30.1/24 interface=vlan30-boss
/ip address add address=10.10.40.1/24 interface=vlan40-servers
/ip address add address=10.10.50.1/24 interface=vlan50-admin
/interface list add name=WAN
/interface list add name=LAN
/interface list member add list=WAN interface=ether1
/interface list member add list=LAN interface=vlan10-mgmt
/interface list member add list=LAN interface=vlan20-users
/interface list member add list=LAN interface=vlan30-boss
/interface list member add list=LAN interface=vlan40-servers
/interface list member add list=LAN interface=vlan50-admin
/ip firewall nat add chain=srcnat action=masquerade out-interface-list=WAN
/ip firewall address-list add list=MGMT address=10.10.10.0/24
/ip firewall address-list add list=MGMT address=10.10.50.10
/ip firewall address-list add list=STAFF address=10.10.20.0/24
/ip firewall address-list add list=STAFF address=10.10.30.0/24
/ip firewall address-list add list=STAFF address=10.10.50.0/24
/ip service disable telnet,ftp,www,api,api-ssl
/ip neighbor discovery-settings set discover-interface-list=none
```

![M-R1](03-router.jpg)

Рис. 3. VLAN-інтерфейси, адреси, NAT і списки адрес.

## Правила файрвола

```
/ip firewall filter
add chain=input action=accept connection-state=established,related,untracked
add chain=input action=drop connection-state=invalid
add chain=input action=accept protocol=icmp in-interface-list=LAN
add chain=input action=accept protocol=tcp dst-port=22,8291 src-address-list=MGMT in-interface-list=LAN
add chain=input action=drop log=yes log-prefix=IN-DROP

add chain=forward action=accept connection-state=established,related
add chain=forward action=drop connection-state=invalid
add chain=forward action=drop in-interface-list=WAN connection-nat-state=!dstnat log=yes log-prefix=WAN-DROP
add chain=forward action=drop in-interface=vlan10-mgmt out-interface-list=WAN log=yes log-prefix=NET-NOINET
add chain=forward action=accept src-address=10.10.50.10 out-interface=vlan10-mgmt
add chain=forward action=accept src-address=10.10.50.10 out-interface=vlan40-servers
add chain=forward action=accept protocol=udp dst-port=1812,1813 in-interface=vlan10-mgmt dst-address=10.10.40.10
add chain=forward action=drop in-interface-list=LAN out-interface-list=LAN log=yes log-prefix=VLAN-DROP
add chain=forward action=accept protocol=tcp dst-port=80,443 src-address-list=STAFF out-interface-list=WAN
add chain=forward action=accept protocol=udp dst-port=53 src-address-list=STAFF out-interface-list=WAN
add chain=forward action=accept protocol=icmp src-address-list=STAFF out-interface-list=WAN
add chain=forward action=accept protocol=tcp dst-port=80,443,53 src-address=10.10.40.0/24 out-interface-list=WAN
add chain=forward action=accept protocol=udp dst-port=53 src-address=10.10.40.0/24 out-interface-list=WAN
add chain=forward action=accept protocol=icmp src-address=10.10.40.0/24 out-interface-list=WAN
add chain=forward action=drop log=yes log-prefix=FWD-DROP

add chain=output action=accept connection-state=established,related
add chain=output action=drop out-interface-list=WAN log=yes log-prefix=R1-NOINET
```

Адміністратор у завданні окремо не згаданий щодо Інтернету, тому для нього застосовано ті самі правила, що й для користувачів.

![Лічильники](04-counters.jpg)

Рис. 4. Лічильники правил після перевірки.

## Перевірка

![User](05-user.jpg)

Рис. 5. User: ping і TCP/443 проходять; TCP/8080, сервер з іншого VLAN і SSH на маршрутизатор заблоковані.

![Boss](06-boss.jpg)

Рис. 6. Boss: Інтернет доступний; VLAN користувачів і SSH на маршрутизатор заблоковані.

![AAA](07-aaa.jpg)

Рис. 7. Сервер: ping і TCP/53 проходять; TCP/8080 і VLAN користувачів заблоковані.

![Admin-PC](08-admin.jpg)

Рис. 8. Admin-PC: доступ до сервера, SSH на комутатор і маршрутизатор.

![Outside](09-outside.jpg)

Рис. 9. Ззовні локальна мережа і SSH маршрутизатора недоступні.

![Log](10-log.jpg)

Рис. 10. Заблоковані пакети в журналі M-R1.

З комутатора також виконано `traceroute` на порт UDP/1812 сервера AAA: правило «devices to AAA» порахувало 2 пакети (порти 1812 і 1813). Сервер AAA імітується віртуальним ПК, тому сама RADIUS-автентифікація не перевірялась. Сам маршрутизатор в Інтернет теж не виходить: `ping 8.8.8.8` повертає `packet rejected`.

## Висновок

На MikroTik налаштовано VLAN, NAT і stateful firewall. Доступ із зовнішньої мережі до локальної заборонений, керування по SSH дозволене лише з Management VLAN та Admin-PC, мережеві пристрої не мають виходу в Інтернет, взаємодія між VLAN заборонена, а користувачам і серверам дозволені тільки потрібні протоколи. У RouterOS немає неявної заборони, тому кожен ланцюжок закрито правилом `drop` в кінці.
