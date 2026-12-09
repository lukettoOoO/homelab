# Secure Shell (SSH)

## Console Port Security

### `login`

- By default, no password is needed to access the CLI of a Cisco IOS device via the console port
- You can configure a password on the _console line_
  - A user will have to enter a password to access the CLI via the console port

![Console Password Configuration](console_password_config.jpg)

### `login local`

- Alternatively, you can configure the console line to require users to login using one of the configured usernames on the device

![Console Login Local](console_login_local.jpg)

## Layer 2 Switch - Management IP

- Layer 2 switches don't perform packet routing and don't build a routing table; they aren't IP routing aware
- However, you can assign an IP address to an SVI to allow remote connections to the CLI of the swtich (using Telnet or SSH)

![Switch SVI and Default Gateway](switch_svi_default_gateway.jpg)

## Telnet

- Telnet (Teletype Network) is a protocol used to remotely access the CLI of a remote host
- Telnet was developed in 1969
- Telnet has been largely replaced by SSH, which is more secure
- Telnet sends data in plain text; no encryption

![Telnet Wireshark Capture](telnet_wireshark_capture.jpg)

### Telnet Configuration

![Telnet VTY Configuration](telnet_vty_config.jpg)

![Telnet Verification](telnet_verification.jpg)

## SSH

- SSH (Secure Shell) was developed in 1995 to replace less secure protocols like Telnet
- _In computing, a shell is a computer program which exposes an operating system's services to human user or other program. In general, operating system shells use either a command-line interface (CLI) or grapchical user interface (GUI), depending on a computer's role and particular operation. It is named a shell because it is the outermost layer around the operating system._
- SSHv2, a major revision of SSHv1, was released in 2006
- If a device supports both version 1 and version 2, it is said to run 'version 1.99'
- Provides security features such as data encryption and authentication

![SSH Wireshark Capture](ssh_wireshark_capture.jpg)

- The SSH _server_ (the device being connected to) listens for SSH traffic on **TCP port 22**

### SSH Configuration

1. Configure host name

```cisco
Router(config)#crypto key generate rsa

% Please define a hostname other than Router.

Router(config)#hostname R2
```

2. Configure DNS domain name

```cisco
R2(config)#crypto key generate rsa

% Please define a domain-name first.

R2(config)#ip domain name jeremysitlab.com
```

3. Generate RSA key pair

```cisco
R2(config)#crypto key generate rsa
The name for the keys will be: R2.jeremysitlab.com
[output omitted]
```

4. Configure enable PW, username/PW
5. Enable SSHv2 (only)
6. Configure VTY lines

- Connect: `ssh -l username ip-address` OR `ssh username@ip-address`

### SSH Configuration: Check SSH Support

```cisco
SW1#show version
Cisco IOS Software, vios_l2 Software (vios_l2-ADVENTERPRISEK9-M), Version 15.2(4.0.55)E, TEST ENGINEERING ESTG_WEEKLY BUILD, synced to  END_OF_FLO_ISP
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2015 by Cisco Systems, Inc.
Compiled Tue 28-Jul-15 18:52 by sasyamal

SW1#show ip ssh
SSH Disabled - version 1.99
%Please create RSA keys to enable SSH (and of atleast 768 bits for SSH v2).
Authentication methods:publickey,keyboard-interactive,password
Authentication Publickey Algorithms:x509v3-ssh-rsa,ssh-rsa
Hostkey Algorithms:x509v3-ssh-rsa,ssh-rsa
Encryption Algorithms:aes128-ctr,aes192-ctr,aes256-ctr,aes128-cbc,3des-cbc,aes192-cbc,aes256-cbc
MAC Algorithms:hmac-sha1,hmac-sha1-96
Authentication timeout: 120 secs; Authentication retries: 3
Minimum expected Diffie Hellman key size : 1024 bits
IOS Keys in SECSH format(ssh-rsa, base64 encoded): NONE
```

- IOS images that support SSH will have 'K9' in their name
- Cisco exports NPE (No Payload Encryption) IOS images to countries that have restrictions on encryption technologies
- NPE IOS images do not support cryptographic features such as SSH

### SSH Configuration: RSA Keys

- To enable and use SSH, you must generate an RSA public and private key pair
- The keys are used for data encryption/decryption, authentication, etc.

![SSH RSA Keys Configuration](ssh_rsa_keys_config.jpg)

### SSH Configuration: VTY Lines

![SSH VTY Configuration](ssh_vty_config.jpg)

## Quiz

1. You issue the **`crypto generate rsa`** command on a Cisco router, but the command is rejected. Which of the following might be the cause? (select two)

_a) A host name hasn't been configured._
_e) A DNS domain name hasn't been configured._

2. Which of the following commands would allow both Telnet and SSH to be used to connect to the VTY lines of a device? (select two, each answer is a complete solution)

_c) transport input telnet ssh_
_d) transport input all_

3. You want to allow only 192.168.1.1 to connect to R1 via SSH. Which of the following configurations fulfills that requirement?

_b)_

```cisco
R1(config)#access-list 199 permit tcp host 192.168.1.1 any eq 22
R1(config)#line vty 0 15
R1(config-line)#access-class 199 in
```

4. Which of the following statements about SSH are true? (select two)

_b) K9 IOS images support SSH_
_f) A key length of at least 768 bits is required for SSHv2_

5. A network admin using PC1 is remotely configuring SW1 by connecting to the CLI of SW1 via SSH. What is the role of SW1 in this situation?

_b) SSH server_

6. You want to configure SSH for incoming VTY connections on a router with the host name Router1. Router1 is running a K9 IOS image but has not yet been configured with a domain name or an RSA key pair. In addition, the VTY lines are not yet configured to accept incoming SSH connections. You issue the **`crypto generate rsa`** command from global configuration mode. Which of the following messages will you most likely receive? (select the best answer)

_b) `Please define a domain-name first.`_
