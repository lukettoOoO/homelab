# Quality of Service (QoS) (Part 1)

## IP Phones

- Traditional phones operate over the _public switched telephone network_ (PSTN)
- Sometimes this is called POTS (Plain Old Telephone Service)
- IP phones use VoIP (Voice over IP) technologies to enable phone calls over an IP network, such as the Internet
- IP phones are connected to a switch just like any other end host

![Cisco IP Phone](cisco_ip_phone.jpg)

![IP Phones Network Topology](ip_phones_network_topology.jpg)

- IP phones hava an internal 3-port switch
  - 1 port is the 'uplink' to the external switch
  - 1 port is the 'downlink' to the PC
  - 1 port connects internally to the phone itself
- This allows the PC and the IP phone to share a single switch port; traffic from the PC passes through the IP phone to the switch
- It is recommended to separate 'voice' traffic (from the IP phone) and 'data' traffic (from the PC) by placing them in separate VLANs
  - This can be accomplished using a _voice_ VLAN
  - Traffic from the PC will be untagged, but traffic from the phone will be tagged with a VLAN ID

![IP Phone Internal Switch](ip_phone_internal_switch.png)

### IP Phones / Voice VLAN

![Voice VLAN Configuration](voice_vlan_config.jpg)

- Although the interface sends/receives traffic from two VLANs, it is not considered a trunk port; it is considered an access port

```cisco
SW1#show interfaces trunk
SW1#
SW1#show interfaces g0/0 trunk

Port        Mode             Encapsulation  Status        Native vlan
Gi0/0       off              negotiate      not-trunking  1

Port        Vlans allowed on trunk
Gi0/0       10-11

Port        Vlans allowed and active in management domain
Gi0/0       10-11

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/0       10-11
```

---

![Data and Voice VLAN Topology](data_voice_vlan_topology.jpg)

## Power over Ethernet (PoE)

- PoE allows Power Sourcing Equipment (PSE) to provide power to Powered Devices (PD) over an Ethernet cable
- Typically the PSE is a switch and the PDs are IP phones, IP cameras, wireless access points, etc.
- The PSE receives AC power from the outlet, converts it to DC power, and supplies that DC power to the PDs

![PoE PSE and PD](poe_pse_pd.jpg)

- Too much eletrical current can damage elecrical devices
- PoE has a process to determine if a connected device needs power, and how much power it needs
  - When a device is connected to a PoE-enabled port, the PSE (switch) sends low power signals, monitors the response, and determines how much power the PD needs
  - If the device needs powe, the PSE supplies the power to allow the PD to boot
  - The PSE continues to monitor the PD and supply the required amount of power (but not too much!)
- _Power policing_ can be configured to prevent a PD from taking too much power
- **`power inline police`** configures power policing with the default settings: disable the port and send a Syslog message if a PD draws too much power
  - equivalent to **`power inline police action err-disable`**
  - the interface will be put in an 'error-disabled' state and can be re-enabled with **`shutdown`** followed by **`no shutdown`**
- **`power inline police action log`** does not shut down the interface if the PD draws too much power; it will restart the interface and send a Syslog message

```cisco
SW1# conf t
Enter configuration commands, one per line. End with CNTL/Z.
SW1(config)# int g0/0
SW1(config-if)# power inline police
SW1(config-if)# end
SW1# show power inline police g0/0
Available:800(w) Used:32(w) Remaining:768(w)
Interface Admin  Oper        Admin       Oper        Cutoff Oper
          State  State       Police      Police      Power  Power
--------- ------ ----------- ----------- ----------- ------ ------
Gi2/1     auto   on          errdisable  ok           17.2   16.7
```

```cisco
SW1# conf t
Enter configuration commands, one per line. End with CNTL/Z.
SW1(config)# int g0/0
SW1(config-if)# power inline police action log
SW1(config-if)# end
SW1# show power inline police g0/0
Available:800(w) Used:32(w) Remaining:768(w)
Interface Admin  Oper        Admin       Oper        Cutoff Oper
          State  State       Police      Police      Power  Power
--------- ------ ----------- ----------- ----------- ------ ------
Gi0/0     auto   on          log         ok           17.2   16.7
```

| Name                     | Standard #                  | Watts | Powered Wire Pairs |
| :----------------------- | :-------------------------- | :---- | :----------------- |
| Cisco Inline Power (ILP) | Made by Cisco, not standard | 7     | 2                  |
| PoE (Type 1)             | 802.3af                     | 15    | 2                  |
| PoE+ (Type 2)            | 802.3at                     | 30    | 2                  |
| UPoE (Type 3)            | 802.3bt                     | 60    | 4                  |
| UPoE+ (Type 4)           | 802.3bt                     | 100   | 4                  |

![PoE and Voice VLAN Topology](poe_voice_vlan_topology.jpg)

## Quality of Service (QoS)

- Voice traffic and data traffic used to use entirely separate networks
  - Voice traffic used the PSTN
  - Data traffic used the IP network (enterprise WAN, Internet, etc)
- QoS wasn't necessary as the different kinds of traffic didn't compete for bandwidth

![PSTN vs Enterprise IP WAN](pstn_vs_ip_wan.jpg)

- Modern networks are typically _converged networks_ in which IP phones, video traffic, regular data traffic, etc. all share the same IP network
- This enable cost savings as well as more advanced features for voice and video traffic, for example integrations with collaboration software (Cisco WebEx, Microsoft Teams, etc.)
- However, the different kinds of traffic now have to compete for bandwidth
- QoS is a set of tools used by network devices to apply different treatment to different packets

![Converged IP Network](converged_ip_network.jpg)

- QoS is used to manage the following characteristics of network traffic:
  1. **Bandwidth**
     - The overall capacity of the link, measured in bits per second (Kbps, Mbps, Gbps, etc.)
     - QoS tools allow you to reserve a certain amount of a link's bandwidth for specific kinds of traffic
       - For example: 20% voice traffic, 30% for specific kinds of data traffic, leaving 50% for all other traffic
  2. **Delay**
     - The amount of time it takes traffic to go from source to destination = **one-way delay**
     - The amount of time it takes traffic to go from source to destination and return = **two-way delay**

![One-Way and Two-Way Delay](qos_one_way_two_way_delay.png)

3. **Jitter**
   - The variation in one-way delay between packets sent by the same application
   - IP phones have a 'jitter buffer' to provide a fixed delay to audio packets
4. **Loss**
   - The % of packets sent that do not reach their destination
   - Can be caused by faulty cables
   - Can also be caused when a device's packet _queues_ get full and the device starts discarding packets

- The following standards are recommended for acceptable interactive audio (ie. phone call) quality:
  - **One-way dealy:** 150 ms or less
  - **Jitter:** 30 ms or less
  - **Loss:** 1% or less
- If these standards are not met, there could be a noticeable reduction in the quality of the phone call

### QoS - Queing

- If a network device receives messages faster than it can forward them out of the appropiate interface, the messages are placed in a queue
- By default, queued messages will be forwarded in a First In First Out (FIFO) manner
  - Messages will be sent in the order they are received
- If the queue is full new packets will be dropped
- This is called _tail drop_

![QoS Tail Drop](qos_tail_drop.jpg)

- **Tail drop** is harmful because it can lead to **TCP global synchronization** -**TCP sliding window:** - Hosts using TCP use the 'sliding window' increase/decrease the rate which they send traffic as needed - When a packet is dropped it will be re-transmitted - When a drop occurs, the sender will reduce the rate it sends traffic - It will then gradually increase the rate again
- When the queue fills up and **tail drop** occurs, all TCP hosts sending traffic will slow down the rate at which they send traffic
- They will all then increase the rate at which they send traffic, which rapidly leads to more congestion, dropped packets, and the process repeats again

![TCP Global Synchronization](tcp_global_synchronization.png)

- A solution to prevent tail drop and TCP global synchronization is **Random Early Detection** (RED)
- When the amount of traffic in the queue reaches a certain threshold, the device will start randomly dropping packets from select TCP flows
- Those TCP flows that dropped packets will reduce the rate at which traffic is sent, but you will avoid global TCP synchronization, in which ALL TCP flows reduce and then increase the rate of transmission at the same time in waves
- In standard RED, all kinds of traffic are treated the same
- An improved version, **Weighted Random Early Detection** (WRED), allows you to control which packets are dropped depending on the traffic class

## Quiz

1. Examine G0/0's interface configuration. Which of the following statements are true? (select two)

```cisco
SW1(config)#interface gigabitethernet0/0
SW1(config-if)#switchport mode access
SW1(config-if)#switchport voice vlan 99
```

_a) Voice traffic received by G0/0 should be tagged in VLAN 99_
_d) Data traffic received by G0/0 should be untagged_

2. You issue the **`power inline police`** command on a PoE-enabled switch port. What will happen if the connected device draws too much power from the switch?

_c) The interface will be err-disabled and a Syslog message will be generated._

3. Which of the following are recommended standards for acceptable interactive audio quality? (select three)

_b) Delay: 150 ms or less_
_c) Jitter: 30 ms or less_
_e) Loss: 1% or less_

4. Which of the following is a negative effect of tail drop?

_d) TCP global synchronization_

5. Which of the following is the default manner of forwarding queued packets?

_a) FIFO_

6. Which of the following is a congestion avoidance method that drops lower-priority packets if network congestion is detected?

_d) WRED_
