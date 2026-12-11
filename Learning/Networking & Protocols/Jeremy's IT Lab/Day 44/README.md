# NAT (Part 1)

## Private IPv4 Addresses (RFC 1918)

- IPv4 doesn't provide enough addresses for all devices that need an IP address in the modern world
- The long-term solution is to switch to IPv6
- There are three main short-term solutions:
  1. CIDR
  2. Private IPv4 addresses
  3. NAT
- RFC 1918 specifies the following IPv4 address ranges as private:

![Private IPv4 Address Ranges](private_ipv4_ranges.jpg)

- You are free to use these addresses in your networks; they don't have to be globally unique

![Private IP Problems](private_ip_problems.jpg)

## Network Address Translation (NAT)

- Network Address Translation (NAT) is used to modify the source and/or destination IP addresses of packets
- There are various reasons to use NAT, but the most common reason is to allow hosts with private IP addresses to communicate with other hosts over the internet

![NAT Translation Overview](nat_translation_overview.jpg)

### Static NAT

- **Static NAT** involves statically configuring one-to-one mappings of private IP addresses to public IP addresses
- An _inside local_ IP address is mapped to an _inside global_ IP address
  - **Inside Local** = The IP address of the the _inside_ host, from the perspective of the local network
    \*the IP address actually configured on the inside host, usually a private address
  - **Inside Global** = The IP address of the _inside_ host, from the perspective of _outside_ hosts
    \*the IP address of the inside host <u>after NAT</u>, usually a public address

![Static NAT Inside and Outside](static_nat_inside_outside.jpg)

![Static NAT PC2](static_nat_pc2.jpg)

- **Static NAT** allows devices with private IP addresses to communicate over the Internet
- However, because it requires a one-to-one IP address mapping, it doesn't help preserve IP addresses

#### Static NAT Configuration

![Static NAT Configuration](static_nat_config.jpg)

#### `show ip nat translations`

- **Outside Local** = The IP address of the _outside_ host, from the perspective of the local network
- **Outside Global** = The IP address of the _outside_ host, from the perspective of the outside network

![Show IP NAT Translations](show_ip_nat_translations.jpg)

- **Inside/Outside** = Location of the host
- **Local/Global** = Perspective

#### `clear ip nat translation *`

```cisco
R1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
udp 100.0.0.1:56310    192.168.0.167:56310 8.8.8.8:53        8.8.8.8:53
--- 100.0.0.1          192.168.0.167      ---                ---
udp 100.0.0.2:62321    192.168.0.168:62321 8.8.8.8:53        8.8.8.8:53
--- 100.0.0.2          192.168.0.168      ---                ---

R1#clear ip nat translation *

R1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 100.0.0.1          192.168.0.167      ---                ---
--- 100.0.0.2          192.168.0.168      ---                ---
```

#### `show ip nat statistics`

```cisco
R1#show ip nat statistics
Total active translations: 2 (2 static, 0 dynamic; 0 extended)
Peak translations: 4, occurred 02:29:00 ago
Outside interfaces:
  GigabitEthernet0/0
Inside interfaces:
  GigabitEthernet0/1
Hits: 34  Misses: 0
CEF Translated packets: 30, CEF Punted packets: 4
Expired translations: 4
Dynamic mappings:

Total doors: 0
Appl doors: 0
Normal doors: 0
Queued Packets: 0
```

## Quiz

1. Which of the following commands will configure a static source NAT mapping of 192.168.10.10 to 203.0.113.10?

_d) `R1(config)# ip nat inside source static 192.168.10.10 203.0.113.10`_

2. You have configured the following command on R1:

```
R1(config)# ip nat inside source static 10.0.0.1 20.0.0.1
```

What will happen when you issue the following command on R1?

```
R1(config)# ip nat inside source static 10.0.0.2 20.0.0.1
```

_b) Only 10.0.0.1 will be translated to 20.0.0.1._

3. Examine the following 'show' command output on R1.

```cisco
R1#show ip nat statistics
Total active translations: 7 (3 static, 4 dynamic; 0 extended)
```

How many actice translations will there be if you issue the **`clear ip nat translation *`** command on R1?

_b) 3_

4. Which of the following are private IPv4 addresses? (select all that apply)

_a) 10.254.255.0_
_e) 172.20.2.3_
_f) 10.11.12.13_

5. Examine the packet flow below as PC1 pings 8.8.8.8 and receives a reply. Identify each of the following addresses in this situation, from R1's perspective:

_Outside Global: 8.8.8.8_
_Outside Local: 8.8.8.8_
_Inside Local: 172.20.0.101_
_Inside Global: 200.0.0.1_

![NAT Quiz 5](nat_quiz_5.jpg)

6. You issue the **`show ip nat translations`** command on RouterA and receive the following partial output:

```cisco
Pro Inside global      Inside local       Outside local      Outside global
udp 192.0.2.7:49713    10.20.30.55:49713  203.0.113.9:69     203.0.113.9:69
tcp 192.0.2.8:49716    10.20.30.32:49716  203.0.113.13:23    203.0.113.13:23
```

_e) 10.20.30.55_
