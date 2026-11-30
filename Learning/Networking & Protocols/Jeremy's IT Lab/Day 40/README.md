# SNMP (Simple Network Management Protocol)

- SNMP is an industry-standard framework and protocol that was originally released in 1988
  - RFC 1065: Structure and identification of management information for TCP/IP-based internets
  - RFC 1066: Management information base for network management of TCP/IP-based internets
  - RFC 1067: A simple network management protocol
- Don't let the 'Simple' in the name fool you!
- SNMP can be used to monitor the status of devices, make configuration changes, etc.
- There are two main types of devices in SNMP:
  1. Managed devices
     - These are the devices being managed using SNMP
     - For example, network devices like routers and switches
  2. Network Management Station (NMS)
     - The device/devices managing the managed devices
     - This is the SNMP 'server'

## SNMP Operations

- There are 3 main operations used in SNMP
  1. Managed devices can notify the NMS of events

  ![SNMP NMS Overview](snmp_nms_overview.jpg) 2. The NMS can ask the managed devices for information about their current status

  ![SNMP NMS Get Operation](snmp_nms_get_operation.jpg) 3. The NMS can tell the managed devices to change aspects of their configuration

  ![SNMP NMS Set Operation](snmp_nms_set_operation.jpg)

## SNMP Components

![SNMP Architecture](snmp_architecture.jpg)

- The **SNMP Manager** is the software on the NMS that interacts with the managed devices
  - It receives notifications, sends requests for information, sends configuration changes, etc.
- The **SNMP Application** provides an interface for the network admin to interact with
  - Displays alerts, statistics, charts, etc.

![SNMP NMS SolarWinds](snmp_nms_solarwinds.jpg)

- The **SNMP Agent** is the SNMP software running on the managed devices that interacts with the SNMP Manager on the NMS
  - It sends notifications to/recieves messages from the NMS
- The **Management Information Base (MIB)** is the structure that contains the variables that are managed by SNMP
  - Each variable is identified with an Object ID (OID)
  - Example variables: interface status, traffic throughput, CPU usage, temperature, etc.

## SNMP OIDs

- SNMP Object IDs are organized in a hierarchical structure

![SNMP OID Example](snmp_oid_example.jpg)

## SNMP Versions

- Many versions of SNMP have been proposed/developed, however only 3 major versions have achieved wide-spread use:
  - **SNMPv1**
    - The original version of SNMP
  - **SNMPv2c**
    - Allows the NMS to retrieve large amounts of information in a single request, so it is more efficient
    - 'c' refers to the 'community strings' used as passwords in SNMPv1, removed from SNMPv2 and then added back for SNMPv2c
  - **SNMPv3**
    - A much more secure version of SNMP that supports strong **encryption** and **authentication**. Whenever possible, this version should be used!

## SNMP Messages

| Message Class | Description                                                                                                           | Messages                        |
| :------------ | :-------------------------------------------------------------------------------------------------------------------- | :------------------------------ |
| Read          | Messages sent by the **NMS** to read information from the **managed devices**. (ie. What's your current CPU usage %?) | _Get_<br>_GetNext_<br>_GetBulk_ |
| Write         | Messages sent by the **NMS** to change information on the **managed devices**. (ie. change an IP address)             | _Set_                           |
| Notification  | Messages sent by the **managed devices** to alert the **NMS** of a particular event. (ie. interface going down)       | _Trap_<br>_Inform_              |
| Response      | Messages sent in response to a previous message/request.                                                              | _Response_                      |

- SNMP Agent = UDP 161
- SNMP Manager = UDP 162

### SNMP 'Read' Messages

- **Get**
  - A request sent from the manager to the agent to retrieve the value of a variable (OID), or multiple variables; the agent will send a _Response_ message with the current value of each variable
- **GetNext**
  - A request sent from the manager to the agent to discover the available variables in the MIB
- **GetBulk**
  - A more efficient version of the **GetNext** message (introduced in SNMPv2)

![SNMP Get and Response](snmp_get_response.jpg)

### SNMP 'Write' Messages

- **Set**
  - A request from the manager to the agent to change the value of one or more variables; the agent will send a _Response_ message with the new values

![SNMP Set and Response](snmp_set_response.jpg)

### SNMP 'Notification' Messages

- **Trap**
  - A notification sent from the agent to the manager; the manager does not send a Response message to acknowledge that it received the Trap, so these messages are 'unreliable'

![SNMP Trap](snmp_trap.jpg)

- **Inform**
  - A notification message that is acknowledged with a Response message
  - Originallly used for communications between managers, but later updates allow agents to send Inform messages to managers, too

## SNMPv2c Configuration

- Default strings:
  - ro = public
  - rw = private

![SNMPv2c Configuration](snmpv2c_config.jpg)

## Wireshark Capture

![SNMPv2 Trap Wireshark Capture](snmpv2_trap_wireshark.jpg)

- In SNMPv1 and SNMPv2c, there is no encryption; the community and message contents are sent in plain-text; this is not secure, as the packets can easily be captured and read

## Quiz

1. Which of the following SNMP messahes are used by the NMS to 'read' information from the managed devices?

_d) Get_
_g) getNext_

2. Which of the following SNMP messages are sent to UDP port 162?

_a) Inform_
_b) Trap_

3. Which of the following SNMP message types was introduced in SNMPv2 and allows mass-retrieval from managed devices?

_d) GetBulk_

4. Which of the following pieces of software runs on an SNMP NMS?

_c) Manager_

5. Which of the following SNMP messages is sent without expecting a Response?

_d) Trap_

6. Which of the following SNMP actions are used by an NMS to extract information from an SNMP agent?

_c) GetNext_
_e) Get_
