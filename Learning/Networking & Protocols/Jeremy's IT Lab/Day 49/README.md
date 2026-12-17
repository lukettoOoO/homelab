# Port Security

- Port security is a security feature of Cisco switches
- It allows you to control which source MAC address(es) are allowed to enter the switchport
- If an unauthorized source MAC address enters the port, an action will be taken
  - The default action is to place the interface in an 'err-disabled' state

![Port Security Overview](port_security_overview.jpg)

![Port Security Err-Disabled](port_security_err_disabled.jpg)

![Port Security Err-Disabled PC1](port_security_err_disabled_pc1.jpg)

- When you enable port security on an interface with the default settings, one MAC address is allowed
  - You can configure the allowed MAC address manually
  - If you don't configure it manually, the switch will allow the first source MAC address that enters the interface
- You can change the maximum number of MAC addresses allowed
- A combination of manually configured MAC addresses and dynamically learned addresses is possible

![Port Security Max MACs](port_security_max_macs.jpg)

## Why port security?

- Port security allows network admins to control which devices are allowed to access the network
- However, MAC address spoofing is a simple task
  - It's easy to configure a device to send frames with a different source MAC address
- Rather than manually specifying the MAC addresses allowed on each port, port security's ability to limit the number of MAC addresses allowed on an interface is more useful
- Think of a DHCP starvation attack:
  - The attacker can spoof thousands of fake MAC addresses
  - The DHCP server assigns IP addresses to these fake MAC addresses, exhausting the DHCP pool
  - The switch's MAC address table can also become full due to such an attack
- Limiting the number of MAC addresses on an interface can protect against those attacks

## Enabling port security

![Port Security Enable Configuration](port_security_enable_config.jpg)

## `show port-security interface`

```cisco
SW1#show port-security interface g0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 0
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.0000.0000:0
Security Violation Count   : 0
```

![Show Port-Security Learned MAC](show_port_security_learned_mac.jpg)

![Show Port-Security Secure-Shutdown](show_port_security_secure_shutdown.jpg)

## Re-enabling an interface (manually)

![Port Security Manual Recovery](port_security_manual_recovery.jpg)

## Re-enabling an interface (ErrDisable Recovery)

![Show ErrDisable Recovery](show_errdisable_recovery.jpg)

![ErrDisable Recovery Configuration](errdisable_recovery_config.jpg)

## Violation Modes

- There are three different violation modes that determine what the switch will do if an unauthorized frame enters an interface configured with port security
- **Shutdown**
  - Effectively shuts down the port by placing it in an err-disabled state
  - Generates a Syslog and/or SNMP message when the interface is disabled
  - The violation counter is set to 1 when the interface is disabled
- **Restrict**
  - The switch discards traffic from unauthorized MAC addresses
  - The interface is NOT disabled
  - Generates a Syslog and/or SNMP message each time an unauthorized MAC is detected
  - The violation counter is incremented by 1 for each unauthorized frame
- **Protect**
  - The switch discards traffic from unauthorized MAC addresses
  - The interface is NOT disabled
  - It does NOT generate Syslog/SNMP messages for unauthorized traffic
  - It does NOT incremeent the violation counter

### Violation mode: Restrict

![Port Security Violation Restrict](port_security_violation_restrict.jpg)

### Violation mode: Protect

![Port Security Violation Protect](port_security_violation_protect.jpg)

## Secure MAC address aging

```cisco
SW1#show port-security interface g0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 000a.000a.000a:1
Security Violation Count   : 0
```

- By default MAC addresses will not 'age out' (`Aging Time : 0 mins`)
- The default aging type is **Absolute**
  - **Absolute**: After the secure MAC address is learned, the aging timer starts and the MAC is removed after the timer expires, even if the switch continues receiving frames from that source MAC address
  - **Inactivity**: After the secure MAC address is learned, the aging timer starts but is reset every time a frame from that source MAC address is received on the interface
  - Aging type is configured with **`switchport port-security aging type {absolute | inactivity}`**
- Secure Static MAC aging (addresses configured with **`switchport port-security mac-address x.x.x`**) is disabled by default
  - Can be enabled with **`switchport port-security aging static`**

```cisco
SW1(config-if)#switchport port-security aging time 30
SW1(config-if)#switchport port-security aging type inactivity
SW1(config-if)#switchport port-security aging static

SW1#show port-security interface g0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 30 mins
Aging Type                 : Inactivity
SecureStatic Address Aging : Enabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 000a.000a.000a:1
Security Violation Count   : 0

SW1#show port-security
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)          (Count)
---------------------------------------------------------------------------
      Gi0/1              1            1                  0         Shutdown
---------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 0
Max Addresses limit in System (excluding one mac per port) : 4096
```

## Sticky Secure MAC Addresses

- 'Sticky' secure MAC address learning can be enabled with the following command:

```
SW1(config-if)# swtichport port-security mac-address sticky
```

- When enabled, dynamically-learned secure MAC addresses will be added to the running config like this: `swtichport port-security mac-address sticky mac-address`
- The 'sticky' secure MAC addresses will <u>never</u> age out
  - You need to save the running-config to the startup config to make them truly permanent (or else they will not be kept if the switch restarts)
- When you issue the **`switchport port-security mac-address sticky`** command, all current dynamically-learned secure MAC addresses will be converted to sticky secure MAC addresses
- If you issue the **`no switchport port-security mac-address sticky`** command, all current sticky secure MAC addresses will be converted to regular dynamically-learned secure MAC addresses

![Port Security Sticky MAC](port_security_sticky_mac.jpg)

## MAC Address Table

- Secure MAC addresses will be added to the MAC address table like any other MAC address
  - Sticky and Static secure MAC addresses will have a type of STATIC
  - Dynamically-learned secure MAC addresses will have a type of DYNAMIC
  - You can view all secure MAC addresses with **`show mac address-table secure`**

```cisco
SW1#show mac address-table secure
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    000a.000a.000a    STATIC      Gi0/1
Total Mac Addresses for this criterion: 1
```

## Quiz

1. Examine the **show** command output below. How many secure MAC addresses were dynamically learned on the interface?

```cisco
SW1#show port-security interface g0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 4
Total MAC Addresses        : 4
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 3
Last Source Address:Vlan   : 000a.000a.000a:1
Security Violation Count   : 0
```

_c) 3_

2. Which of the following occur when a port-security violation occurs in **restrict** mode?

_b) Unauthorized traffic is discarded_
_e) The violation counter is incremented_

3. Examine the following output. What will SW1 do when an unauthorized frame arrives on G0/1?

```cisco
SW1#show port-security interface g0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Protect
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 000a.000a.000a:1
Security Violation Count   : 0
```

_a) Unauthorized traffic will be dropped._

4. Which of the following will re-enable an interface that was disabled by port security? (select the two best answers)

_a) `shutdown` and then `no shutdown` on the interface_
_b) `errdisable recovery cause psecure-violation` in global config mode_

5. Examine the following output. What will happen when the **`switchport prt-security`** command is issued on G0/1?

```cisco
SW1#show interfaces g0/1 switchport
Name: Gi0/1
Switchport: Enabled
Administrative Mode: static access
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: Off
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Administrative Native VLAN tagging: enabled
Voice VLAN: none
[output omitted]
```

_a) The command will be accepted._

6.

![Port Security Quiz 6](port_security_quiz_6.jpg)

You administer the network shown in the exhibit. You issue the following commands on SwitchA:

```cisco
SwitchA#configure terminal
SwitchA(config)#interface fastethernet 0/1
SwitchA(config-if)#switchport port-security
SwitchA(config-if)#switchport port-security violation protect
```

Which of the following statements are true regarding this configuration? (select 2 choices)

_e) One of the hosts will not be able to access the network._
_c) The interface will dynamically learn a MAC address._
