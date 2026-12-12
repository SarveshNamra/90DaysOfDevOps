# Day 14 – Networking Fundamentals & Hands-on Checks

## Objective

Understand networking fundamentals, compare OSI and TCP/IP models, and practice essential Linux networking commands using an AWS EC2 Ubuntu instance.

## 1. OSI vs TCP/IP Models

| OSI Layer | TCP/IP Layer | Responsibility |
|---|---|---|
| Application | Application | HTTP, HTTPS, DNS |
| Presentation | Application | Data formatting and encryption |
| Session | Application | Session management |
| Transport | Transport | TCP, UDP, ports |
| Network | Internet | IP addressing and routing |
| Data Link | Link | MAC addresses and Ethernet |
| Physical | Link | Physical transmission |

### Important Concepts

- IP operates at the Network/Internet layer.
- TCP and UDP operate at the Transport layer.
- HTTP and HTTPS operate at the Application layer.
- DNS resolves domain names into IP addresses.

### Real-world Example

`curl https://example.com`

This sends an HTTP request over a TCP connection, using IP for network communication. HTTPS also uses TLS encryption.

## 2. Hands-on Networking Commands

### A. Identity – Find Server IP

```bash
hostname
hostname -I
ip addr show
```

**Observation:** The EC2 instance has a working primary network interface with private IP 172.31.37.251

### B. Reachability – Ping

```bash
ping -c 4 google.com
```

**Observation:** All four ICMP packets were successfully transmitted and received. There was no packet loss, 
and the average response time was approximately 1.337 ms.

### C. Path – Traceroute

```bash
traceroute -m 12 -w 2 google.com
```

**Observation:** 
- Four hops were visible.

- ll displayed hops returned responses.

- No timeouts appeared.

- The destination was successfully reached.

### D. Ports – Listening Services

```bash
sudo ss -tulpn
```

**Observation:** Your EC2 instance has two particularly important listening services:

- SSH is listening on port 22.

- Nginx is listening on port 80.

### E. DNS – Name Resolution

```bash
dig google.com
dig +short google.com
nslookup google.com
```

**Observation:** 
- DNS resolution completed successfully.

- DNS response status was NOERROR.

- DNS query time was 2 ms.

- Multiple IPv4 and IPv6 addresses were returned.

### F. HTTP – Check Website Response

```bash
curl -I https://example.com
```

**Observation:** The server returned HTTP status code 200, indicating that the request was successful.

### G. Connections Snapshot

```bash
netstat -an | head
```

Count TCP states:

```bash
netstat -ant | awk '
/^tcp/ {
    if ($6 == "ESTABLISHED") established++
    if ($6 == "LISTEN") listening++
}
END {
    print "ESTABLISHED:", established+0
    print "LISTEN:", listening+0
}'
```

**Observation:** 
- Two established TCP connections were visible.

- Seven listening TCP sockets were counted.

- Your SSH connections were established successfully.

- One connection was in TIME_WAIT state.

## 3. Mini Task – Port Probe

Checked SSH listening status:

```bash
sudo ss -tulpn | grep ':22'
```

Tested local connectivity:

```bash
nc -zv localhost 22
```

**Result:** `Active: active (running)`

**Interpretation:** This confirms that the SSH service is running and accepting local TCP connections.

If the connection had failed, you could investigate:

- Whether the SSH service is running using systemctl status ssh.

- Whether port 22 is listening using ss -tulpn.

- Whether the EC2 Security Group allows inbound SSH traffic.

- Whether the instance firewall allows port 22.

## 4. Reflection

### 1. Which command gives you the fastest signal when something is broken?

`curl -I` quickly checks an HTTP endpoint, while `ping` helps check basic network reachability.

### 2. What layer would you inspect next?

- DNS failure: Application layer and DNS configuration, followed by IP connectivity.
- HTTP 500: Application layer, application logs, and backend dependencies.

### 3. Two follow-up checks during a real incident

- Check service status and logs using `systemctl` and `journalctl`.
- Check listening ports and connectivity using `ss`, `nc`, and `curl`.

## 5. What I Learned

1. The OSI and TCP/IP models help explain how data travels across networks.
2. Linux networking commands help troubleshoot IP connectivity, DNS, ports, and HTTP responses.
3. Checking service status, listening ports, and logs helps identify network-related application problems.

## Conclusion

Day 14 focused on networking fundamentals and practical troubleshooting.

Practiced identifying IP addresses, checking connectivity, tracing network paths, inspecting listening ports, resolving domain names, and testing HTTP services.

These networking fundamentals are important for troubleshooting Linux servers, cloud infrastructure, and deployed applications.
