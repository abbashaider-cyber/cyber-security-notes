# Networking Complete Study Plan — SOC L1

---

## Overview

```
Total Days     → 15 Days
Daily Time     → 4-5 Hours
Questions      → 10+ per topic
Focus          → SOC perspective
```

---

# DAY 1 — OSI MODEL

---

## Topics to Cover

```
→ 7 layers and their functions
→ Protocols at each layer
→ PDU names at each layer
→ Attacks at each layer
→ OSI vs TCP/IP model
```

## Layer Reference

```
Layer 7 → Application  → HTTP, DNS, FTP, SMTP
Layer 6 → Presentation → SSL/TLS, Encoding
Layer 5 → Session      → Session management
Layer 4 → Transport    → TCP, UDP, Ports
Layer 3 → Network      → IP, ICMP, ARP
Layer 2 → Data Link    → MAC, Ethernet, Switches
Layer 1 → Physical     → Cables, Signals, Hubs
```

## PDU Names

```
Layer 7-5 → Data
Layer 4   → Segment (TCP) / Datagram (UDP)
Layer 3   → Packet
Layer 2   → Frame
Layer 1   → Bits
```

## Attacks Per Layer

```
Layer 7 → SQLi, XSS, Phishing, HTTP Flood
Layer 6 → SSL Stripping, Weak Cipher
Layer 5 → Session Hijacking
Layer 4 → SYN Flood, Port Scanning
Layer 3 → IP Spoofing, ICMP Flood
Layer 2 → ARP Poisoning, MAC Spoofing
Layer 1 → Physical Tapping
```

## 10 Questions — Day 1

```
Q1.  Name all 7 layers of the OSI model from bottom to top.

Q2.  What is the PDU name at Layer 2 and Layer 3?

Q3.  Which layer does a switch operate at?
     Which layer does a router operate at?

Q4.  At which OSI layer does ARP poisoning occur?
     Explain why.

Q5.  What protocols operate at Layer 4?
     What is the difference between them?

Q6.  A SYN flood attack targets which OSI layer?
     Explain how it works.

Q7.  What is the difference between OSI model
     and TCP/IP model?
     How many layers does TCP/IP have?

Q8.  SSL/TLS operates at which OSI layer?
     What does it protect?

Q9.  An attacker sends a packet with a fake
     source IP address. Which OSI layer is
     being attacked? What attack is this?

Q10. Encapsulation happens at which layers?
     Explain the process of data going from
     Application layer to Physical layer.

Bonus Q11. A web application is vulnerable to
           SQL injection. Which OSI layer is
           being exploited?

Bonus Q12. What is the memory trick to remember
           OSI layers? Name two different tricks.
```

## Practice Task

```
Draw the OSI model on paper
Write 2 protocols for each layer
Write 1 attack for each layer
Compare with TCP/IP model
```

---

# DAY 2 — TCP/IP MODEL + IP ADDRESSING

---

## Topics to Cover

```
→ TCP/IP 4 layers
→ IPv4 structure and format
→ IPv6 basics
→ Private IP ranges
→ Special IP addresses
→ IP classes (A, B, C)
→ Classful vs Classless
```

## IPv4 Private Ranges

```
Class A → 10.0.0.0     to 10.255.255.255
Class B → 172.16.0.0   to 172.31.255.255
Class C → 192.168.0.0  to 192.168.255.255
```

## Special Addresses

```
127.0.0.1       → Localhost / Loopback
169.254.x.x     → APIPA (DHCP failed)
255.255.255.255 → Broadcast (all devices)
0.0.0.0         → Default route / All interfaces
```

## IP Classes

```
Class A → 1-126    → /8  default → 16M hosts
Class B → 128-191  → /16 default → 65K hosts
Class C → 192-223  → /24 default → 254 hosts
Class D → 224-239  → Multicast
Class E → 240-255  → Reserved/Research
```

## 10 Questions — Day 2

```
Q1.  What are the 4 layers of the TCP/IP model?
     Map each layer to corresponding OSI layers.

Q2.  What is the private IP range for Class B?
     Give one example of a Class B private IP.

Q3.  A device shows IP address 169.254.10.5.
     What does this indicate?
     What is the name for this type of address?

Q4.  What is the difference between
     127.0.0.1 and 0.0.0.0?

Q5.  A packet arrives from source IP 10.5.6.7
     on your internet-facing firewall.
     Is this normal or suspicious? Why?

Q6.  What is the default subnet mask
     for a Class C network?

Q7.  What is the total number of bits in an IPv4 address?
     How is it divided into octets?

Q8.  Why was IPv6 created?
     How many bits does IPv6 use?
     Give one example of an IPv6 address.

Q9.  What is the difference between
     Classful and Classless addressing?

Q10. You see traffic coming from
     192.168.1.50 on your external network logs.
     What is suspicious about this?
     What attack could this indicate?

Bonus Q11. What is NAT and why is it
           important for IPv4?

Bonus Q12. What is the broadcast address
           for the 192.168.1.0/24 network?
```

## Practice Task

```
Run ipconfig (Windows) or ifconfig (Linux)
Identify your private IP
Find your default gateway
Check your DNS server
Try ping 127.0.0.1
Try ping 8.8.8.8
```

---

# DAY 3 — SUBNETTING PART 1

---

## Topics to Cover

```
→ What is subnetting and why
→ Subnet mask in binary
→ CIDR notation
→ Block size calculation
→ Network ID, Broadcast, Hosts
→ First and Last valid host
→ /24 to /30 range
```

## Key Formulas

```
Subnet Mask  → Convert prefix to binary
Block Size   → 256 - last octet of subnet mask
Hosts        → 2^(32 - CIDR) - 2
Network ID   → Round down IP to nearest multiple
               of block size
Broadcast    → Network ID + Block Size - 1
First Host   → Network ID + 1
Last Host    → Broadcast - 1
```

## Bit Values Reference

```
Position → 128  64  32  16   8   4   2   1
/25      →   1   0   0   0   0   0   0   0 = 128
/26      →   1   1   0   0   0   0   0   0 = 192
/27      →   1   1   1   0   0   0   0   0 = 224
/28      →   1   1   1   1   0   0   0   0 = 240
/29      →   1   1   1   1   1   0   0   0 = 248
/30      →   1   1   1   1   1   1   0   0 = 252
```

## 10 Questions — Day 3

```
Q1.  What is the subnet mask for /27?
     Write it in both decimal and binary.

Q2.  How many usable hosts are in a /29 network?
     Show your calculation.

Q3.  For IP 192.168.1.100/26:
     a) What is the subnet mask?
     b) What is the block size?
     c) What is the Network ID?
     d) What is the Broadcast address?
     e) What is the first valid host?
     f) What is the last valid host?

Q4.  What is the difference between
     /30 and /29 networks?
     Which has more hosts?

Q5.  A company has 50 computers.
     Which subnet mask should they use
     to minimize IP address waste?
     (/24, /26, /27, or /28?)

Q6.  For 10.0.0.50/26:
     a) Network ID?
     b) Broadcast?
     c) How many usable hosts?

Q7.  Why do we subtract 2 from
     the total number of hosts?
     What are those 2 addresses used for?

Q8.  What does CIDR stand for?
     What problem does it solve?

Q9.  Convert 255.255.255.240
     to CIDR notation.

Q10. You see traffic from
     192.168.1.0 destined for
     192.168.1.255 in your logs.
     What type of traffic is this?
     Is it suspicious?

Bonus Q11. For 172.16.5.200/28:
           What subnet does this IP belong to?
           (Show all 8 subnets for this /28)

Bonus Q12. What is a wildcard mask?
           How is it different from subnet mask?
           What is the wildcard for /27?
```

## Practice Task

```
Solve these without calculator:
1. 192.168.10.150/25 → All 8 values
2. 192.168.1.65/27   → All 8 values
3. 10.0.0.50/26      → All 8 values
```

---

# DAY 4 — SUBNETTING PART 2

---

## Topics to Cover

```
→ 3rd octet subnetting (/17 to /24)
→ 2nd octet subnetting (/9 to /16)
→ Classful vs Classless examples
→ AND operation for Network ID
→ First Network ID and Last Network ID
→ 8 things to find in each question
```

## Mixed Octet Rule

```
/1  to /8  → 2nd octet is mixed
/9  to /16 → 2nd octet is mixed
/17 to /24 → 3rd octet is mixed
/25 to /32 → 4th octet is mixed
```

## 8 Things to Find

```
1. Subnet Mask
2. Network Count (2^ON bits of mixed octet)
3. Block Size (256 - mixed octet value)
4. Usable Hosts (2^OFF bits - 2)
5. First Network ID
6. First Valid Host
7. Last Valid Host
8. Broadcast ID
   + Last Network ID (bonus)
```

## 10 Questions — Day 4

```
Q1.  For 172.16.50.10/20:
     a) Which octet is mixed?
     b) What is the subnet mask?
     c) What is the block size?
     d) What is the Network ID?
     e) What is the Broadcast?
     f) How many hosts?

Q2.  For 10.7.8.6/12:
     a) Which octet is mixed?
     b) What is the subnet mask?
     c) First Network ID?
     d) Last Network ID?

Q3.  What is the difference between
     /20 and /22 subnets?
     Which gives more hosts?

Q4.  For 10.5.7.6/15:
     a) Subnet mask?
     b) Block size?
     c) Network ID?
     d) Broadcast?

Q5.  A company has 5000 devices.
     Which subnet prefix would you recommend?
     (/20, /21, /22, or /23?)

Q6.  Perform AND operation to find
     Network ID for 172.16.50.20/20:
     Show binary AND step by step.

Q7.  For 192.168.7.5/19:
     How many subnets are created?
     How many hosts per subnet?

Q8.  What is the Last Network ID
     for 10.0.0.0/12?

Q9.  You see a firewall rule:
     permit ip 172.16.0.0/13 any
     What range of IPs does this cover?

Q10. A router has interface IP 10.7.0.1/15.
     Device 10.5.255.254 tries to communicate.
     Are they in the same subnet?
     How do you verify?

Bonus Q11. Explain the difference between
           Classful, Class-based, and
           Classless networking with examples.

Bonus Q12. For 10.168.7.30/8:
           What type of network is this?
           (Classful or Classless?)
           Find all 8 values.
```

## Practice Task

```
Solve all 8 values for:
1. 172.168.30.20/18
2. 10.8.3.2/11
3. 192.168.7.15/26
4. 10.168.6.20/19
```

---

# DAY 5 — TCP PROTOCOL

---

## Topics to Cover

```
→ TCP header fields
→ TCP flags (SYN, ACK, FIN, RST, PSH, URG)
→ 3-way handshake
→ 4-way termination
→ Sequence and Acknowledgment numbers
→ TCP states
→ Flow control and window size
→ TCP attacks
```

## TCP Flags

```
SYN → Synchronize — Start connection
ACK → Acknowledge — Confirm receipt
FIN → Finish — End connection gracefully
RST → Reset — Abruptly close connection
PSH → Push — Send data immediately
URG → Urgent — Priority data
```

## TCP States

```
LISTEN      → Waiting for connection
SYN_SENT    → SYN sent, waiting for SYN+ACK
SYN_RECEIVED→ SYN received, sent SYN+ACK
ESTABLISHED → Active connection
FIN_WAIT_1  → FIN sent
FIN_WAIT_2  → ACK received for FIN
CLOSE_WAIT  → FIN received from remote
LAST_ACK    → Waiting for final ACK
TIME_WAIT   → Waiting before closing
CLOSED      → No connection
```

## 10 Questions — Day 5

```
Q1.  Explain the TCP 3-way handshake step by step.
     What flags are used in each step?

Q2.  What is the difference between
     FIN and RST flags?
     When would you see each in Wireshark?

Q3.  A server is in SYN_RECEIVED state for
     thousands of connections.
     What attack is happening?
     How does it work?

Q4.  What does the TCP Window Size field do?
     What happens when window size becomes 0?

Q5.  Explain the TCP 4-way termination process.
     Why is it 4-way and not 3-way?

Q6.  Write the Wireshark filter to capture:
     a) Only SYN packets (not SYN+ACK)
     b) Only RST packets
     c) Only FIN packets

Q7.  What is the difference between
     Sequence Number and Acknowledgment Number?
     Why are they important?

Q8.  An attacker sends RST packets to
     active TCP connections.
     What is this attack called?
     What is its impact?

Q9.  Run netstat -an on your machine.
     What states can you see?
     What does LISTEN mean?
     What does ESTABLISHED mean?

Q10. What is TCP session hijacking?
     How does an attacker use sequence numbers
     to perform this attack?

Bonus Q11. What is the TIME_WAIT state?
           Why does it exist?
           How long does it typically last?

Bonus Q12. What is TCP keep-alive?
           Why is it important for SOC analysts?
```

## Practice Task

```
Open Wireshark
Capture traffic while browsing a website
Find the TCP 3-way handshake
Identify SYN, SYN+ACK, ACK packets
Follow TCP Stream
Find the connection termination
```

---

# DAY 6 — UDP PROTOCOL

---

## Topics to Cover

```
→ UDP header structure
→ UDP characteristics
→ UDP vs TCP comparison
→ When to use UDP
→ UDP-based protocols
→ UDP attacks
→ UDP in SOC context
```

## UDP Header Fields

```
Source Port      → 16 bits
Destination Port → 16 bits
Length           → 16 bits
Checksum         → 16 bits (optional)
Data             → Variable
Total header     → Only 8 bytes!
```

## Common UDP Services

```
Port 53  → DNS
Port 67  → DHCP Server
Port 68  → DHCP Client
Port 69  → TFTP
Port 123 → NTP
Port 161 → SNMP
Port 162 → SNMP Trap
Port 514 → Syslog
Port 1194→ OpenVPN
```

## 10 Questions — Day 6

```
Q1.  What are 5 key differences between
     TCP and UDP?
     Give one real-world example for each.

Q2.  Why does DNS use UDP instead of TCP?
     When does DNS switch to TCP?

Q3.  A SOC alert shows UDP traffic on
     port 53 with very large payloads
     (500+ bytes). What could this indicate?
     What attack uses DNS with large payloads?

Q4.  What is a UDP flood attack?
     How is it different from a SYN flood?

Q5.  What is a DNS amplification attack?
     Why is UDP important in this attack?
     What is the amplification factor?

Q6.  Write Wireshark filter for:
     a) All UDP traffic
     b) UDP traffic on port 53
     c) Large UDP packets (over 512 bytes)

Q7.  NTP is UDP-based. How can NTP
     be abused for DDoS attacks?

Q8.  Why is UDP used for VoIP and
     video streaming instead of TCP?
     What happens if UDP packets are lost
     in these applications?

Q9.  What is SNMP? Why is it UDP-based?
     What security risks does SNMPv1 have?

Q10. A device is sending large amounts
     of UDP traffic to random ports
     on a target. What is this attack?
     How would you detect it in Wireshark?

Bonus Q11. What is connectionless communication?
           Give 3 protocols that use it.

Bonus Q12. Syslog uses UDP port 514.
           What is the SOC significance of
           Syslog? What logs does it forward?
```

## Practice Task

```
Wireshark capture:
Filter: udp
Observe DNS queries
Filter: udp.port == 53
Look at DNS request and response sizes
Filter: udp.length > 100
Note which applications generate large UDP
```

---

# DAY 7 — ICMP PROTOCOL

---

## Topics to Cover

```
→ ICMP purpose and function
→ ICMP message types and codes
→ Ping operation
→ Traceroute operation
→ TTL concept
→ ICMP attacks
→ ICMP in SOC investigations
```

## Important ICMP Types

```
Type 0  → Echo Reply (ping response)
Type 3  → Destination Unreachable
Type 4  → Source Quench (deprecated)
Type 5  → Redirect
Type 8  → Echo Request (ping)
Type 11 → Time Exceeded (TTL expired)
Type 12 → Parameter Problem
```

## Type 3 Codes

```
Code 0  → Network Unreachable
Code 1  → Host Unreachable
Code 2  → Protocol Unreachable
Code 3  → Port Unreachable
Code 4  → Fragmentation Needed
Code 13 → Administratively Prohibited (Firewall)
```

## Default TTL Values

```
Windows          → 128
Linux/Mac/Android→ 64
Cisco Router     → 255
Solaris          → 255
```

## 10 Questions — Day 7

```
Q1.  What is ICMP?
     At which OSI layer does it operate?
     Does it use ports? Why or why not?

Q2.  You ping a remote host and get:
     Reply from 8.8.8.8: TTL=117
     What OS is likely running on 8.8.8.8?
     How many hops away is it?

Q3.  Explain how traceroute works.
     What ICMP type does it use?
     How does it discover each hop?

Q4.  What is an ICMP Flood attack?
     How would you detect it in Wireshark?
     Write the filter.

Q5.  What is a Smurf Attack?
     How does it use ICMP?
     Why is it effective?

Q6.  What is ICMP Tunneling?
     How can malware use ICMP for C2?
     What are the detection indicators?

Q7.  An ICMP Type 3 Code 13 message
     is received. What does this mean?
     What device likely sent it?

Q8.  What is Ping of Death?
     How does it work?
     Is it still effective today?

Q9.  Write Wireshark filters for:
     a) All ICMP traffic
     b) Only ping requests
     c) Only ping replies
     d) TTL exceeded messages
     e) Large ICMP packets (possible tunneling)

Q10. A security team blocks all ICMP
     at the perimeter firewall.
     What are the pros and cons
     of this approach?

Bonus Q11. What is ICMP redirect?
           How can it be used for MITM attack?

Bonus Q12. You see regular ICMP traffic
           every 60 seconds from an internal
           host to an external IP.
           What could this indicate?
           What is this behavior called?
```

## Practice Task

```
Run: ping google.com
     Note TTL value
     Calculate how many hops

Run: tracert google.com (Windows)
     traceroute google.com (Linux)
     Note each hop

Wireshark:
Filter: icmp
Observe Echo Request and Echo Reply
Find TTL values
```

---

# DAY 8 — DNS COMPLETE

---

## Topics to Cover

```
→ DNS purpose and hierarchy
→ DNS resolution process (all steps)
→ DNS record types
→ DNS commands (nslookup, dig)
→ DNS security (SPF, DKIM, DMARC)
→ DNS attacks (all types)
→ DNS in SOC investigations
```

## DNS Record Types

```
A     → Domain to IPv4 address
AAAA  → Domain to IPv6 address
CNAME → Alias to another domain
MX    → Mail server location
TXT   → Text info (SPF, DKIM, verification)
PTR   → IP to domain (reverse lookup)
NS    → Name server for domain
SOA   → Start of Authority (zone info)
SRV   → Service location
CAA   → Certificate Authority Authorization
```

## DNS Attacks Summary

```
DNS Spoofing      → Fake IP in cache
DNS Cache Poisoning→ Corrupt resolver cache
DNS Tunneling     → Data hidden in DNS
DNS Amplification → DDoS using DNS
DNS Hijacking     → Wrong DNS server
NXDOMAIN Attack   → Non-existent domains
DGA               → Random domain generation
Zone Transfer     → Full DNS data copy
```

## 10 Questions — Day 8

```
Q1.  Explain the complete DNS resolution process
     step by step starting from a user typing
     google.com in their browser.

Q2.  What is the difference between:
     a) DNS Recursive Resolver
     b) Root Name Server
     c) TLD Name Server
     d) Authoritative Name Server

Q3.  What is a PTR record?
     In what SOC scenarios is it useful?
     Write the nslookup command for
     reverse lookup of 8.8.8.8

Q4.  Explain DNS Cache Poisoning.
     How does it work?
     What is its impact on users?
     How does DNSSEC prevent it?

Q5.  What is DNS Tunneling?
     How do attackers use it for:
     a) Data exfiltration
     b) C2 communication
     What are 5 detection indicators?

Q6.  What is a DGA (Domain Generation Algorithm)?
     How do malware families use it?
     What pattern would you see in Wireshark/SIEM?

Q7.  Write Wireshark filters for:
     a) All DNS traffic
     b) DNS queries only (not responses)
     c) DNS NXDOMAIN responses
     d) Large DNS packets (tunneling indicator)
     e) DNS queries for specific domain

Q8.  What is DNS amplification attack?
     Why is DNS ANY query dangerous?
     What is the typical amplification factor?

Q9.  What are SPF, DKIM, and DMARC?
     What DNS record type stores SPF?
     How do they prevent email spoofing?

Q10. As a SOC analyst you see:
     - Host making 1000+ DNS queries/minute
     - Queries contain random long subdomains
     - 99% result in NXDOMAIN
     What attack is this?
     What steps would you take?

Bonus Q11. What is a DNS Sinkhole?
           How does a SOC use it to
           detect infected machines?

Bonus Q12. Explain the difference between:
           DNS over UDP (port 53)
           DNS over TCP (port 53)
           DNS over TLS/DoT (port 853)
           DNS over HTTPS/DoH (port 443)
```

## Practice Task

```
Windows/Linux commands:
nslookup google.com
nslookup -type=MX google.com
nslookup -type=TXT google.com
nslookup 8.8.8.8 (reverse)

Linux:
dig google.com
dig google.com MX
dig google.com TXT
dig +trace google.com
dig @8.8.8.8 google.com

Wireshark:
Filter: dns
Observe query and response
Filter: dns.flags.rcode == 3 (NXDOMAIN)
```

---

# DAY 9 — HTTP AND HTTPS

---

## Topics to Cover

```
→ HTTP request/response structure
→ HTTP methods
→ HTTP status codes
→ HTTPS and TLS
→ HTTP headers (important ones)
→ HTTP attacks
→ Log analysis for HTTP
→ Burp Suite basics
```

## HTTP Methods

```
GET     → Retrieve data
POST    → Submit data
PUT     → Update/create resource
DELETE  → Remove resource
HEAD    → Get headers only
OPTIONS → Check allowed methods
PATCH   → Partial update
TRACE   → Diagnostic (disabled usually)
```

## HTTP Status Codes

```
1xx → Informational
2xx → Success     (200 OK, 201 Created)
3xx → Redirect    (301, 302, 304)
4xx → Client Error(400, 401, 403, 404, 429)
5xx → Server Error(500, 502, 503)

SOC Important:
200 → Normal
401 → Authentication failure → brute force?
403 → Forbidden → access control
404 → Not found → directory scanning?
429 → Too many requests → rate limit hit
500 → Server error → possible attack impact
```

## Important HTTP Headers

```
Host             → Target server
User-Agent       → Client software
Referer          → Previous page
Authorization    → Credentials
Cookie           → Session data
Content-Type     → Data format
X-Forwarded-For  → Original IP (behind proxy)
Set-Cookie       → Server sets cookie
Content-Length   → Body size
```

## 10 Questions — Day 9

```
Q1.  What is the difference between
     HTTP GET and POST?
     In what attack scenarios is POST misused?

Q2.  You see hundreds of 401 responses
     in web server logs from same IP.
     What is happening?
     What steps would you take?

Q3.  What does HTTP status code 403 mean?
     How is it different from 401?
     What could cause a spike in 403 errors?

Q4.  Explain HTTPS and TLS.
     What does TLS protect?
     Can you still analyze HTTPS traffic
     in Wireshark? How?

Q5.  What is SSL stripping?
     How does it work?
     How can a user detect it?
     How does HSTS prevent it?

Q6.  In Apache/Nginx access logs you see:
     192.168.1.50 GET /admin/../../../etc/passwd
     What attack is this?
     What vulnerability is being exploited?

Q7.  Write Wireshark filters for:
     a) All HTTP traffic
     b) HTTP POST requests only
     c) HTTP responses with status 200
     d) HTTP with specific User-Agent

Q8.  What is a HTTP Flood attack?
     How is it different from a SYN flood?
     Why is it harder to detect?

Q9.  What does the User-Agent string reveal?
     What does an unusual User-Agent
     (like sqlmap/1.0, nikto, curl)
     indicate in web logs?

Q10. Analyze this log entry and explain
     what is happening:
     192.168.1.100 [GET]
     /login.php?user=admin'--&pass=anything
     HTTP 200

Bonus Q11. What is HTTP Request Smuggling?
           What is SSRF?
           Give a brief explanation of each.

Bonus Q12. What security headers should
           a web server have?
           Name and explain 5 important ones.
```

## Practice Task

```
Wireshark:
Open browser and visit an HTTP site
Filter: http
Find GET and POST requests
Look at HTTP headers
Follow TCP stream
Read the full HTTP conversation

Study common attack patterns in logs
```

---

# DAY 10 — ARP AND SWITCHING

---

## Topics to Cover

```
→ ARP operation
→ ARP cache
→ Gratuitous ARP
→ ARP attacks
→ Switch operation
→ MAC address table (CAM table)
→ Switch attacks
→ VLANs
→ STP basics
→ Port security
```

## ARP Process

```
Step 1 → PC needs MAC for 192.168.1.1
Step 2 → ARP Request: Broadcast
         "Who has 192.168.1.1?"
Step 3 → Only 192.168.1.1 replies
         "I do! My MAC is AA:BB:CC"
Step 4 → PC stores in ARP cache
Step 5 → Communication starts
```

## ARP Cache Commands

```
Windows → arp -a         (view cache)
Windows → arp -d         (clear cache)
Linux   → arp -n         (view cache)
Linux   → ip neigh show  (modern way)
Router  → show arp       (Cisco)
```

## 10 Questions — Day 10

```
Q1.  Explain the complete ARP process.
     What type of packet is the ARP request?
     What type is the ARP reply?

Q2.  What is Gratuitous ARP?
     When is it used legitimately?
     How can attackers misuse it?

Q3.  Explain ARP Poisoning attack in detail.
     How does it enable a MITM attack?
     What data can the attacker see?

Q4.  Write Wireshark filters for:
     a) All ARP traffic
     b) ARP requests only
     c) ARP duplicate address detection

Q5.  How does a switch learn MAC addresses?
     What is the CAM table?
     What happens when switch gets a frame
     for an unknown MAC address?

Q6.  What is MAC flooding attack?
     How does it work?
     What is the impact?
     How would you detect it?

Q7.  What is a VLAN?
     How does it provide network segmentation?
     What security benefits does it offer?

Q8.  What is VLAN hopping attack?
     Explain double tagging technique.
     How do you prevent it?

Q9.  What is STP and why is it needed?
     What is a Root Bridge?
     What is an STP attack?
     What is BPDU Guard?

Q10. What is Dynamic ARP Inspection (DAI)?
     How does it prevent ARP poisoning?
     On which device is it configured?

Bonus Q11. What is port security on a switch?
           How do you configure it?
           What happens on a violation?

Bonus Q12. A host at 192.168.1.50 suddenly
           has the same MAC address as
           the default gateway in ARP table.
           What attack is this?
           What immediate steps do you take?
```

## Practice Task

```
Run: arp -a
Identify your gateway's MAC address
Note all devices in ARP cache

Wireshark:
Filter: arp
Observe ARP requests and replies
Ping a new device and watch ARP process
```

---

# DAY 11 — DHCP

---

## Topics to Cover

```
→ DHCP purpose
→ DORA process (Discover, Offer, Request, Ack)
→ DHCP lease
→ DHCP options
→ DHCP relay agent
→ DHCP attacks
→ DHCP in SOC investigations
```

## DHCP Process (DORA)

```
D → DISCOVER  Client broadcasts "Anyone have IP for me?"
               Source: 0.0.0.0 → Dest: 255.255.255.255
               Port: 68 → 67

O → OFFER     Server responds "I offer you 192.168.1.100"
               Port: 67 → 68

R → REQUEST   Client broadcasts "I accept 192.168.1.100"
               (Tells all servers which offer accepted)

A → ACK       Server confirms "192.168.1.100 is yours"
               Lease time included
```

## DHCP Information Provided

```
IP Address       → 192.168.1.100
Subnet Mask      → 255.255.255.0
Default Gateway  → 192.168.1.1
DNS Server       → 8.8.8.8
Lease Time       → 8 hours (default)
Domain Name      → company.local
```

## 10 Questions — Day 11

```
Q1.  Explain the DHCP DORA process
     step by step.
     What ports are used?
     What protocol (TCP/UDP)?

Q2.  What is DHCP lease time?
     What happens when:
     a) 50% of lease expires?
     b) 87.5% of lease expires?
     c) 100% of lease expires?

Q3.  What is DHCP starvation attack?
     How does an attacker perform it?
     What is the impact on the network?

Q4.  What is a Rogue DHCP server attack?
     What false information can attacker provide?
     How does this enable MITM?

Q5.  A user's IP is 169.254.45.67.
     What does this tell you?
     What should you check?
     How do you fix it?

Q6.  What is a DHCP relay agent?
     When is it needed?
     Which device runs it?

Q7.  Write Wireshark filters for:
     a) All DHCP traffic
     b) DHCP Discover packets only
     c) DHCP Offer packets only

Q8.  How do you assign a specific IP
     to a specific device via DHCP?
     What is this called?
     What information is needed?

Q9.  As a SOC analyst you see:
     Multiple DHCP servers responding
     on the same network segment.
     What is this?
     What immediate steps do you take?

Q10. What information in DHCP logs
     is important for SOC investigations?
     How can you trace an attack back
     to a specific device using DHCP logs?

Bonus Q11. What is DHCP snooping?
           How does it prevent rogue DHCP?
           Where is it configured?

Bonus Q12. What is the difference between
           DHCP and static IP assignment?
           When should you use each?
           What are the security implications?
```

## Practice Task

```
Windows:
ipconfig /all (see DHCP info)
ipconfig /release (release IP)
ipconfig /renew (get new IP)

Wireshark:
Filter: bootp (DHCP filter)
Run ipconfig /renew
Watch DORA process in Wireshark
Identify all 4 packets
```

---

# DAY 12 — NETWORK DEVICES AND ARCHITECTURE

---

## Topics to Cover

```
→ Hub, Switch, Router, Firewall
→ IDS vs IPS
→ WAF (Web Application Firewall)
→ Proxy Server
→ Load Balancer
→ DMZ architecture
→ Network segmentation
→ Defense in depth
```

## Device Comparison

```
Hub      → Layer 1, broadcasts to all ports
Switch   → Layer 2, MAC based forwarding
Router   → Layer 3, IP based routing
Firewall → Layer 3-7, packet filtering
IDS      → Detects, generates alerts only
IPS      → Detects AND blocks inline
WAF      → Layer 7, web application protection
Proxy    → Intermediary, caches, filters
```

## IDS vs IPS

```
Feature      IDS              IPS
─────────────────────────────────────
Action    → Alert only      Alert + Block
Position  → Out of band     Inline
Risk      → No impact       False positive risk
Detection → Same            Same
Examples  → Snort (passive) Snort (inline)
```

## DMZ Architecture

```
Internet
    ↓
[Firewall 1 - Outer]
    ↓
[DMZ Zone]
├── Web Server
├── Mail Server
└── DNS Server
    ↓
[Firewall 2 - Inner]
    ↓
[Internal Network]
├── Database Server
├── File Server
└── Workstations
```

## 10 Questions — Day 12

```
Q1.  What is the difference between
     a hub and a switch?
     Why are hubs a security risk?

Q2.  What is the difference between
     IDS and IPS?
     Which would you place inline?
     What are the risks of each?

Q3.  What is a WAF?
     What attacks does it protect against?
     How is it different from a regular firewall?

Q4.  What is a DMZ?
     Why is it important?
     What types of servers go in a DMZ?

Q5.  What is a proxy server?
     What are the security benefits?
     What is a reverse proxy?

Q6.  Explain defense in depth.
     Give an example with 5 different
     security controls working together.

Q7.  What is network segmentation?
     How does it limit the blast radius
     of a security incident?

Q8.  What is a Next Generation Firewall (NGFW)?
     How is it different from a traditional firewall?
     What additional features does it have?

Q9.  You are designing a secure network
     for a company with:
     - Web servers (public facing)
     - Database servers (internal)
     - Employee workstations
     Draw the network architecture
     with appropriate security zones.

Q10. What is the difference between:
     Stateless firewall
     Stateful firewall
     Application-aware firewall
     Give example of what each can/cannot detect.

Bonus Q11. What is a honeypot?
           How is it used in a SOC?
           What is a honeynet?

Bonus Q12. What is Zero Trust architecture?
           How is it different from
           traditional perimeter security?
```

## Practice Task

```
Draw a complete network architecture including:
- Internet
- Outer firewall
- DMZ with web/mail servers
- Inner firewall
- Internal network with VLANs
- IDS/IPS placement
- Proxy server placement
```

---

# DAY 13 — NETWORK ATTACKS COMPLETE

---

## Topics to Cover

```
→ Reconnaissance attacks
→ DoS and DDoS attacks
→ Man in the Middle attacks
→ Spoofing attacks
→ Password attacks (network)
→ Wireless attacks
→ Protocol-specific attacks
→ Detection and prevention
```

## Attack Categories

```
RECONNAISSANCE
→ Passive (OSINT, Shodan, WHOIS)
→ Active (Nmap, port scan, banner grab)

DoS/DDoS
→ SYN Flood
→ UDP Flood
→ ICMP Flood
→ HTTP Flood
→ Amplification (DNS, NTP)
→ Smurf Attack
→ Ping of Death
→ Slowloris

MITM
→ ARP Poisoning
→ SSL Stripping
→ Rogue Access Point
→ Evil Twin
→ Session Hijacking
→ BGP Hijacking

SPOOFING
→ IP Spoofing
→ MAC Spoofing
→ DNS Spoofing
→ Email Spoofing

WIRELESS
→ WPA2 Cracking
→ WPS Attack
→ Deauth Attack
→ Evil Twin
```

## 10 Questions — Day 13

```
Q1.  What is the difference between
     active and passive reconnaissance?
     Give 3 examples of each.
     Which is harder to detect? Why?

Q2.  Explain SYN flood attack in detail:
     a) How does it work?
     b) What is the impact?
     c) How do you detect it?
     d) How do you prevent it?
     e) What is SYN cookie?

Q3.  What is DNS amplification attack?
     a) What makes DNS ideal for amplification?
     b) What is the amplification factor?
     c) How do you prevent your DNS
        server from being abused?

Q4.  Explain ARP Poisoning MITM attack.
     What is the complete attack flow?
     What data can attacker capture?
     How do you detect it?

Q5.  What is credential stuffing?
     How is it different from brute force?
     Why is it effective?
     What defenses work against it?

Q6.  A user connects to "CompanyWiFi"
     at the office but the real network
     is also named "CompanyWiFi".
     What attack is happening?
     What are the risks?

Q7.  What is the difference between:
     a) SYN Flood (DoS)
     b) DDoS
     c) Amplification DDoS
     d) Application Layer DDoS
     Explain detection for each.

Q8.  What is a Slowloris attack?
     How is it different from other DoS attacks?
     Why is it effective?
     What server configuration prevents it?

Q9.  As a SOC analyst you receive alert:
     "Same device MAC address as gateway"
     What attack is this?
     What are your immediate steps?
     What commands do you run?

Q10. What is BGP hijacking?
     Has it happened in real life?
     What are the impacts?
     How is it prevented?

Bonus Q11. What is WPS attack?
           What vulnerability does it exploit?
           How do you prevent it?

Bonus Q12. Explain the kill chain model
           for a network attack.
           Name all 7 phases and
           how SOC can detect each.
```

## Practice Task

```
Nmap practice (on your own lab):
nmap -sS [target]
nmap -A [target]
nmap -sV [target]
nmap -p- [target]

Wireshark practice:
Capture different attack simulations
Identify attack patterns
```

---

# DAY 14 — NETWORK SECURITY TOOLS

---

## Topics to Cover

```
→ Wireshark advanced usage
→ Nmap advanced scans
→ TCPDump
→ Netstat/SS
→ Snort IDS
→ Network monitoring tools
→ Threat intelligence tools
→ Packet analysis methodology
```

## Wireshark Important Filters

```
Basic:
tcp, udp, dns, http, icmp, arp, ftp

IP Filters:
ip.addr == 192.168.1.1
ip.src == 10.0.0.5
ip.dst == 8.8.8.8

Port Filters:
tcp.port == 443
tcp.dstport == 80
tcp.srcport == 4444

Flag Filters:
tcp.flags.syn == 1
tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.reset == 1
tcp.flags.fin == 1

Attack Detection:
arp.duplicate-address-detected
dns.flags.rcode == 3
dns and frame.len > 512
tcp.analysis.retransmission
http.request.method == "POST"
frame.len > 1000 and icmp
```

## Nmap Scan Types

```
-sS → SYN Stealth scan (default)
-sT → TCP Connect scan
-sU → UDP scan
-sA → ACK scan (firewall detection)
-sN → NULL scan (no flags)
-sF → FIN scan
-sX → XMAS scan
-sP → Ping scan (host discovery)
-sV → Version detection
-O  → OS detection
-A  → Aggressive (OS+Version+Scripts)
-p- → All 65535 ports
```

## 10 Questions — Day 14

```
Q1.  What is the difference between
     Wireshark display filters and capture filters?
     Give 3 examples of each.

Q2.  You are analyzing a PCAP file.
     Write Wireshark filters to detect:
     a) SYN flood attack
     b) ARP poisoning
     c) DNS tunneling
     d) Port scanning
     e) Brute force (HTTP)

Q3.  What is the difference between:
     nmap -sS (SYN scan)
     nmap -sT (TCP connect scan)
     nmap -sU (UDP scan)
     When would you use each?

Q4.  How do you use Nmap to detect
     vulnerabilities on a target host?
     What is NSE (Nmap Scripting Engine)?

Q5.  What is TCPDump?
     How is it different from Wireshark?
     Write TCPDump command to:
     a) Capture all traffic on eth0
     b) Capture only port 443 traffic
     c) Save to a file
     d) Read from a file

Q6.  What does netstat -tlnp show?
     What does ss -tulnp show?
     Why is this useful in incident response?

Q7.  What is Snort?
     What are its 3 operating modes?
     Write a basic Snort rule to detect
     someone scanning port 23 (Telnet).

Q8.  What is VirusTotal?
     How do you use it in SOC investigations?
     What types of submissions can you make?

Q9.  What is threat intelligence?
     What are IOCs (Indicators of Compromise)?
     Give 5 examples of different IOC types.

Q10. Walk through your methodology for
     analyzing a suspicious PCAP file.
     What are the steps you would take?
     What do you look for first?

Bonus Q11. What is Zeek (formerly Bro)?
           How is it different from Wireshark?
           What type of logs does it generate?

Bonus Q12. What is YARA?
           How are YARA rules used in SOC?
           Write a simple YARA rule concept.
```

## Practice Task

```
Download sample PCAP files from:
malware-traffic-analysis.net
wireshark.org/tools/sample-captures.html

Analyze each PCAP:
1. What protocols are present?
2. What is the source and destination?
3. Is there anything suspicious?
4. Can you identify the attack?

TCPDump practice:
tcpdump -i eth0
tcpdump -i eth0 port 80
tcpdump -i eth0 -w capture.pcap
tcpdump -r capture.pcap
```

---

# DAY 15 — COMPLETE REVISION AND MOCK TEST

---

## Topics to Revise

```
Day 1  → OSI Model
Day 2  → IP Addressing
Day 3  → Subnetting Part 1
Day 4  → Subnetting Part 2
Day 5  → TCP Protocol
Day 6  → UDP Protocol
Day 7  → ICMP
Day 8  → DNS
Day 9  → HTTP/HTTPS
Day 10 → ARP and Switching
Day 11 → DHCP
Day 12 → Network Devices
Day 13 → Network Attacks
Day 14 → Security Tools
```

## Final Mock Test — 50 Questions

### Section 1 — OSI and Protocols (10 Questions)

```
1. Which OSI layer is responsible for
   end-to-end communication and uses ports?

2. A frame travels at which OSI layer?
   A packet travels at which layer?

3. What is the PDU at the Transport layer?

4. SSL/TLS operates at which OSI layer?

5. Match these protocols to OSI layers:
   ARP, HTTP, IP, TCP, Ethernet

6. A SYN flood targets which layer?

7. What are the 4 layers of TCP/IP model?

8. TCP connection uses which OSI layer(s)?

9. What protocol resolves IP to MAC?

10. Which layer does a router operate at?
```

### Section 2 — IP Addressing and Subnetting (10 Questions)

```
11. What is the private IP range for Class A?

12. Find network ID for 192.168.10.50/27

13. How many usable hosts in a /29?

14. What is the subnet mask for /20?

15. 169.254.x.x indicates what condition?

16. Find broadcast for 172.16.5.100/22

17. Convert 255.255.255.192 to CIDR notation

18. Find all 8 values for 10.5.6.7/15

19. Why do we subtract 2 from host count?

20. What is the block size for /26?
```

### Section 3 — Network Protocols (10 Questions)

```
21. What happens at 50% of DHCP lease time?

22. What ICMP type is a ping request?

23. DNS TTL 0 in a response - what could
    this indicate from a security perspective?

24. Write Wireshark filter for SYN flood

25. DHCP uses which protocol - TCP or UDP?

26. What is the TCP flag for urgent data?

27. What ICMP type means TTL expired?

28. DNS amplification uses which record type?

29. What does HTTP 403 mean?

30. ARP reply is unicast or broadcast?
```

### Section 4 — Network Attacks (10 Questions)

```
31. What is credential stuffing?

32. Explain how Smurf attack works.

33. What is the difference between
    DoS and DDoS?

34. ARP poisoning enables what type of attack?

35. What is VLAN hopping?

36. Password spraying vs brute force?

37. What is SSL stripping?

38. Explain DNS cache poisoning.

39. What is Slowloris attack?

40. What makes amplification attacks effective?
```

### Section 5 — SOC Scenarios (10 Questions)

```
41. You see 10,000 SYN packets from
    one IP in 1 minute.
    What is the attack?
    What filter in Wireshark?

42. Internal host making DNS queries
    with 50+ character subdomains.
    What is suspicious?
    What attack might this be?

43. User cannot connect to network.
    Their IP is 169.254.10.5.
    What is the problem?
    How do you fix it?

44. Web server logs show:
    GET /index.php?id=1 UNION SELECT...
    What attack is this?

45. Same MAC address appearing for
    two different IPs in your network.
    What attack is happening?

46. You capture PCAP with regular
    outbound connections every 30 seconds
    to same external IP.
    What is this behavior called?
    What does it indicate?

47. DHCP pool is exhausted.
    No new devices can get IPs.
    What attack likely caused this?
    How do you confirm?

48. Web server is responding slowly.
    Netstat shows thousands of
    CLOSE_WAIT connections.
    What attack is this?

49. Nmap scan from external IP
    detected on your network.
    What phase of attack is this?
    What do you do?

50. You find a new admin account
    created at 3 AM on a server.
    Walk through your investigation steps.
```

## Scoring and Evaluation

```
Score 45-50 → Excellent — Interview Ready! ✅
Score 40-44 → Good — Minor revision needed
Score 35-39 → Average — Revisit weak areas
Score below 35 → Needs more practice — Revisit

Weak Area Identification:
Section 1 low → Revise OSI/Protocols (Day 1-2)
Section 2 low → Revise Subnetting (Day 3-4)
Section 3 low → Revise Protocols (Day 5-11)
Section 4 low → Revise Attacks (Day 13)
Section 5 low → More practice scenarios
```

---

# Complete Topic Checklist

```
OSI Model:
☐ All 7 layers with protocols
☐ PDU names at each layer
☐ Attacks per layer
☐ OSI vs TCP/IP difference

IP Addressing:
☐ Private IP ranges memorized
☐ Special addresses known
☐ IPv4 vs IPv6 basics
☐ IP classes

Subnetting:
☐ Subnet mask from CIDR
☐ Block size formula
☐ Network ID calculation
☐ Broadcast, first host, last host
☐ 3rd and 2nd octet subnetting

TCP:
☐ 3-way handshake
☐ 4-way termination
☐ All flags explained
☐ TCP states
☐ SYN flood detection

UDP:
☐ Header structure
☐ UDP vs TCP comparison
☐ UDP-based protocols
☐ UDP attacks

ICMP:
☐ Type 0, 3, 8, 11
☐ Ping and traceroute
☐ TTL values per OS
☐ ICMP attacks

DNS:
☐ Complete resolution process
☐ All record types
☐ DNS attacks (all 6 types)
☐ Commands (nslookup, dig)
☐ DNS sinkhole concept

HTTP/HTTPS:
☐ Methods
☐ Status codes (especially SOC relevant)
☐ TLS/HTTPS
☐ Attack detection in logs

ARP/Switching:
☐ ARP process
☐ ARP poisoning
☐ MAC flooding
☐ VLAN and VLAN hopping
☐ STP and attacks

DHCP:
☐ DORA process
☐ DHCP attacks
☐ APIPA

Network Devices:
☐ Hub vs Switch vs Router
☐ IDS vs IPS
☐ Firewall types
☐ DMZ architecture

Attacks:
☐ All DoS/DDoS types
☐ MITM attacks
☐ Spoofing attacks
☐ Wireless attacks
☐ Detection methods

Tools:
☐ Wireshark filters
☐ Nmap scan types
☐ TCPDump commands
☐ Netstat/SS usage
☐ Snort basics
```

---

# Important Port Numbers — Must Memorize

```
Port 20/21 → FTP (Data/Control)
Port 22    → SSH
Port 23    → Telnet
Port 25    → SMTP
Port 53    → DNS
Port 67/68 → DHCP
Port 80    → HTTP
Port 110   → POP3
Port 123   → NTP
Port 135   → RPC (Windows)
Port 137-139→ NetBIOS
Port 143   → IMAP
Port 161   → SNMP
Port 389   → LDAP
Port 443   → HTTPS
Port 445   → SMB
Port 514   → Syslog
Port 636   → LDAPS
Port 993   → IMAPS
Port 995   → POP3S
Port 1433  → MSSQL
Port 3306  → MySQL
Port 3389  → RDP
Port 4444  → Metasploit default
Port 5985  → WinRM HTTP
Port 8080  → HTTP alternate
Port 8443  → HTTPS alternate
```

---

# Wireshark Cheat Sheet

```
Protocol Filters:
tcp    udp    dns    http
icmp   arp    ftp    ssh
smb    dhcp (bootp)  ssl/tls

IP Filters:
ip.addr == x.x.x.x
ip.src == x.x.x.x
ip.dst == x.x.x.x

TCP Flag Filters:
tcp.flags.syn == 1
tcp.flags.ack == 1
tcp.flags.fin == 1
tcp.flags.reset == 1
tcp.flags.push == 1

Attack Detection Filters:
SYN Flood:
tcp.flags.syn==1 && tcp.flags.ack==0

ARP Poisoning:
arp.duplicate-address-detected

DNS Tunneling:
dns and frame.len > 512

HTTP Brute Force:
http.response.code == 401

Directory Scanning:
http.response.code == 404

SQL Injection (in URI):
http.request.uri contains "'"

Port Scan Detection:
tcp.flags.syn==1 && tcp.flags.ack==0

Large ICMP (Tunnel/Ping of Death):
icmp and frame.len > 100

DNS NXDOMAIN:
dns.flags.rcode == 3
```

---

# SOC Analyst Daily Networking Checklist

```
Every Morning:
☐ Check IDS/IPS alerts
☐ Review firewall logs for anomalies
☐ Check DNS query logs for tunneling
☐ Review failed authentication attempts
☐ Check bandwidth utilization

Attack Indicators to Watch:
☐ Multiple SYN without ACK → SYN Flood
☐ Same IP, different MACs → MAC Spoofing
☐ Two MACs for gateway IP → ARP Poisoning
☐ DHCP exhaustion → Starvation attack
☐ Regular timed connections → Beaconing
☐ Long DNS subdomains → DNS Tunneling
☐ Spike in 404 errors → Directory scanning
☐ Multiple 401 from same IP → Brute force
☐ Traffic to port 4444 → Metasploit
☐ ICMP with large payload → ICMP Tunneling
```

---

Bhai yeh complete 15-day networking plan hai! 🔥

```
Daily Commitment:
→ Study 4-5 hours
→ Answer all 10+ questions
→ Do practical tasks
→ Write notes in own words
→ Revise previous day in 30 min

Resources:
→ TryHackMe — Networking rooms
→ Professor Messer — YouTube
→ NetworkChuck — YouTube
→ Packet Tracer — Practice
→ Wireshark — Daily practice
→ malware-traffic-analysis.net — PCAP practice
