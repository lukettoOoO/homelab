# Quality of Service (QoS) (Part 2)

## Classification

- The purpose of QoS is to give certain kinds of network traffic priority over others during congestion
- **Classification** organizes network traffic (packets) into traffic classes (categories)
- Classification is fundamental to QoS; to give priority to certain types of traffic, you have to identify which types of traffic to give priority to
- There are many methods of classifying traffic; some examples:
  - An ACL: traffic which is permitted by the ACL will be given certain treatment, other traffic will not
  - **NBAR** (Network Based Application Recognition) performs a _deep packet inspection_, looking beyond the Layer 3 and Layer 4 information up to Layer 7 to identify the specific kind of traffic
  - In the Layer 2 and Layer 3 headers there are specific fields used for this puprose
- The **PCP** (Priority Code Point) field of the 802.1Q tag (in the Ethernet header) can be used to identify high/low priority traffic
  - Only when there is a dot1q tag!
- The **DSCP** (Differentiated Services Code Point) field of the IP header can also be used to identify high/low priority traffic

### PCP / CoS

![Ethernet 802.1Q PCP Field](ethernet_8021q_pcp.png)

- PCP is also known as CoS (Class of Service); its use is defined by IEEE 802.1p
- 3 bits = 8 possible values (2^3 = 8)

| PCP value | Traffic types         |
| :-------- | :-------------------- |
| **0**     | Best effort (default) |
| **1**     | Background            |
| **2**     | Excellent effort      |
| **3**     | Critical applications |
| **4**     | Video                 |
| **5**     | Voice                 |
| **6**     | Internetwork control  |
| **7**     | Network control       |

- 'Best effort' delivery means there is no guarantee that data is delivered or that it meets any QoS standard; this is regular traffic, not high-priority
- IP phones **mark** call signaling traffic (used to establish calls) as PCP3
- They **mark** the actual voice traffic as PCP5
- Because PCP is found in the dot1q header, it can only be used over the following connections:
  - trunk links
  - access links with a voice VLAN
- In the diagram below, traffic between R1 and R2, or between R2 and external destinations will not have a dot1q tag; so, traffic over those links PCP cannot be marked with a PCP value

![PCP Tagging Limitation](pcp_tagging_limitation.jpg)

### The IP ToS Byte

![IP Header ToS Byte and DSCP](ip_header_tos_dscp.jpg)

#### IP Precedence

- Standard IPP markings are similar to PCP:
  - 6 and 7 reserved for 'network control' traffic (ie. OSPF messages between routers)
  - 5 = voice
  - 4 = video
  - 3 = voice signaling
  - 0 = best effort
- With 6 and 7 reserved, 6 possible values remain
- Although 6 values is sufficient for many networks, the QoS requirements of some networks demand more flexibility

#### DSCP

- RFC 2474 (1998) defines the DSCP field, and other 'DiffServ' RFCs elaborate on its use
- With IPP updated to DSCP, new standard markings had to be decided upon
  - By having generally agreed upon standard markings for different kinds of traffic, QoS design & implementation is simplified, QoS works better between ISPs and enterprises, among other benefits
- You should be aware of the following standard markings:
  - Default Forwarding (DF): best effort traffic
  - Expedited Forwarding (EF): low loss/latency/jitter traffic (usually voice)
  - Assured Forwarding (AF) - A set of 12 standard values
  - Class Selector (CS) - A set of 8 standard values, provides backward compatibility with IPP

```cisco
R1(config)#class-map TEST
R1(config-cmap)#match dscp ?
  <0-63>   Differentiated services codepoint value
  af11     Match packets with AF11 dscp (001010)
  af12     Match packets with AF12 dscp (001100)
  af13     Match packets with AF13 dscp (001110)
  af21     Match packets with AF21 dscp (010010)
  af22     Match packets with AF22 dscp (010100)
  af23     Match packets with AF23 dscp (010110)
  af31     Match packets with AF31 dscp (011010)
  af32     Match packets with AF32 dscp (011100)
  af33     Match packets with AF33 dscp (011110)
  af41     Match packets with AF41 dscp (100010)
  af42     Match packets with AF42 dscp (100100)
  af43     Match packets with AF43 dscp (100110)
  cs1      Match packets with CS1(precedence 1) dscp (001000)
  cs2      Match packets with CS2(precedence 2) dscp (010000)
  cs3      Match packets with CS3(precedence 3) dscp (011000)
  cs4      Match packets with CS4(precedence 4) dscp (100000)
  cs5      Match packets with CS5(precedence 5) dscp (101000)
  cs6      Match packets with CS6(precedence 6) dscp (110000)
  cs7      Match packets with CS7(precedence 7) dscp (111000)
  default  Match packets with default dscp (000000)
  ef       Match packets with EF dscp (101110)
```

##### DF / EF

- **DF** (Default Forwarding):

![DSCP DF Binary](dscp_df_binary.png)

- **DF** is used for best-effort traffic
- The DSCP marking for DF is 0

- **EF** (Expedited Forwarding):

![DSCP EF Binary](dscp_ef_binary.png)

- **EF** is used for traffic that requires low loss/latency/jitter
- The DSCP marking for EF is 46

##### AF

- **AF** (Assured Forwarding) defines four traffic classes; all packets in a class have the same priority
- Within each class, there are three levels of _drop precedence_
  - Higher drop precedence = more likely to drop the packet during congestion

![DSCP AF Format](dscp_af_format.png)

![DSCP AF11 Example](dscp_af11_example.png)

![DSCP AF12 Example](dscp_af12_example.png)

![DSCP AF23 Example](dscp_af23_example.png)

![DSCP AF32 Example](dscp_af32_example.png)

![DSCP AF43 Example](dscp_af43_example.png)

![DSCP AF Matrix](dscp_af_matrix.jpg)

- Formula to convert from AF value to decimal DSCP value: 8X + 2Y

##### CS

- **CS** (Class Selector) defines eight DSCP values for backward compatibility with IPP
- The three bits that were added for DSCP are set to 0, and the original IPP bits are used to make 8 values

![DSCP Class Selector (CS)](dscp_class_selector.jpg)

#### RFC 4954

- RFC 4954 was developed with the help of Cisco to bring all of these values together and standardize their use
- The RFC offers many specific recommendations, but here are a few key ones:
  - Voice traffic: **EF**
  - Interactive video: **AF4x**
  - Streaming video: **AF3x**
  - High priority data: **AF2x**
  - Best effort: **DF**

## Trust Boundaries

- The _trust boundary_ of a network defines where devices trust/don't trust the QoS markings of received messages
- If the markings are trusted, the device will forward the message without changing the markings
- If the markings aren't trusted, the device will change the markings according to the configured policy

![QoS Trust Boundary](qos_trust_boundary.jpg)

- If an IP phone is connected to the switch port, it is recommended to move the trust boundary to the IP phones
- This is done via configuration on the switch port connected to the IP phone
- If a user marks their PC's traffic with a high priority, the marking will be changed (not trusted)

![QoS Trust Boundary at IP Phone](qos_trust_boundary_phone.jpg)

## Queuing / Congestion Management

- When a network device receives traffic at a faster rate than it can forward the traffic out of the appropiate interface, packets are placed in that interface's queue as they wait to be forwarded
- When the queue becomes full, packets that don't fit in the queue are dropped (tail drop)
- RED and WRED drop packets early to avoid tail drop
- An essential part of QoS is the use of multiple queues
  - This is where classification plays a role; the device can match traffic based on various factors (for example the DSCP marking in the IP header) and then place it in the appropiate queue
- However, the device is only able to forward one frame out of an interface at once, so a _scheduler_ is used to decide which queue traffic is forwarded from next
  - _Prioritization_ allows the scheduler to give certain queues more priority than others

![QoS Queuing and Scheduling](qos_queuing_scheduling.png)

- A common scheduling method is _weighted round-robin_
  - **round-robin** = packets are taken from each queue in order, cyclically
  - **weighted** = more data is taken from high priority queues each time the scheduler reaches the queue
- **CBWFQ** (Class-Based Weighted Fair Queuing) is a popular method of scheduling, using a weighted round-robin scheduler while guaranteeing each queue a certain percentage of the interface's bandwidth during congestion
- <u>Round-robin scheduling is not ideal for voice/video traffic</u>; even if the voice/video traffic receives a guaranteed minimum amount of bandwidth, round-robin can add delay and jitter because even the high priority queues have to wait their turn in the scheduler

![CBWFQ Bandwidth Guarantee](qos_cbwfq.png)

- **LLQ** (Low Latency Queuing) designates one (or more) queues as _strict priority queues_
  - This means that if there is traffic in the queue, the scheduler will <u>always</u> take the next packet from that queue until it is empty
- This is very effective for reducing the delay and jitter of voice/video traffic
- However, it has the downside of potentially starving other queues if there is always traffic in the designated strict priority queue
  - _Policing_ can control the amount of traffic allowed in the strict priority queue so that it can't take all of the link's bandwidth

![LLQ Strict Priority Queue](qos_llq_priority_queue.png)

## Shaping and Policing

- Traffic **shaping** and **policing** are both used to control tha rate of traffic
- **Shaping** buffers traffic in a queue if the traffic rate goes over the configured rate
- **Policing** drops traffic if the traffic rate goes over the configured rate (policing also has the option of re-marking the traffic instead of dropping it)
  - 'Burst' traffic over the configured rate is allowed for a short period of time
  - This accomodates data applications which typically are 'bursty' in nature; instead of a constant stream of data, they send data in bursts
  - The amount of burst traffic allowed is configurable
- In both cases, classification can be used to allow for different rates for different kinds of traffic
- Why would you want to limit the rate traffic is sent/received?

![Shaping vs Policing](qos_shaping_vs_policing.jpg)

## Quiz

1. Which of the following CoS markings are consistent with standard practice?

_b) Best effort = CoS 0_
_d) Voice = CoS 5_
_e) Video - CoS 4_

2. What bit pattern would you find in the DSCP field of a packet marked as EF?

_d) 101 110_

3. Which of the following AF markings provides the best service?

_b) AF41_

4. Which of the following statements represents general best practice regarding QoS?

_a) Trust markings from IP phones. Don't trust markings from PCs._

5. Which of the following creates a strict priority queue for data that requires low delay/jitter/loss?

_b) LLQ_

6. Which of the following does RED and WRED address?

_d) tail drop_
