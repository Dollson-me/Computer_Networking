# Commands Reference

[Indeks](../index.md) · [Oryginalne sesje](original-commands.md)

Kliknij rozdział, aby zobaczyć znaczenie, parametry i konfiguracje.

| Kategoria | Polecenia | Dokumentacja |
|---|---|---|
| Windows / Linux | `ipconfig`, `ipconfig /all`, `ipconfig /?`, `ipconfig /release`, `ipconfig /renew`, `ipconfig /flushdns`, `ping`, `tracert`, `nslookup`, `arp -a`, `arp -d`, `netstat -ab`, `netsh interface ip show config`, `netsh interface ip set address`, `route print`, `route add`, `route delete`, `ifconfig`, `ip addr`, `ip route` | [Rozdział](../01-introduction/index.md) |
| IOS CLI | `?`, `enable`, `conf t`, `hostname`, `username`, `enable password`, `banner motd`, `line console 0`, `login local`, `service password-encryption`, `logging synchronous`, `show running-config`, `copy running-config startup-config`, `show startup-config`, `show interfaces`, `show mac-address-table`, `show version`, `show flash`, `copy running-config tftp`, `copy flash tftp`, `copy tftp flash`, `boot system`, `reload` | [Rozdział](../03-switch-ios/index.md) |
| Port Security / SSH | `switchport port-security`, `switchport port-security maximum`, `switchport port-security mac-address`, `sticky`, `violation`, `show port-security`, `show port-security address`, `show interfaces status`, `ip domain-name`, `crypto key generate rsa`, `line vty 0 15`, `transport input ssh`, `ip ssh version 2`, `show ip ssh`, `show ssh`, `ssh -l` | [Rozdział](../04-switch-security/index.md) |
| Adresacja i interfejs | `interface`, `ip address`, `no shutdown`, `shutdown`, `interface vlan 1`, `ip default-gateway`, `show ip interface brief`, `show ip route connected`, `ipv6 unicast-routing`, `ipv6 address`, `show ipv6 interface brief`, `show ipv6 route` | [Rozdział](../05-ip-routing/index.md) |
| Static | `ip route`, `no ip route`, `show ip route static`, `ipv6 route` | [Rozdział](../07-static-routing/index.md) |
| RIP / OSPF | `router rip`, `version 2`, `network`, `no auto-summary`, `passive-interface`, `default-information originate`, `router ospf 1`, `router-id`, `auto-cost reference-bandwidth`, `show ip protocols`, `show ip route rip`, `show ip route ospf`, `show ip ospf interface`, `show ip ospf neighbor` | [Rozdział](../08-dynamic-routing/index.md) |
| VLAN / Trunk | `vlan`, `name`, `interface range`, `switchport mode access`, `switchport access vlan`, `switchport mode trunk`, `switchport trunk native vlan`, `switchport nonegotiate`, `show vlan brief`, `show interfaces switchport`, `show interfaces trunk`, `encapsulation dot1Q` | [Rozdział](../09-vlan-trunk/index.md) |
| Operations | `show cdp neighbors detail`, `show lldp neighbors detail`, `cdp run`, `lldp run`, `logging host`, `logging trap debugging`, `debug ip icmp`, `undebug all`, `ntp server`, `service timestamps log datetime msec`, `show clock`, `show ntp associations` | [Rozdział](../10-troubleshooting/index.md) |
| ACL | `access-list`, `ip access-list standard`, `ip access-list extended`, `permit`, `deny`, `host`, `any`, `eq`, `ip access-group`, `show access-lists` | [Rozdział](../11-acl/index.md) |
| DHCP / NAT | `ip dhcp excluded-address`, `ip dhcp pool`, `network`, `default-router`, `dns-server`, `domain-name`, `lease`, `ip helper-address`, `ip address dhcp`, `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict`, `ip nat inside`, `ip nat outside`, `ip nat inside source static`, `ip nat pool`, `overload`, `show ip nat translations`, `show ip nat statistics` | [Rozdział](../12-infrastructure/index.md) |
