# Security Fundamentals

## Why Security?

- What is the purpose/goal of security in an enterprise?
- The principles of the **CIA Triad** form the foundation of security
- **C**onfidentiality
  - Only authorized users should be able to access data
  - Some information/data is public and can be accessed by anyone, some is secret and should only be accessed by specific people
- **I**ntegrity
  - Data should not be tampered with (modified) by unauthorized users
  - Data should be correct and authentic
- **A**vailability
  - The network/systems should be operational and accessible to authorized users
- Attackers can threaten the confidentiality, integrity, and availability of an enterprise's systems and information

## Vulnerability, Exploit, Threat, Mitigation

- A **vulnerability** is any potential weakness that can compromise the CIA of a system/info
  - A _potential_ weakness isn't a problem on its own
- An **exploit** is something that can potentially be used to exploit the vulnerability
  - Something that can _potentially_ be used as an exploit isn't a problem on its own
- A **threat** is the potential of a **vulnerability** to be **exploited**
  - A hacker **exploiting** a **vulnerability** in your system is a **threat**
- A **mitigation technique** is something that can protect against threats
  - Should be implemented everywhere a vulnerability can be exploited: client devices, servers, switches, routers, firewalls, etc.
- <u> No system is perfectly secure!</u>

## Common Attacks

- DoS (denial-of-service) attacks
- Spoofing attacks
- Reflection/amplification attacks
- Man-in-the-middle attacks
- Reconnaissance attacks
- Malware
- Social engineering attacks
- Password-related attacks

| Attack Type                          | Description                                                                                                 |
| :----------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **DoS (denial-of-service) attacks**  | Target the availability of a system so users can't access it                                                |
| **Spoofing attacks**                 | Involve using fraudulent source IP/MAC addresses                                                            |
| **Reflection/amplification attacks** | Involve spoofing a source IP address to cause a reflector to send lots of traffic to the target             |
| **Man-in-the-middle attacks**        | An attacker intercepts traffic between the source and destination to eavesdrop and/or modify the traffic    |
| **Reconnaissance attacks**           | Used to gather information on the target to perform future attacks                                          |
| **Malware**                          | Malicious software such as viruses, worms, and trojan horses that infect a system                           |
| **Social engineering attacks**       | Attacks that use psychological manipulation to target people and make them reveal info or perform an action |
| **Password-related attacks**         | Attacks such as dictionary attacks and brute force attacks, used to guess the target's password             |

### Denial-of-service attacks

- DoS attacks threaten the availability of a system
- One common DoS attack is the TCP SYN flood
  - TCP three-way handshake: `SYN | SYN-ACK | ACK`
  - The attacker sends countless TCP SYN messages to the target
  - The target sends a SYN-ACK message in response to each SYN it receives
  - The attacker never replies with the final ACK of the TCP three-way handshake
  - The incomplete connections fill up the target's TCP connection table
  - The attacker continues sending SYN messages
  - The target is no longer able to make legitimate TCP connections

![TCP SYN Flood Attack](syn_flood_attack.png)

- In a DDoS (Distributed Denial-Of-Service) attack, the attacker infects many target computers with malware and uses them all to initiate a denial-of-service attack, for example a TCP SYN flood attack
- This group of infected computers is called a **botnet**

![DDoS Attack](ddos_attack.jpg)

### Spoofing attacks

- To **spoof** an address is to use a fake source address (IP or MAC address)
- Numerous attacks involve spoofing, it's not a single kind of attack
- An example is a **DHCP exhaustion** attack
- An attacker uses spoofed MAC addresses to flood DHCP Discover messages
- The target server's DHCP pool becomes full, resulting in a denial-of-service to other devices

![DHCP Exhaustion Attack](dhcp_exhaustion_attack.jpg)

### Reflection / Amplification attacks

- In a **reflection** attack, the attacker sends traffic to a reflector, and spoofs the source address of its packets using the target's IP address
- The reflector (ie. a DNS server) sends the reply to the target's IP address
- If the amount of traffic sent to the target is large enough, this can result in a denial-of-service
- A reflection attack becomes an **amplification** attack when the amount of traffic sent by the attacker is small, but it triggers a large amount of traffic to be sent from the reflector to the target

![Reflection and Amplification Attack](reflection_amplification_attack.jpg)

### Man-in-the-middle attacks

- In a **main-in-the-middle** attack, the attacker places himself between the source and destination to eavesdrop on communications, or to modify traffic before it reaches the destination
- A common example is **ARP spoofing**, also known as **ARP poisoning**
- A host sends an ARP request, asking for the MAC address of another device
- The target of the request sends an ARP reply, informing the requester of its MAC address
- The attacker waits and sends another ARP reply after the legitimate replier
- If the attacker's ARP reply arrives last, it will overwrite the legitimate ARP entry in PC1's ARP table

![ARP Poisoning MitM Attack](arp_poisoning_mitm.png)

- In PC1's ARP table, the entry for 10.0.0.1 will have the attacker's MAC address
- When PC1 tries to send traffic to SRV1, it will be forwarded to the attacker instead
- The attacker can inspect the messages, and then forward them on to SRV1
- The attacker can also modify the messages before forwarding them to SRV1
- This compromises the **C**onfidentiality and **I**ntegrity of communications between PC1 and SRV1

![ARP Poisoning Traffic Flow](arp_poisoning_traffic_flow.png)

### Reconnaissance attacks

- Reconnaissance attacks aren't attacks themselves, but they are used to gather information about a target which can be used for a future attack
- This is often publicly available information
- ie. **nslookup** to learn the IP address of a site

```text
C:\Users\user>nslookup jeremysitlab.com
Server:  UnKnown
Address:  192.168.0.1

Non-authoritative answer:
Name:    jeremysitlab.com
Address:  162.241.216.233
```

- Or a WHOIS query to learn email addresses, phone numbers, physical addresses, etc.

![WHOIS ICANN Lookup](whois_icann_lookup.png)

### Malware

- Malware (malicious software) refers to a variety of harmful programs that can infect a computer
- **Viruses** inject other software (a 'host program'); the virus spreads as the software is shared by users; typically they corrupt or modify files on the target computer
- **Worms** do not require a host program; they are standalone malware and they are able to spread on their own, without user interaction; the spread of worms can congest the network, but the 'payload' of a work can cause additional harm to target devices
- **Trojan Horses** are harmful software that is disguised as legitimate software; they are spread through user interaction such as opening email attachments, or downloading a file from the internet
- The above malware tpyes can exploit various vulnerabilities to threaten any of the CIA of the target device
  - There are <u>many</u> types of malware

### Social Engineering attacks

- Social engineering attacks target the most vulnerable part of any system - people!
- They invlove psychological manipulation to make the target reveal confidential information or perform some action
- **Phishing** typically involves fraudulent emails that appear to come from a legitimate business (Amazon, bank, credit card company, etc.) and contain links to a fraudulent webisite that seems legitimate; users are told to login to the fraudulent website, providing their login credentials to the attacker
  - **spear phishing** is a more targeted form of phishing, ie. aimed at employees of a certain company
  - **whaling** is phishing targeted at high-profile individuals, ie. a company president
- **Vishing** (voice phishing) is phishing performed over the phone
  - 'Hi, this is Jeremy from the IT department. Due to company policy we need to reset your password, could you tell me the password you're currently using and I'll reset it for you?'
- **Smishing** (SMS phishing) is phishing using SMS text messages
- **Watering hole** attacks compromise sites that the target victim frequently visits; if a malicious link is placed on a website the target trusts, they might not hesitate to click it
- **Tailgating** attacks involve entering restricted, secured areas by simply walking in behind an authorized person as they enter
  - Often, the target will hold the door open for the attacker to be polite, assuming the attacker is also authorized to eneer

![Phishing Email Example](phishing_email_example.jpg)

### Password-related attacks

- Most systems use a username/password combination to authenticate users
- The username is often simple/easy to guess (for example the user's email address), and the strength and secrecy of the password is relied on to provide the necessary security
- Attackers can learn a user's passwords via multiple methods:
  - Guessing
  - **Dictionary attack**: A program runs through a 'dictionary' or list of common words/passwords to find the target's password
  - **Brute force attack**: A program tries every possible combination of letters, numbers, and special characters to find the target's password
- Strong passwords should contain:
  - at LEAST 8 characters (preferably more)
  - a mixture of UPPERCASE and lowercase letters
  - a mixture of letters and numbers
  - one or more special characters (#@!? etc.)
  * should be changed regularly

## Multi-factor authentication

- **Multi-factor authentication** involves providing more than just a username/password to prove your identity
- It usually involves providing two of the following (=two-factor authentication):
  - **Something you know**
    - a username/password combination, a PIN, etc.
  - **Something you have**
    - pressing a notification that appears on your phone, a badge that is scanned, etc.
  - **Something you are**
    - biometrics such as a face scan, palm scan, retina scan, etc.
- Requiring multiple factors of authentication greatly increases security; even if an attacker learns the target's password (**something you know**), they won't be able to login to the target's account

## Digital certificates

- **Digital certificates** are another form of authentication used to prove the identity of the holder of the certificate
- They are used for websites to verify that the website being accessed is legitimate
- Entities that want a certificate to prove their identity send a CSR (Certificate Signing Request) to a CA (Certificate Authority), which will generate and sign the certificate

![TLS Digital Certificate](tls_certificate_browser.jpg)

## Controlling and monitoring users with AAA

- **AAA** (triple-A) stands for **A**uthentication, **A**uthorization, and **A**ccounting
- It is a framework for controlling and monitoring users of a computer system (ie. a network)
- **Authorization** is the process of verifying a user's identity
  - logging in = authentication
- Authorization is the process of granting the user the appropiate access and permissions
  - granting the user access to some files/services, restricting access to other files/services = authorization
- **Accounting** is the process of recording the user's activities on the system
  - logging when a user makes a change to a file = accounting
- Enterprises typically use a AAA server to provide AAA services
  - ISE(Identity Services Engine) is Cisco's AAA server
- AAA servers usually support the following two AAA protocols:
  - RADIUS: an open standard protocol; uses UDP ports 1812 and 1813
  - TACACS+: a Cisco propriety protocol; uses TCP port 49

## Security Program Elements

- **User awareness** programs are designed to make employees aware of potential security threats and risks
  - For example, a company might send out false phishing emails to make employees click a link and sign in with their login credentials
  - Although the emails are harmless, employees who fall for the false emails will be informed that it is part of a user awareness program and they should be more careful about phishing emails
- **User training** programs are more formal than user awareness programs
  - For example, dedicated training sessions which educate users on the corporate security policies, how to create strong passwords, and how to avoid potential threats
- **Physical access control** protects equipment and data from potential attackers by only allowing authorized users into protected areas such as network closets or data center floors
  - Multifactor locks can protect access to restricted areas
    - ie. a door that requires users to swipe a badge and scan their fingerprint to enter
    - Permissions of the badge can easily be changed, for example permissions can be removed when an employee leaves the company

## Quiz

1. Which part of the CIA triad ensures that systems are running and accesible by users?

_d) Availability_

2. Which of the following terms refers to the real possibility that a potential weakness is taken advantage of to attack a system?

_a) Threat_

3. Your company implements door locks that require a badge to be scanned and a pass code to be entered. What is this an example of? (select the two best answers)

_a) Physical access control_
_f) Multi-factor authentication_

4. Which of the following is NOT an example of multi-factor authentication?

_c) Doing a retina scan and then doing a fingerprint scan_

5. Which of the following is considered Accounting in the AAA model?

_d) Logging the date and time a user logged in to the system_

6. Which of the following are most likely to be considered forms of authorization?

_c) allowing a user to access a specific file_
_e) assigning a role to a verified user_
