# NAT (Part 2)

## Static NAT

- **Static NAT** involves statically configuring one-to-one mapppings of private IP addresses to public IP addresses
- When traffic from the internal host is sent to the outside network, the router will translate the source address
- However, this one-to-one mapping also allows external hosts to access the internal host via the inside global address

![Static NAT Review](static_nat_review.jpg)

## Dynamic NAT

- In **dynamic NAT**, the router dynamically maps _inside local_ addresses to _inside global_ addresses as needed
- An ACL is used to identify which traffic should be translated
  - If the source IP is **permitted** by the ACL, the source IP will be translated
  - If the source IP is **denied** by the ACL, the source IP will NOT be translated; \*the traffic will NOT be dropped!
- A NAT pool is used to define the available _inside global_ addresses

![Dynamic NAT Overview](dynamic_nat_overview.jpg)

- Althouth they are dynamically assigned, the mappings are still one-to-one (one _inside local_ IP address per _inside global_ IP address)
- If there aren't enough _inside global_ IP addresses available (=all are currently being used), it is called 'NAT pool exhaustion'
  - If a packet from another inside host arrives and needs NAT but there are no available addresses, the router will drop the packet
  - The host will be unable to access outside networks until one of the _inside global_ IP addresses becomes available
  - Dynamic NAT entries will time out automatically if not used, or you can clear them manually

### NAT Pool Exhaustion

![NAT Pool Exhaustion](dynamic_nat_pool_exhaustion.jpg)

### Dynamic NAT Configuration

![Dynamic NAT Configuration](dynamic_nat_config.jpg)

```cisco
R1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
icmp 100.0.0.1:3       192.168.0.167:3    8.8.8.8:3          8.8.8.8:3
udp 100.0.0.1:58685    192.168.0.167:58685 8.8.8.8:53        8.8.8.8:53
--- 100.0.0.1          192.168.0.167      ---                ---
icmp 100.0.0.2:3       192.168.0.168:3    8.8.8.8:3          8.8.8.8:3
udp 100.0.0.2:49536    192.168.0.168:49536 8.8.8.8:53        8.8.8.8:53
--- 100.0.0.2          192.168.0.168      ---                ---

! below is about 1 minute later

R1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
--- 100.0.0.1          192.168.0.167      ---                ---
--- 100.0.0.2          192.168.0.168      ---                ---
```

```cisco
R1#show ip nat statistics
Total active translations: 6 (0 static, 6 dynamic; 4 extended)
Peak translations: 6, occurred 00:00:30 ago
Outside interfaces:
  GigabitEthernet0/0
Inside interfaces:
  GigabitEthernet0/1
Hits: 32  Misses: 0
CEF Translated packets: 20, CEF Punted packets: 12
Expired translations: 0
Dynamic mappings:
-- Inside Source
[Id: 1] access-list 1 pool POOL1 refcount 6
 pool POOL1: netmask 255.255.255.0
        start 100.0.0.0 end 100.0.0.255
        type generic, total addresses 256, allocated 2 (0%), misses 0
[output omitted]
```

## PAT (NAT Overload)

- **PAT** (aka **NAT overload**) translates both the IP address and the port number (if necessary)
- By using a unique port number for each communication flow, a single public IP address can be used by many different internal hosts (port numbers are 16 bits = over 65000 available port numbers)
- The router will keep track of which _inside local_ address is using which _inside global_ address and port
- Because many inside hosts can share a single public IP, PAT is very useful for preserving public IP addresses, and it is used in networks all over the world

![PAT (NAT Overload) Overview](pat_overload_overview.jpg)

### PAT Configuration (pool)

![PAT Pool Configuration](pat_pool_config.jpg)

```cisco
R1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
udp 100.0.0.1:63925    192.168.0.167:63925 8.8.8.8:53        8.8.8.8:53
udp 100.0.0.1:59549    192.168.0.168:59549 8.8.8.8:53        8.8.8.8:53
R1#show ip nat statistics
Total active translations: 2 (0 static, 2 dynamic; 2 extended)
Peak translations: 2, occurred 00:00:03 ago
Outside interfaces:
  GigabitEthernet0/0
Inside interfaces:
  GigabitEthernet0/1
Hits: 4  Misses: 0
CEF Translated packets: 0, CEF Punted packets: 4
Expired translations: 0
Dynamic mappings:
-- Inside Source
[Id: 3] access-list 1 pool POOL1 refcount 2
 pool POOL1: netmask 255.255.255.0
        start 100.0.0.0 end 100.0.0.3
        type generic, total addresses 4, allocated 1 (25%), misses 0
```

### PAT Configuration (interface)

![PAT Interface Configuration](pat_interface_config.jpg)

![PAT Interface Packet Flow](pat_interface_packet_flow.jpg)

```cisco
R1#show ip nat translations
Pro Inside global      Inside local       Outside local      Outside global
udp 203.0.113.1:65205  192.168.0.167:65205 8.8.8.8:53        8.8.8.8:53
udp 203.0.113.1:59641  192.168.0.168:59641 8.8.8.8:53        8.8.8.8:53
R1#show ip nat statistics
Total active translations: 2 (0 static, 2 dynamic; 2 extended)
Peak translations: 2, occurred 00:36:30 ago
Outside interfaces:
  GigabitEthernet0/0
Inside interfaces:
  GigabitEthernet0/1
Hits: 12  Misses: 0
CEF Translated packets: 0, CEF Punted packets: 12
Expired translations: 4
Dynamic mappings:
-- Inside Source
[Id: 4] access-list 1 interface GigabitEthernet0/0 refcount 2
```

## Quiz

1. Which of the following NAT types best fulfills the goal of preserving public IPv4 addresses?

_d) NAT Overload_

2. Which of the following dynamic NAT configurations will translate inside local addresses from 172.16.1.0/24 to addresses from the subnet 203.0.113.0/25?

_b)_

```cisco
access-list 1 permit 172.16.1.0 0.0.0.255
ip nat pool POOL1 203.0.113.0 203.0.113.127 netmask 255.255.255.128
ip nat inside source list 1 pool POOL1
interface g0/0
ip nat inside
interface g0/1
ip nat outside
```

3. Dynamic NAT is configured on R1 and a pool of 10 inside global addresses is specified. Currently, all 10 addresses are being used by inside hosts, but another inside host attempts to send a packet over the Internet. What does R1 do with this packet?

_b) It discards the packet._

4. Which of the following dynamic NAT configurations will translate inside local addresses from 10.0.1.0/27 to use the IP address of the router's G0/1 interface?

_a)_

```cisco
access-list 1 permit 10.0.1.0 0.0.0.31
ip nat inside source list 1 interface gigabitethernet0/1 overload
interface g0/0
ip nat inside
interface g0/1
ip nat outside
```

5. After specifying the inside and outside NAT interfaces, you issue the following commands on R1. What will happen to hosts from the 192.168.1.0/24 subnet?

```cisco
access-list 1 permit 10.0.1.0 0.0.0.255
access-list 1 deny 192.168.1.0 0.0.0.255
ip nat pool POOL1 203.0.113.0 203.0.113.255 prefix-length 24
ip nat inside source list 1 pool POOL1
```

_c) The packets they send will not be translated by R1_

6. HostA is attempting to initiate an HTTP connection to HostB through a NAT router named RouterA.
   The devices use the following IP addresses:
   _ HostA: 10.1.7.7
   _ HostB: 192.0.2.28
   _ RouterA internal interface: 10.1.7.1
   _ RouterA external interface: 203.0.113.62
   Which of the following lines of output would you expect to be displayed when you issue the **`show ip nat translations`** command on RouterA? (select the best answer)

_c)_

```cisco
Pro Inside global      Inside local       Outside local      Outside global
tcp 203.0.113.62:49912 10.1.7.7:49912     192.0.2.28:80      192.0.2.28:80
```
