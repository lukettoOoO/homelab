# DHCP Snooping

- DHCP snooping is a security feature of switches that is used to filter DHCP messages received on _untrusted ports_
- DHCP snooping only filters DHCP messages; non-DHCP messages aren't affected
- All ports are _untrusted_ by default
  - Usually, **uplink** ports are configured as _trusted_ ports, and **downlink** ports remain _untrusted_

![DHCP Snooping Trusted vs Untrusted Ports](dhcp_snooping_trusted_untrusted.jpg)

![DHCP Snooping Message Flow](dhcp_snooping_message_flow.jpg)

![DHCP Snooping Discard](dhcp_snooping_discard.jpg)

## DHCP Starvation

- An example of a DHCP-based attack is a **DHCP starvation** attack
- An attacker uses spoofed MAC addresses to flood DHCP Discover messages
- The target server's DHCP pool becomes full, resulting in a denial-of-service to other devices

![DHCP Starvation CHADDR](dhcp_exhaustion_chaddr.jpg)

## DHCP Poisoning (Man-in-the-Middle)

- Similar to ARP Poisioning, DHCP Poisoning can be used to perform a Man-in-the-Middle attack
- A spurious DHCP server replies to clients' DHCP Discover messages and assigns them IP addresses, but makes the client use the spurious server's IP as the default gateway (clients usually accept the first OFFER message they receive)
- This will cause the client to send traffic to the attacker instead of the legitimate default gateway
- The attacker can then examine/modify the traffic before forwarding it to the legitimate default gateway

![DHCP Spoofing Attack](dhcp_spoofing_attack.jpg)

![DHCP Spoofing MitM](dhcp_spoofing_mitm.jpg)

![DHCP Spoofing Traffic Flow](dhcp_spoofing_traffic_flow.jpg)

## DHCP Messages

- When DHCP Snooping filters messages, it differentiates between **DHCP Server** messages and **DHCP Client** messages
- Messages sent by **DHCP Servers**:
  - OFFER
  - ACK
  - NAK = Opposite of ACK, used to decline a client's REQUEST
- Messages sent by **DHCP Clients**:
  - DISCOVER
  - REQUEST
  - RELEASE = Used to tell the server that the client no longer needs its IP address
  - DECLINE = Used to decline the IP address offered by a DHCP server

## DHCP Snooping Operations

- If a DHCP message is received on a **trusted port**, forward it as normal without inspection
- If a DHCP message is received on an **unstrusted port**, inspect it and act as follows:
  - If it is a **DHCP Server** message, discard it
  - If it is a **DHCP Client** message, perform the following checks:
    - DISCOVER/REQUEST messages: Check if the frame's source MAC address and the DHCP message's CHADDR fields match; Match = forward, mismatch = discard
    - RELEASE/DECLINE messages: Check if the packet's source IP address and the receiving interface match the entry in the _DHCP Snooping Binding Table_; Match = forward, mismatch = discard
- When a client successfully leases an IP address from a server, create a new entry in the _DHCP Snooping Binding Table_

---

![DHCP Snooping Binding Table](dhcp_snooping_binding_table.jpg)

## DHCP Snooping Rate-Limiting

- DHCP snooping can limit the rate at which DHCP messages are allowed to enter an interface
- If the rate of DHCP messages crosses the configured limit, the interface is err-disabled
- Like with Port Security, the interface can be manually re-enabled, or automatically re-enabled with errdisable recovery

![DHCP Snooping Rate-Limiting](dhcp_snooping_rate_limiting.jpg)

![DHCP Rate-Limit ErrDisable Recovery](dhcp_rate_limit_errdisable_recovery.jpg)

## DHCP Option 82 (Information Option)

- Option 82, also known as the 'DHCP relay agent information option' is one of many DHCP options
- It provides additional information about which DHCP relay agent received the client's message, on which interface, in which VLAN, etc.
- DHCP relay agents can add Option 82 to messages they forward to the remote DHCP server
- With DHCP snooping enabled, by default Cisco switches will add Option 82 to DHCP messages they receive from clients, <u>even it the switch isn't acting as a DHCP relay agent</u>
- By default, Cisco switches will drop DHCP messages with Option 82 that are received on an untrusted port

![DHCP Option 82 Drop](dhcp_option_82_drop.jpg)

![DHCP Option 82 Router Drop](dhcp_option_82_router_drop.jpg)

![DHCP Option 82 Disabled](dhcp_option_82_disabled.jpg)

## Quiz

1. Which of the following DHCP message types will always be discarded if received on a DHCP snooping untrusted interface? (select three)

_c) NAK_
_d) OFFER_
_g) ACK_

2. Which of the following is NOT stored in the DHCP snooping binding database?

_d) Default gateway_

3. Which of the following are functions of DHCP snooping? (select two)

_a) Limiting the rate of DHCP messages_
_c) Filtering DHCP messages on untrusted ports_

4. When DHCP snooping inspects a DHCP DISCOVER message that arrives on an untrusted interface, what does it check? (select the two best answers)

_a) Source MAC address_
_b) CHADDR_

5. DHCP snooping rare-limiting is configured on SW1's G0/1 interface. What happens if DHCP messages are received on G0/1 at a rate faster than the configured limit?

_b) The interface will be disabled_

6. Which of the following Layer 2 attacks uses the MAC address of another known host on the network in order to bypass port security measures?

_e) MAC spoofing_
