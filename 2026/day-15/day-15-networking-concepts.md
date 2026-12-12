# Day 15 – Networking Concepts: DNS, IP, Subnets & Ports

## Objective

Understand the basic networking concepts used in DevOps, including DNS, IP addressing, CIDR, subnetting, and ports.

## Task 1: DNS – How Names Become IPs

### How DNS works

When we enter `google.com` in a browser:

1. The browser checks its DNS cache.
2. If the IP is not cached, a DNS resolver is queried.
3. The DNS resolver returns the corresponding IP address.
4. The browser connects to that IP address and sends an HTTP/HTTPS request.

### DNS Record Types

| Record | Description |
|---|---|
| A | Maps a domain name to an IPv4 address. |
| AAAA | Maps a domain name to an IPv6 address. |
| CNAME | Creates an alias pointing one domain name to another. |
| MX | Specifies the mail servers for a domain. |
| NS | Identifies the authoritative name servers for a domain. |

### Practical: DNS Lookup

Command:

```bash
dig google.com
```

**My observation:**

- A record / IPv4 address: DNS resolver returned six IPv4 addresses for Google
- TTL: 71 seconds in the first lookup
- Command output:

```text
; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 28039
;; flags: qr rd ra; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 65494
;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             71      IN      A       142.251.13.139
google.com.             71      IN      A       142.251.13.138
google.com.             71      IN      A       142.251.13.102
google.com.             71      IN      A       142.251.13.100
google.com.             71      IN      A       142.251.13.101
google.com.             71      IN      A       142.251.13.113

;; Query time: 2 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Sat Dec 12 13:10:59 UTC 2026
;; MSG SIZE  rcvd: 135
```

## Task 2: IP Addressing

### What is an IPv4 address?

An IPv4 address is a 32-bit address used to identify a network interface. It consists of four octets separated by dots.

Example: `192.168.1.10`

Each octet contains 8 bits and has a decimal value between 0 and 255.

### Public IP vs Private IP

| Type | Description | Example |
|---|---|---|
| Public IP | Routable on the public internet. | `8.8.8.8` |
| Private IP | Used within private networks. | `192.168.1.10` |

### Private IPv4 Address Ranges

| Private IP Range | CIDR |
|---|---|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` |

### Practical: Check IP Addresses

Command:

```bash
ip addr show
```

**My observation:**

- Private IPv4 address: 172.31.37.251
- Other IPv4 addresses:
  
| Interface | IPv4 Address | Purpose |
|---|---|---|
| `lo` | `127.0.0.1` | `Loopback` |
| `ens5` | `172.31.37.251` | `EC2 private IP` |
| `docker0` | `172.17.0.1` | `Docker bridge network` |

- Command output:

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
    link/ether 06:36:57:f4:74:95 brd ff:ff:ff:ff:ff:ff
    altname enp0s5
    altname enx063657f47495
    inet 172.31.37.251/20 metric 100 brd 172.31.47.255 scope global dynamic ens5
       valid_lft 2209sec preferred_lft 2209sec
    inet6 fe80::436:57ff:fef4:7495/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 4e:eb:43:08:78:f3 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
```

Note: `127.0.0.1` is the loopback address, not the private IP assigned to your network interface.

## Task 3: CIDR and Subnetting

### What is CIDR?

CIDR stands for Classless Inter-Domain Routing.

In `192.168.1.0/24`, `/24` means that 24 bits are reserved for the network portion and 8 bits remain for host addresses.

### CIDR Calculation

| CIDR | Subnet Mask | Total IPs | Usable Hosts |
|---|---|---:|---:|
| /24 | 255.255.255.0 | 256 | 254 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /28 | 255.255.255.240 | 16 | 14 |

### Why do we use subnetting?

Subnetting divides a large network into smaller networks. It helps organise devices, use IP addresses efficiently, manage network traffic, and improve network security by separating different environments.

*Note: Usable-host counts use the conventional IPv4 network and broadcast address calculation.*

## Task 4: Ports – The Doors to Services

### What is a port?

A port is a logical communication endpoint used by applications and services on a device.

An IP address identifies the network interface, while a port helps identify the service communicating through that address.

### Common Ports

| Port | Service | Purpose |
|---:|---|---|
| 22 | SSH | Secure remote server access |
| 80 | HTTP | Web traffic |
| 443 | HTTPS | Encrypted web traffic |
| 53 | DNS | Domain name resolution |
| 3306 | MySQL | Database connections |
| 6379 | Redis | In-memory data store |
| 27017 | MongoDB | Database connections |

### Practical: Check Listening Ports

Command:

```bash
sudo ss -tulpn
```

**My observation:**

| Port | Process / Service Found | Purpose |
|---|---|---|
| `22` | `TCP / sshd` | `SSH remote access` |
| `53` | `TCP/UDP / systemd-resolve` | `DNS resolution` |
| `68` | `UDP / systemd-network` | `DHCP client` |
| `80` | `TCP / nginx` | `HTTP web server` |
| `323` | `UDP / chronyd` | `Time synchronization` |
| `41723` | `TCP / containerd` | `Container runtime communication` |

Command output:

```text
Netid  State   Local Address:Port   Process
udp    UNCONN  127.0.0.1:323         chronyd
udp    UNCONN  127.0.0.54:53        systemd-resolve
udp    UNCONN  127.0.0.53:53        systemd-resolve
udp     UNCONN  172.31.37.251:68     systemd-network
udp    UNCONN  [::1]:323             chronyd
tcp    LISTEN  127.0.0.53:53        systemd-resolve
tcp    LISTEN  0.0.0.0:22           sshd
tcp    LISTEN  0.0.0.0:80           nginx
tcp    LISTEN  127.0.0.54:53        systemd-resolve
tcp    LISTEN  127.0.0.1:41723      containerd
tcp    LISTEN  [::]:22              sshd
tcp    LISTEN  [::]:80              nginx
```

## Task 5: Putting It Together

### Scenario 1: Accessing an application

Command:

```bash
curl http://myapp.com:8080
```

- DNS resolves `myapp.com` to an IP address.
- TCP establishes a connection to port `8080`.
- HTTP sends a request to the application and receives a response.

### Scenario 2: Application cannot reach a database

Database address: `10.0.1.50:3306`

Checks I would perform:

1. Verify the database IP and port.
2. Check routing and network connectivity.
3. Check Security Groups, network ACLs, and firewall rules.
4. Verify that the database service is running and listening on port `3306`.
5. Check database configuration and credentials.

Useful commands:

```bash
ping -c 4 10.0.1.50
nc -zv 10.0.1.50 3306
ip route
```

## What I Learned

1. DNS translates domain names into IP addresses so applications can locate servers.
2. IP addressing and CIDR help identify devices and divide networks into smaller subnets.
3. Ports allow multiple services to communicate through the same network interface.

## Conclusion

Today I learned how DNS, IP addressing, subnetting, and ports work together to enable communication between applications and servers.

These concepts are important for understanding connectivity issues and troubleshooting real-world DevOps environments.
