# Syslog

- Syslog is an industry standard protocol for message logging
- On network devices, Syslog can be used to log events such as changes in interface status (up <-> down), changes in OSPF neigbor status (up <-> down), system restarts, etc.
- The messages can be displayed in the CLI, saved in the device's RAM, or sent to an external Syslog server

```cisco
R1(config)#int g0/0
R1(config-if)#no shutdown
R1(config-if)#
*Feb 11 03:02:55.304: %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to up
*Feb 11 03:02:56.305: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
```

- Logs are essential when troubleshooting issues, examining the cause of incidents, etc.
- Syslog and SNMP are both used for monitoring and troubleshooting of devices; they are complementary, but their functionalities are different

## Syslog Message Format

![Syslog Message Format](syslog_message_format.jpg)

## Syslog Severity Levels

![Syslog Severity Levels](syslog_severity_levels.jpg)

- _"Because severities are very subjective, a relay or collector should not assume that all originators have the same definition of severity."_ - RFC 5424 (The Syslog Protocol)

## Syslog Message Examples

![Syslog Message Examples](syslog_message_examples.jpg)

## Syslog Logging Locations

- **Console line:** Syslog messages will be displayed in the CLI when connected to the device via the console port; by default, all messages (level 0 - level 7) are displayed
- **VTY lines:** Syslog messages will be displayed in the CLI when connected to the device bia _Telnet/SSH_; displayed by default
- **Buffer:** Syslog messages will be saved to RAM; by default, all messages (level 0 - level 7) are displayed
  - You can biew the messages with **`show logging`**
- **External server:** You can configure the device to send Syslog messages to an external server
  - Syslog servers will listen for messages on **UDP port 514**

## Syslog Configuration

![Syslog Configuration](syslog_configuration.jpg)

### `terminal monitor`

- Even if `logging monitor level` is enabled, by default Syslog messages will not be displayed when connected via Telnet or SSH
- For the messages to be displayed, you must use the following command:

```
R1#terminal monitor
```

- This command must be used **every time you connect to the device via Telnet or SSH**

### `logging synchronous`

- By default, logging messages displayed in the CLI while you are in the middle of typing a command will result in something like this:

```cisco
R1(config)#exit
R1#show ip in
*Feb 11 09:38:41.607: %SYS-5-CONFIG_I: Configured from console by jeremy on
consoleterface brief
```

- To prevent this, you should use the **logging synchronous** on the appropiate _line_

```cisco
R1(config)#line console 0
R1(config-line)#logging synchronous
```

- This will cause a new line to be printed if your typing is interrupted by a message

![Logging Synchronous Example](logging_synchronous_example.png)

### `service timestamps / service sequence-numbers`

![Syslog Timestamps and Sequence Numbers](syslog_timestamps_sequence.jpg)

## Syslog vs SNMP

- Syslog and SNMP are both used for monitoring and troubleshooting of devices; they are complementary, but their functionalities are different
- **Syslog** is used for message logging
  - Events that occur within the system are categorized based on facility/severity and logged
  - Used for system manangement, analysis, and troubleshooting
  - Messages are sent from the devices to the server; the server **can't** actively pull information from the devices (like SNMP **Get**) or modify variables (like SNMP **Set**)
- **SNMP** is used to retrieve and organize information about the SNMP managed devices
  - IP addresses, current interface status, temperature, CPU usage, etc
  - SNMP servers can use **Get** to query the clients and **Set** to modify variables on the clients

## Quiz

1. What is the severity of the following Syslog message?

```cisco
*Feb 11 09:41:00.554: %SYS-5-CONFIG_I: Configured from console by jeremy on console
```

_c) Notification_

2. What is the severity level of the following Syslog message?

```cisco
*Feb 11 03:02:55.304: %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to up
```

_b) Error_

3. Which of the following locations are Syslog messages sent to by default, without any specific Syslog configuration? (select two)

_b) Console line_
_c) Buffer_

4. You issue the **`logging buffered 6`** command on R1. Syslog messages of which severity levels will be saved to the logging buffer?

_c) Severity 0 to 6_

5. Which of the following Syslog message fields might now be displayed, depending on the device's configuration? (select two)

```text
seq:time stamp: %facility-severity-MNEMONIC:description
```

_a) seq_
_d) time stamp_

6. Select the Syslog message-logging keywords from the left, and drag them to the corresponding Syslog levels to the right.
   _alerts - 1_
   _critical - 2_
   _warnings - 4_
   _emergencies - 0_
   _errors - 3_
   _debugging - 7_
   _notifications - 5_
   _informational - 6_
