# FTP & TFTP

- FTP (File Transfer Protocol) and TFTP (Trivial File Transfer Protocol) are industry standard protocols used to transfer files over a network
- They both use a client-server model
  - Clients can use FTP or TFTP to copy files from a server
  - Clients can use FTP or TFTP to copy files to a server
- As a network engineer, the most common use for FTP/TFTP is in the process of upgrading the operating system of a network device
- You can use FTP/TFTP to download the newer version of IOS from a server, and then reboot the device with the new IOS image

![IOS Upgrade via FTP/TFTP](ios_upgrade_ftp_tftp.png)

## Trivial File Transfer Protocol

- TFTP was first standardized in 1981
- Named 'Trivial' becuase it is simple and has only basic features compared to FTP
  - Only allows a client to copy a file to or from a server
- Was released after FTP, but it is not a replacement for FTP; it is another tool to use when lightweight simplicity is more important than functionality
- No authentication (username/PW), so servers will respond to all TFTP requests
- No encryption, so all data is sent in plain text
- Best used in a controlled environment to transfer small files quickly
- TFTP servers listen on **UDP port 69**
- UDP is connectionless and doesn't provide reliability with retransmissions
- However, TFTP has similar built-in features within the protocol itself

### TFTP Reliability

- Every TFTP data message is acknowledged
  - If the client is transferring a file to a server, the server will send Ack messages
  - If the server is transferring a file to the client, the client will send Ack messages
- Timers are used, and if an expected message isn't received in time, the waiting device will re-send its previous message

![TFTP Lock-Step Communication](tftp_lock_step.jpg)

### TFTP 'Connections'

- TFTP file transfers have three phrases:
  1. **Connection**: TFTP client sends a request to the server, and the server responds back, initializing the connection
  2. **Data Transfer**: The client and server exchange TFTP messages; one sends data and the other sends acknowledgments
  3. **Connection Termination**: After the last data message has been sent, a final acknowledgment is sent to terminate the connection

![TFTP Connection Flow](tftp_connection_flow.png)

### TFTP TID

- When the client sends the first message to the server, the destination port is UDP 69 and the source is a random ephemeral port
- This random port is called a 'Transfer Identifier' (TID) and identifies the data transfer
- The server then also selects a random TID to use as the source port when it replies, **not 69**
- When the client sends the next message, the destination port will be the server's TID, **not 69**

![TFTP Ephemeral Ports (TID)](tftp_ephemeral_ports.jpg)

## File Transport Protocol

- FTP was first standardized in 1971
- FTP uses **TCP ports 20 and 21**
- Usernames and passwords are used for authentication, however there is no encryption
- For greater security, FTPS (FTP over SSL/TLS) can be used (upgrade to FTP)
- SSH File Transfer Protocol (SFTP) can also be used for greater security (new protocol)
- FTP is more complex than TFTP and allows not only file transfers, but clients can also navigate file directories, add and remove directories, list files, etc
- The client sends _FTP commands_ to the server to perform these functions

### FTP Control Connections

- FTP uses two types of connections:
  - An **FTP control** connection (**TCP 21**) is established and used to send FTP commands and replies
  - When files or data are to be transferred, separate **FTP data (TCP 20)** connections are established and terminated as needed

![FTP Control Connection](ftp_control_connection.png)

### Active Mode FTP Data Connections

- The default method of establishing FTP data connections is **active mode**, in which the server initiates the TCP connection

![FTP Active Mode](ftp_active_mode.png)

### Passive Mode FTP Data Connections

- In FTP **passive mode**, the client initiates the data connection; this is often necessary when the client is behind a firewall, which could block the incoming connection from the server

![FTP Passive Mode](ftp_passive_mode.png)

- Firewalls usually don't permit 'outside' devices to initiate connections; in this case, FTP **passive mode** is used and the client (behind the firewall) initiates the TCP connection

## FTP vs TFTP

| FTP                                                                          | TFTP                                                                                                                      |
| :--------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| Uses TCP (20 for data, 21 for control) for connection-based communication    | Uses UDP (69) for connectionless communication (although a basic form of 'connection' is used within the protocol itself) |
| Clients can use FTP commands to perform various actions, not just copy files | Clients can only copy files to or from the server                                                                         |
| Username/PW authentication                                                   | No authentication                                                                                                         |
| More complex                                                                 | Simpler                                                                                                                   |

## IOS File Systems

- A file system is a way of controlling how data is stored and retrieved
- You can view the file systems of a Cisco IOS device with **`show file systems`**

![Show File Systems](show_file_systems.jpg)

## Upgrading Cisco IOS

- You can view the current version of IOS with **`show version`**

```cisco
R1#show version
Cisco IOS Software, C2900 Software (C2900-UNIVERSALK9-M), Version 15.1(4)M4, RELEASE SOFTWARE (fc2)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2012 by Cisco Systems, Inc.
Compiled Thurs 5-Jan-12 15:41 by pt_team
[output omitted]
```

- You can view the contents of flash with **`show flash`**

```cisco
R1#show flash
System flash directory:
File  Length   Name/status
  3   33591768 c2900-universalk9-mz.SPA.151-4.M4.bin
  2   28282    sigdef-category.xml
  1   227537   sigdef-default.xml
[33847587 bytes used, 221896413 available, 255744000 total]
249856K bytes of processor board System flash (Read/Write)
```

![IOS Upgrade Topology](ios_upgrade_topology.png)

### Copying Files (TFTP)

![Copy TFTP to Flash](copy_tftp_flash.jpg)

---

![Boot System and Reload](boot_system_reload.jpg)

![Delete Old IOS from Flash](delete_old_ios_flash.jpg)

### Copying Files (FTP)

![Copy FTP to Flash](copy_ftp_flash.jpg)

## Quiz

1. Which of the following statements about FTP are true? (select two)

_b) FTP control connections use TCP port 21_
_d) FTP data connections use TCP port 20_

2. Which of the following commands can be used to transfer a file from an external TFTP server to the local device's flash storage?

_a) `copy tftp: flash:`_

3. R1 is behind a firewall and wants to connect to an external FTP server. Which of the following statements is true?

_c) R1 should use FTP passive ode for the data connection_

4. Which type of file system is used to store the startup-config of a device running Cisco IOS?

_d) NVRAM_

5. Which of the following functions are NOT possible when using TFTP? (select two)

_b) Create a new directory on a server_
_c) List the contents of a server_

6. Which of the following Application layer protocols use UDP for unsynchronized, connectionless data transfer? (select two)

_c) TFTP_
_d) SNMP_
