Task 1

- When we type dig google.com, the browser check its cache, then asks a DNS resolver to turn the name into an IP address. It opens a TCP connection to that IP and does a TLS handshake for HTTPS. It then sends an HTTP request, and Google's server returns the HTML.
- Record Types
A: maps a hostname to an IPV4 address
AAAA: maps a hostname to an IPV6 address
CNAME: makes one name an alias of another (canonical) name.
MX: names the mail servers that accept email for the domain, with priorities.
NS: names the authoritative name servers for the domain.


Task 2
 - IPv4 address is a 32-bit number that identifies a device on a network.
 - An address is written as four decimal numbers called octets, separated by dots. Each octet is 8 bits, so it ranges from  0 to 255.eg. 192.168.1.10
 - A subnet mask or CIDR prefix splits the address into a network part(192.168.1) and a host part(10)
A public IP is globally unique and routable on the internet. It is assigned by an Internet Registry, usually through your ISP. A private IP only works inside a local network, and thousands of homes can use the same one. Private addresses reach the internet through NAT on your router.
Public example: 8.8.8.8 (Google DNS).
Private example: 192.168.1.10 (a typical home device).

| Range                         | CIDR           | Addresses  |
| ----------------------------- | -------------- | ---------- |
| 10.0.0.0 – 10.255.255.255     | 10.0.0.0/8     | 16,777,216 |
| 172.16.0.0 – 172.31.255.255   | 172.16.0.0/12  | 1,048,576  |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | 65,536     |

Task3

/24 means the first 24 bits of the address identify the network and the last 8 bits identify hosts. In 192.168.1.0/24, the network is 192.168.1.x. The usable host counts are 254 for a /24, 65,534 for a /16 and 14 for a /28.

The formula
Total IPs = 2^(32 − prefix). Usable hosts = total − 2, because the first address is the network ID and the last is the broadcast address.

| CIDR | Subnet mask     | Total IPs | Usable hosts |
| ---- | --------------- | --------- | ------------ |
| /24  | 255.255.255.0   | 256       | 254          |
| /16  | 255.255.0.0     | 65,536    | 65,534       |
| /28  | 255.255.255.240 | 16        | 14           |

Task 4

A port is a 16-bit number (0–65535) that identifies a specific service or application on a device. The IP address gets traffic to the right machine, and the port gets it to the right program on that machine.
One computer usually runs many network services at once, such as a web server, SSH and a database. Ports let them all share one IP address without their traffic mixing. A connection is identified by IP address plus port, for example 192.168.68.53:443. Ports 0–1023 are the well-known ones for core services. Databases and apps mostly use registered ports (1024–49151).

| Port  | Service         | Notes                                                                                                  |
| ----- | --------------- | ------------------------------------------------------------------------------------------------------ |
| 22    | SSH             | Encrypted remote login, plus SFTP and SCP file transfer learn.larely                                   |
| 80    | HTTP            | Plain, unencrypted web traffic. Most sites only use it to redirect to HTTPS serverbrief                |
| 443   | HTTPS           | Encrypted web traffic. It uses TCP, and UDP for HTTP/3 serverbrief                                     |
| 53    | DNS             | Turns names into IP addresses. It uses UDP for normal queries and TCP for large responses learn.larely |
| 3306  | MySQL / MariaDB | Database server, TCP relic                                                                             |
| 6379  | Redis           | In-memory key-value store. It has no authentication by default, so don't expose it cysoro              |
| 27017 | MongoDB         | Document database, TCP. Don't expose it, and enable authentication cysoro                              |