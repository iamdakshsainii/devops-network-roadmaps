---
title: "Networking for SRE"
slug: "networking-sre"
tags: "TCP,DNS,TLS,GRPC,KUBE-PROXY,HTTP3"
description: "Diagnose TCP state issues, DNS failures, TLS errors, and load balancer behavior the way production SREs actually debug them."
primaryKeyword: "networking for site reliability engineering"
---

## Why Networking Breaks Services Nobody Touched

It is 3 AM at Swiggy. Order volume has not changed. No deployment happened in the last six hours. But checkout is failing for 8% of users, and the on-call engineer is staring at a service that "did not change."

Nothing about the application changed. The network underneath it did.

This is the pattern every SRE eventually learns the hard way: a surprising number of production incidents that look like application failures are actually caused by networking wearing an application costume. A connection pool quietly exhausts itself over four hours until port allocation fails. A DNS TTL that was fine at 100 requests per second causes cache stampedes at 10,000. A load balancer's least-connections algorithm sends traffic to a pod that is technically alive but backed up on a slow database query.

You already know what a subnet is and how `ping` works. This module assumes that. What it teaches is the layer above - the behavior of TCP, DNS, TLS, and load balancers specifically **under production load**, and the exact commands you run at 3 AM to find out which one is lying to you.

> 📌 **Remember:** In distributed systems, "it's probably the network" is usually correct. The skill is proving *which part* of the network, fast.

-

## Understanding the TCP State Machine Under Load

A TCP connection is not just "open" or "closed." It moves through a defined sequence of states, and production incidents live in the transitions between them. If you only know `ESTABLISHED` and `CLOSED`, you are blind to the two states that cause the most real outages: `TIME_WAIT` and `CLOSE_WAIT`.

### The full connection lifecycle

    CLIENT                              SERVER
    SYN_SENT     ----SYN--------->      LISTEN
                 <---SYN-ACK------      SYN_RECEIVED
    ESTABLISHED  ----ACK--------->      ESTABLISHED
                 <====data flows both ways====>

    -- closing (client-initiated) --
    FIN_WAIT_1   ----FIN--------->      CLOSE_WAIT
    FIN_WAIT_2   <---ACK----------
                 <---FIN----------      LAST_ACK
    TIME_WAIT    ----ACK--------->      CLOSED
    (60s wait)
    CLOSED

The handshake to open a connection is three steps (SYN, SYN-ACK, ACK). Closing takes four, because each side must independently confirm it has finished sending. That asymmetry is where the two dangerous states come from.

### TIME_WAIT - normal, but dangerous at volume

`TIME_WAIT` appears on whichever side sent the first `FIN` - the active closer. The kernel holds the connection's port for roughly 2 x MSL (Maximum Segment Lifetime, about 60 seconds on Linux) so that any stray, delayed packet from the old connection cannot be misread as part of a *new* connection reusing the same port. <cite index="5-1">It is not inefficiency - it is TCP's final act of reliability.</cite>

The problem is not that `TIME_WAIT` exists. The problem is what happens when your service opens thousands of short-lived outbound connections per second - for example, a service that opens a fresh HTTP connection per request instead of reusing a connection pool.

```bash
## Count connections currently in TIME_WAIT
ss -Htn state time-wait | wc -l

## Watch it climb - if it keeps growing, you have a leak pattern, not just volume
watch -n 5 "ss -Htn state time-wait | wc -l"
```

> **Note:** Each local `(source IP, source port)` pair used for an outbound connection cannot be reused until its `TIME_WAIT` timer expires. With only ~28,000 usable ephemeral ports by default, a service opening 500 short connections/sec to the same downstream host can exhaust its entire port range in under a minute - new outbound connections then fail with `EADDRNOTAVAIL`, even though the destination is perfectly healthy.

```bash
## Check your ephemeral port range
sysctl net.ipv4.ip_local_port_range
## Example output: 32768  60999   -> about 28,000 ports available

## Safe production mitigation: widen the port range
sudo sysctl -w net.ipv4.ip_local_port_range="10000 65000"

## tcp_tw_reuse allows reusing a TIME_WAIT socket for a NEW outbound connection
## when it is safe to do so (timestamps enabled). This is the standard fix -
## NOT tcp_tw_recycle, which is removed in modern kernels and was unsafe behind NAT.
sudo sysctl -w net.ipv4.tcp_tw_reuse=1
```

> 🔴 **Common Mistake:** Reaching for `tcp_tw_recycle` because an old blog post recommends it. That flag was removed from the Linux kernel because it silently broke connections from clients behind NAT (multiple users sharing one public IP get randomly rejected). Use `tcp_tw_reuse` and, more importantly, fix the real problem - use connection pooling so you are not opening thousands of short connections in the first place.

> 📌 **Remember:** Kernel tuning is a mitigation, not the fix. `tcp_tw_reuse` and a wider port range buy you headroom, but they do not stop a service from opening one connection per request. The actual fix - the one that removes the problem instead of tolerating it - is connection pooling at the application layer. If your only takeaway from this section is "enable tcp_tw_reuse," you have learned the wrong lesson.

### CLOSE_WAIT - never normal at scale

`CLOSE_WAIT` is the mirror image. It appears on whichever side *received* the `FIN` first - meaning the remote end has already hung up, the kernel has acknowledged it, and now it is waiting for **your application code** to call `close()` on the socket.

<cite index="7-1">CLOSE_WAIT means the remote side has closed the connection, but the local application has not yet called close() on the socket - this is almost always an application bug, the code is holding onto connections it should have released.</cite> <cite index="8-1">Persistent CLOSE_WAIT almost always indicates an application bug where code is not closing connections after the remote end has finished.</cite>

    NORMAL (transient):                STUCK (leak):
    Remote sends FIN                   Remote sends FIN
      -> local ACKs -> CLOSE_WAIT        -> local ACKs -> CLOSE_WAIT
      -> app calls close()               -> app never calls close()
      -> LAST_ACK -> CLOSED              -> stays CLOSE_WAIT forever
      (milliseconds)                     (grows without bound)

```bash
## Count CLOSE_WAIT connections
ss -Htn state close-wait | wc -l

## Find which PROCESS is holding them open
ss -tnp state close-wait

## Extract the PID and inspect its open file descriptors
ss -tnp state close-wait | grep -oP 'pid=\K\d+'
ls -la /proc/<pid>/fd | grep socket
```

> 🔴 **Common Mistake:** Confusing `TIME_WAIT` and `CLOSE_WAIT` because both have "WAIT" in the name. <cite index="10-1">TIME_WAIT exists on the side that actively closes by sending FIN first, while CLOSE_WAIT exists on the side that receives the FIN from the remote end</cite> - they represent opposite roles and opposite fixes. A high `TIME_WAIT` count is a *volume* problem you tune around. A growing `CLOSE_WAIT` count is a *bug* you patch: use context managers or `try/finally` blocks so `close()` always runs, even on exceptions.

### Quick reference - reading `ss -tan` output

| Symptom | Meaning | Where to look |
|:---|:---|:---|
| High and stable `TIME_WAIT` | Normal churn from many short connections | Connection pooling config |
| `TIME_WAIT` climbing with `EADDRNOTAVAIL` errors | Ephemeral port exhaustion | `tcp_tw_reuse`, port range, pooling |
| `CLOSE_WAIT` growing over hours | Application not calling `close()` | App code - exception handling around sockets |
| `SYN_RECV` spiking | Handshake flood or backlog overflow | `net.core.somaxconn`, possible SYN flood |
| `ESTABLISHED` count flat but errors rising | Connections open but app-level failure | Check app logs, not TCP layer |

-

## TCP Tuning - Backlog, Buffers, and Keepalive

`TIME_WAIT` and `CLOSE_WAIT` are what you see after a connection has been through its lifecycle. This section is about the moment a connection is *born* - the handshake queues that decide whether a new connection gets accepted at all, and the settings that decide how efficiently data moves once it is open.

### Two queues, not one

Every listening socket actually has two separate queues, and confusing them wastes debugging time.

    Client SYN arrives
              |
              v
    +-------------------+     size limited by:
    |   SYN queue        |     min(somaxconn-derived limit, tcp_max_syn_backlog)
    |  (half-open conns, |
    |   waiting for ACK) |
    +-------------------+
              |  final ACK received
              v
    +-------------------+     size limited by:
    |  Accept queue      |     min(listen() backlog argument, net.core.somaxconn)
    | (fully established,|
    |  waiting for the   |
    |  app to accept())  |
    +-------------------+
              |  app calls accept()
              v
         Handed to application

<cite index="35-1">The SYN queue holds connections where a SYN has been received and a SYN-ACK sent, but no ACK has come back yet - these are lightweight "request sockets," not full connections. The accept queue holds fully established connections waiting for the application to call accept()</cite>, and <cite index="39-1">when either queue fills up, incoming SYNs are silently dropped, causing connection timeouts from the client's perspective</cite> - not a clean rejection, a hang.

### Why this matters at 3 AM

A client-side symptom of a full accept queue looks identical to "the server is slow" - the client just times out waiting for a response that never comes, because the kernel never even handed the connection to the application. This is a classic case of blaming application code for what is actually a kernel queue limit.

```bash
## Check current queue depth vs. capacity for every listening socket
ss -tlnp
## Recv-Q = current accept queue size (connections waiting for accept())
## Send-Q = the configured backlog limit for that socket
## Recv-Q approaching Send-Q means the application is not accepting fast enough

## Confirm whether SYNs or established connections are actually being dropped
netstat -s | grep -i "listen\|overflowed"
## "SYNs to LISTEN sockets dropped"  -> SYN queue overflow
## "times the listen queue of a socket overflowed" -> accept queue overflow
```

<cite index="39-1">The SYN queue defaults to 128-1024 depending on the system, while the accept queue defaults to the smaller of the application's listen backlog and net.core.somaxconn.</cite> <cite index="36-1">The somaxconn default (128 on older kernels, 4096 on Linux 5.4+) is often too low for production servers under heavy load.</cite>

```bash
## Raise both queue limits - the application's listen() backlog argument
## must also be raised, or it becomes the new bottleneck regardless of this setting
sudo sysctl -w net.core.somaxconn=65535
sudo sysctl -w net.ipv4.tcp_max_syn_backlog=65535
```

> 🔴 **Common Mistake:** Raising `net.core.somaxconn` and assuming the problem is solved. If the application's own `listen(fd, backlog)` call still passes a low number (many frameworks default to 128), the kernel still uses `min(backlog, somaxconn)` - the kernel setting did nothing because the application-level value is the smaller of the two. Check both.

### Socket buffers and keepalive

```bash
## Socket buffer sizes control how much data can be in flight before the
## sender blocks waiting for the receiver to catch up - undersized buffers
## throttle throughput on high-latency links even when bandwidth is available
sysctl net.core.rmem_max net.core.wmem_max
sysctl net.ipv4.tcp_rmem net.ipv4.tcp_wmem

## TCP keepalive detects a dead peer when no FIN/RST ever arrives - for
## example, the remote host lost power or a middlebox silently dropped state
sysctl net.ipv4.tcp_keepalive_time     ## seconds of idle before probing starts (default 7200 - often too long for production)
sysctl net.ipv4.tcp_keepalive_intvl    ## seconds between probes
sysctl net.ipv4.tcp_keepalive_probes   ## probes sent before declaring the connection dead
```

> **Note:** The default `tcp_keepalive_time` of 7200 seconds (2 hours) means a genuinely dead connection can sit in `ESTABLISHED` state, silently consuming a slot, for two hours before the kernel notices. For a service holding long-lived connections (database pools, gRPC streams), lowering this to something like 60-300 seconds means dead peers get cleaned up in minutes instead of hours - directly preventing the kind of silent connection accumulation that eventually starves a pool.

### Quick reference - TCP tuning parameters

| Parameter | Controls | Production default worth considering |
|:---|:---|:---|
| `net.core.somaxconn` | Max accept queue size | 65535 (must match app's `listen()` backlog) |
| `net.ipv4.tcp_max_syn_backlog` | Max SYN (half-open) queue size | 65535 under heavy inbound load |
| `net.ipv4.tcp_keepalive_time` | Idle time before keepalive probes start | 60-300s for long-lived connection services |
| `net.core.rmem_max` / `wmem_max` | Max socket buffer size | Raise for high-bandwidth, high-latency links |
| `net.ipv4.tcp_tw_reuse` | Allow reusing TIME_WAIT sockets for new outbound connections | 1, alongside connection pooling |

-

## Debugging DNS the Way Production Actually Fails

DNS rarely fails as "it does not work." It fails as "it works for some users, some of the time, and only during traffic spikes." That intermittency is what makes DNS incidents expensive - by the time someone notices, the cache that would explain it has already expired.

### The resolution path, and where it silently breaks

    App calls resolve("payments-db.internal")
              |
              v
    Local resolver cache (nscd / systemd-resolved) --- expired? continue
              |
              v
    /etc/resolv.conf -> configured nameserver (e.g. CoreDNS in-cluster)
              |
              v
    Nameserver cache --- MISS -> recursive query outward
              |
              v
    Authoritative answer returned, cached per its TTL
              |
              v
    Answer returned to app

Every hop above has its own cache, its own TTL, and its own failure mode. When someone says "DNS is being weird," your first job is to figure out *which hop*.

### TTL and the cache stampede

A short TTL (say, 30 seconds) is common for services that need fast failover - if an IP changes, clients should notice quickly. But a short TTL on a **high-traffic** name means that name gets re-resolved constantly. If the authoritative server or resolver has a brief hiccup at the exact moment thousands of clients try to refresh simultaneously, you get a **cache stampede**: a wave of clients with expired entries hitting the resolver at once, all timing out together, producing a burst of failures that looks exactly like an application outage.

```bash
## Check the TTL currently being served for a name
dig +noall +answer payments-db.internal
## payments-db.internal.  30  IN  A  10.0.2.14
##                        ^-- TTL in seconds

## Query a specific resolver directly, bypassing local cache -
## use this to tell "my cache is stale" apart from "the real answer changed"
dig @10.0.0.10 payments-db.internal

## Negative caching - NXDOMAIN gets cached too, per the SOA record's minimum TTL
## This is why a typo'd hostname can "stay broken" for minutes after you fix DNS
dig +noall +authority nonexistent.internal
```

> 💡 **Tip:** Before any planned IP change - a database failover, a load balancer swap - lower the TTL on that record hours ahead of time. A TTL of 300 (5 minutes) that has been live for 24+ hours means the cutover propagates in minutes. A TTL you drop 5 minutes before the change does nothing, because clients are still holding the old, longer-TTL answer in cache.

### DNS inside Kubernetes - CoreDNS specifics

Kubernetes runs its own DNS layer (CoreDNS) for service discovery, and it has failure modes the wider internet does not.

```bash
## Confirm DNS resolution from INSIDE a pod - the most common first step
kubectl exec -it my-pod -- nslookup payments-service.default.svc.cluster.local

## Check CoreDNS itself is healthy
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=100

## A very common silent failure: CoreDNS CPU throttled under load,
## causing slow (not failed) lookups that look like app latency
kubectl top pods -n kube-system -l k8s-app=kube-dns
```

> 🔴 **Common Mistake:** Chasing application-level timeout tuning when the real problem is CoreDNS being CPU-throttled during a traffic spike. A DNS lookup that takes 4 seconds instead of 4 milliseconds looks exactly like a slow database from the application's point of view - always rule out DNS latency before assuming the downstream service is slow.

-

## TLS Handshake Failures and Certificate Diagnosis

HTTPS failing is one of the most common "everything is on fire" pages, and one of the fastest to diagnose once you know which step of the handshake broke.

### What actually happens during a TLS handshake

    CLIENT                                    SERVER
    ClientHello (supported ciphers, SNI) --->
                                          <--- ServerHello (chosen cipher)
                                          <--- Certificate (chain + public key)
                                          <--- ServerHelloDone
    [verify certificate chain locally]
    [verify hostname matches cert / SNI]
    ClientKeyExchange -------------------->
    [both sides derive shared session key]
    Finished (encrypted) ----------------->
                                          <--- Finished (encrypted)
    == encrypted application data flows ==

Every TLS error you will ever see maps to one specific step above failing. Learning to read the error message tells you exactly where to look.

### Diagnosing from the outside

```bash
## Full handshake dump - shows the certificate chain, protocol version, cipher
openssl s_client -connect api.payments.internal:443 -showcerts

## The single most important production check: certificate expiry
echo | openssl s_client -connect api.payments.internal:443 2>/dev/null \
  | openssl x509 -noout -dates
## notAfter=Nov 12 23:59:59 2026 GMT
## An expired cert does not degrade gracefully - every client refuses the
## connection outright, so this looks like a total outage, not a warning
```

> ⚠️ **Security:** Certificate expiry is one of the few outages you can predict weeks in advance and still miss. Alert on certificates expiring within 30 days, not the day they actually expire - renewal, testing, and rollout all take time you will not have during an active incident.

### Reading the actual error against the handshake step

| Error message | Handshake step that failed | What to check |
|:---|:---|:---|
| `certificate has expired` | Client verifying certificate | Renew and redeploy the cert |
| `unable to get local issuer certificate` | Client verifying the chain | Missing intermediate certificate on server |
| `certificate name mismatch` / SNI error | Hostname verification | Cert does not cover the SNI hostname requested |
| `connection reset during handshake` | ServerHello / ClientKeyExchange | Load balancer terminating TLS incorrectly, or cipher mismatch |
| `handshake timeout` | ClientHello never answered | Firewall or security group blocking port 443, not a TLS problem at all |

> 🔴 **Common Mistake:** Treating every HTTPS failure as a "TLS problem" and reaching for `openssl s_client` first. A handshake timeout with no response at all is almost always a network path problem (security group, network policy) - TLS never even started. Confirm you can reach the port first with a plain TCP check before debugging certificates.

-

## HTTP/1.1, HTTP/2, and HTTP/3 - What Changed and What It Broke

Every generation of HTTP solved the previous generation's biggest bottleneck, and every fix moved the bottleneck somewhere new rather than eliminating it. Knowing which generation your traffic uses changes how you interpret a "slow request" report.

### HTTP/1.1 - one request, one turn, per connection

<cite index="28-1">HTTP/1.1 had head-of-line blocking because it needs to send its responses in full and cannot multiplex them</cite> over a single connection. <cite index="30-1">In HTTP/1.1, browsers opened up to six connections per domain, but within each connection, requests queued serially - request #2 could not start until request #1 completed, even if #2's resource was ready first.</cite> Keep-alive reduced handshake overhead by reusing one connection for multiple sequential requests, but sequential is the key word - it did not fix the queuing.

    HTTP/1.1 on ONE connection:
    Request A ----[waiting]----> Response A
                                  Request B ----[waiting]----> Response B
    (B cannot even start until A fully finishes)

### HTTP/2 - multiplexing fixes the application layer, not the transport layer

<cite index="27-1">HTTP/2 introduced streams - multiple logical channels that allow concurrent requests and responses over a single TCP connection</cite>, which removed the application-layer queuing HTTP/1.1 suffered from. But <cite index="30-1">HTTP/2 introduced a deeper problem at the transport layer: TCP guarantees in-order delivery of bytes, so when one packet drops on a connection carrying 100 multiplexed streams, TCP's receive buffer holds the later packets and refuses to deliver them to the application until the lost packet is retransmitted - stalling all 100 streams even though 99 of them have no dependency on the lost packet.</cite>

    HTTP/2 - multiplexed over ONE TCP connection:
    Stream 1, Stream 2, Stream 3 all interleaved on the wire
              |
              v
    [ packet loss on ANY stream ]
              |
              v
    TCP holds EVERYTHING until retransmit completes
    (all streams stall, even the ones with no lost data)

> 🔴 **Common Mistake:** Assuming HTTP/2 is always faster than HTTP/1.1 because "multiplexing." <cite index="28-1">On slower networks with higher packet loss, HTTP/1.1 running six separate connections can outperform HTTP/2 running on one connection</cite>, precisely because a single lost packet on the one HTTP/2 connection stalls every request sharing it - a client on a lossy mobile network is a real scenario where this shows up as unexplained latency spikes.

### HTTP/3 - moving multiplexing into the transport itself

<cite index="25-1">HTTP/3 abandons TCP entirely and adopts QUIC, built on UDP, where each QUIC stream handles packet loss independently - an image request's packet loss does not affect an unrelated JS file's loading.</cite> QUIC implements the concept of independent streams natively at the transport layer, so a lost packet on one stream no longer blocks unrelated streams sharing the same connection.

    HTTP/3 over QUIC (UDP):
    Stream 1 [packet lost, retransmitting]  -- stalls only Stream 1
    Stream 2 [flowing normally]              -- unaffected
    Stream 3 [flowing normally]              -- unaffected

> **Note:** QUIC's head-of-line blocking fix only helps when multiple streams are actually active at the same moment. A single active stream with packet loss stalls exactly like TCP would, because there is nothing else to make progress on while it waits.

### Why this matters for diagnosis

```bash
## Confirm which protocol version a connection actually negotiated -
## this changes what "one slow request is blocking others" even means
curl -v --http2 https://api.payments.internal/health 2>&1 | grep -i "http/"
curl -v --http3 https://api.payments.internal/health 2>&1 | grep -i "http/"
```

| Protocol | Multiplexing location | HOL blocking source | Debugging implication |
|:---|:---|:---|:---|
| HTTP/1.1 | None (sequential, or 6 parallel connections) | Application layer, per connection | A slow request blocks only its own connection's queue |
| HTTP/2 | Application layer (streams), one TCP connection | Transport layer (TCP in-order delivery) | One dropped packet can stall every request on that connection |
| HTTP/3 | Native, over QUIC (UDP) | Eliminated per-stream, except when only one stream is active | Packet loss on one request no longer stalls unrelated requests |

> 💡 **Tip:** If you see "one endpoint is slow and everything behind it on the same connection gets slow too" on HTTP/2 traffic, suspect transport-layer packet loss (check with `tcpdump` for retransmissions) before suspecting the endpoint itself. This exact symptom does not happen the same way on HTTP/3.

-

## Where the Packet Actually Goes Inside Kubernetes

Everything covered so far applies to a single host talking to another single host. Inside a Kubernetes cluster, every one of those "single hosts" is actually a chain of virtual interfaces, NAT rules, and kernel bookkeeping - and most "pod cannot reach service" incidents are a packet stopping at one specific link in that chain.

### The full path from pod to pod, via a Service

    Pod A (10.244.1.8)
          |  veth pair
          v
    Node A network namespace
          |  CNI bridge / routing
          v
    kube-proxy rules (iptables / IPVS / nftables)
          |  ClusterIP 10.96.45.200 rewritten to a real Pod IP
          v
    conntrack table records this connection's mapping
          |  routed across the node network
          v
    Node B network namespace
          |  veth pair
          v
    Pod B (10.244.2.14)

<cite index="47-1">A Service IP is not real - no network card owns it, nothing is listening on it. kube-proxy is what turns that virtual IP into an actual pod IP</cite>, and it does this by writing kernel-level rules that rewrite the destination address before the packet is routed.

### What kube-proxy actually writes into the kernel

<cite index="43-1">All three kube-proxy modes - iptables, IPVS, and nftables - do the same job: turning Kubernetes Services into kernel rules. The packet path through the kernel is completely different between them.</cite> <cite index="42-1">With iptables mode, every Service creates roughly 8 iptables rules per endpoint - at 2,000 Services averaging 3 endpoints each, that is approximately 48,000 rules, evaluated linearly for every new connection.</cite> This is why large clusters move toward IPVS or eBPF-based proxying, where lookups are hash-table based instead of a linear rule scan.

<cite index="46-1">Once a packet is matched in conntrack, it does not need to go through kube-proxy's iptables or IPVS rules again to work out what to do with it</cite> - conntrack is the reason the *first* packet of a connection is more expensive to route than every packet after it.

### Debugging the packet path directly

```bash
## Step 1 - confirm the Service has healthy endpoints at all.
## An empty or all-not-ready endpoint list means kube-proxy has nothing to route to,
## regardless of how correct the iptables/IPVS rules look.
kubectl get endpoints payments-service
kubectl get endpointslice -l kubernetes.io/service-name=payments-service

## Step 2 - confirm kube-proxy itself is healthy and has synced recently
kubectl logs -n kube-system -l k8s-app=kube-proxy --tail=50 | grep -i error

## Step 3 - inspect the actual NAT rule for a specific Service (iptables mode)
sudo iptables -t nat -L KUBE-SERVICES -n | grep 10.96.45.200

## Step 3 (alternative) - same check for IPVS mode
sudo ipvsadm -L -n | grep 10.96.45.200
## A missing service here with correct Endpoints means kube-proxy has not synced

## Step 4 - watch conntrack for the connection's tracked state
sudo conntrack -L | grep 10.96.45.200

## Step 5 - if the rules look correct but traffic still fails, watch the wire directly
sudo tcpdump -i any -nn host 10.96.45.200
## Confirms whether the packet arrives at the node at all before blaming the app
```

> 🔴 **Common Mistake:** Restarting pods as the first response to "Pod A cannot reach Service B." <cite index="42-1">Kubernetes networking is Linux networking orchestrated at scale - every packet traverses real kernel subsystems (network namespaces, veth pairs, bridges, iptables or eBPF, and routing tables), and the packet itself will tell you exactly where it stopped</cite> if you trace it with `ip route get`, `conntrack -L`, and `tcpdump` instead of guessing. Restarting pods fixes nothing if the problem is a stale iptables rule or a conntrack entry pointing at a pod IP that no longer exists.

### Quick reference - Kubernetes networking symptoms

| Symptom | Likely layer | First command |
|:---|:---|:---|
| Service has no working backends | Endpoints / EndpointSlice not populated | `kubectl get endpoints <svc>` |
| Service IP unreachable, Endpoints look correct | kube-proxy rules not synced | `kubectl logs -n kube-system -l k8s-app=kube-proxy` |
| Traffic reaches the node but not the pod | veth pair / CNI misconfiguration | `tcpdump -i any host <pod-ip>` |
| Traffic works then suddenly breaks after pod restart | Stale conntrack entry pointing at the old pod IP | `conntrack -L \| grep <old-pod-ip>` |
| Large cluster, new connections slow to establish | iptables linear rule scan at high Service count | Consider IPVS or eBPF-based proxying |

-

## Why Standard Health Probes Fail on gRPC Services

Kubernetes ships with three built-in probe types - HTTP, TCP, and exec - and every one of them is the wrong tool for checking whether a gRPC service is actually healthy, which is why so many gRPC deployments flap in and out of rotation for no visible reason.

### The mismatch, precisely

<cite index="15-1">An httpGet probe cannot be natively used with gRPC - you would need to refactor your app to serve both gRPC and HTTP/1.1 on different ports. A tcpSocket probe is not meaningful either, since opening a socket to a gRPC server cannot read the response body.</cite> A TCP probe only proves the port accepts connections - it says nothing about whether the service behind it can actually serve a request. A gRPC server can accept TCP connections while its database pool is completely exhausted, and a TCP probe will report it healthy the entire time.

    TCP probe view:              Reality:
    [socket: OPEN]  <- "healthy"   [gRPC server: accepting connections]
                                    [DB connection pool: 0 available]
                                    [every actual RPC: failing]

### The correct fix - the gRPC Health Checking Protocol

<cite index="14-1">Kubernetes exec probes expect a binary that exits 0 on success and non-zero on failure. HTTP and TCP probes are built into Kubernetes, but gRPC has no equivalent - the health state is encoded in the response body of a gRPC RPC, not in a TCP connection or HTTP status code.</cite> gRPC solves this with a standardized `Health` service that any gRPC server can implement - your service exposes a `Check()` RPC that Kubernetes can call and get back an actual `SERVING` / `NOT_SERVING` status, not just "the port is open."

<cite index="15-1">This approach requires you to find the gRPC health module in your language, ship the grpc_health_probe binary in your container, and configure Kubernetes to invoke it as an exec probe.</cite>

```yaml
readinessProbe:
  grpc:
    port: 50051          ## Kubernetes 1.24+ speaks the protocol natively -
                          ## no sidecar binary required on modern clusters
  initialDelaySeconds: 5
  periodSeconds: 10
```

> **Note:** On older clusters without native gRPC probe support, the pattern is an `exec` probe running `grpc_health_probe` inside the same pod, which dials `localhost` and calls the standard `Check()` RPC. The exit code (0 or non-zero) is what Kubernetes actually reads - the tool exists purely to translate a gRPC response into the exit-code language Kubernetes understands.

```bash
## Manually verify a gRPC service's health status, same check Kubernetes runs
grpc_health_probe -addr=localhost:50051

## Check what Kubernetes itself observed
kubectl describe pod grpc-service-xyz | grep -A 10 "Readiness:"
kubectl get events --field-selector reason=Unhealthy -w
```

> 🔴 **Common Mistake:** Implementing a health check that only verifies "the process is running" instead of checking real dependencies (database, cache, downstream services). A probe that always returns `SERVING` regardless of actual state is worse than no probe at all - Kubernetes will confidently route traffic to a pod that cannot do its job.

-

## Load Balancer Algorithms and Their Failure Modes

Every load balancing algorithm makes a trade-off, and every trade-off has a scenario where it actively makes things worse instead of better. Picking the wrong one for your traffic pattern is a common, quiet cause of uneven latency.

### Round robin - simple, and blind to load

Sends request 1 to pod A, request 2 to pod B, request 3 to pod C, then back to A - regardless of how busy each pod currently is.

    Request 1 -> Pod A (idle)
    Request 2 -> Pod B (already processing a slow 10s query)
    Request 3 -> Pod C (idle)
    Request 4 -> Pod A (idle)
    Request 5 -> Pod B (STILL processing that slow query - now queued behind it)

**Failure mode:** if requests have wildly different costs (one triggers a heavy report generation, another is a cache hit), round robin keeps sending new work to a pod that is already backed up, simply because "it's its turn."

### Least connections - better under uneven load, blind to slow requests

Sends each new request to whichever pod currently has the fewest open connections. This fixes the round-robin problem above in most cases - a busy pod naturally gets skipped.

**Failure mode:** "fewest connections" is not the same as "least busy." A pod with 2 open connections that are each stuck in a 30-second database query looks *less* loaded than a pod with 50 connections serving fast 5ms cache reads. Least-connections can actively route more traffic toward the pod that is struggling.

### Consistent hashing - stable routing, uneven distribution risk

Routes based on a hash of some request property (often client IP or a session key), so the same client consistently reaches the same backend - essential for anything needing session affinity or effective per-pod caching.

**Failure mode:** if the hash key distribution is not actually uniform (a small number of very active customer IDs, for example), a small number of backends absorb a disproportionate share of traffic - the "hot key" problem. Adding more pods does not fix this because the same hot keys keep landing on the same subset of backends.

### Quick reference - choosing and diagnosing

| Algorithm | Best for | Watch for |
|:---|:---|:---|
| Round robin | Uniform, cheap, stateless requests | Uneven request cost causing queuing |
| Least connections | Mixed request durations | Long-held connections masquerading as "light load" |
| Consistent hashing | Session affinity, per-pod caching | Hot keys overloading a subset of backends |

> 💡 **Tip:** When one pod consistently shows higher latency than its siblings under identical code and identical resource limits, check the load balancer's algorithm and its per-pod connection distribution before suspecting the pod itself. `kubectl top pod` showing similar CPU across pods with very different p99 latency is a strong signal the *distribution* of work is uneven, not the pods.

-

## Diagnostic Toolkit - ss, tcpdump, curl, dig

These four tools cover the overwhelming majority of production network diagnosis. Each answers a different layer of the same question: where, specifically, did this request stop working.

### ss - the modern replacement for netstat

```bash
## Every connection, grouped by state, with counts - your first command every time
ss -Htn state all | awk '{print $1}' | sort | uniq -c | sort -rn

## Confirm a service is actually listening where you expect
ss -tulpn | grep :5432

## All established connections to a specific downstream host
ss -tn dst 10.0.2.14
```

### tcpdump - capturing what actually crossed the wire

```bash
## Capture traffic to/from a specific host and port, write to a file for later analysis
sudo tcpdump -i eth0 host 10.0.2.14 and port 443 -w capture.pcap

## Capture just the TLS handshake packets (first few packets of the exchange)
sudo tcpdump -i eth0 port 443 -c 20 -X

## Watch for TCP retransmissions live - a strong signal of packet loss upstream
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0' -n
```

> **Note:** A `retransmission` in a packet capture means the sender sent a segment, got no ACK within the expected window, and sent it again. Occasional retransmissions are normal on any real network. A high, sustained retransmission rate to one specific destination points at a lossy network path to that destination specifically - not your application.

### curl - the fastest way to test a request end to end

```bash
## Verbose mode shows DNS resolution, TCP connect, TLS handshake, and headers -
## in order, so you see exactly which stage is slow or failing
curl -v https://api.payments.internal/health

## Break down timing per phase - the single best command for "is it slow or is it broken"
curl -w "@curl-format.txt" -o /dev/null -s https://api.payments.internal/health
```

```text
     dns_resolution:  %{time_namelookup}s
        tcp_connect:  %{time_connect}s
     tls_handshake:  %{time_appconnect}s
      time_to_first_byte:  %{time_starttransfer}s
              total:  %{time_total}s
```

> 💡 **Tip:** Save the block above as `curl-format.txt`. When someone reports "the API is slow," this single command tells you in seconds whether the delay is DNS, the network path, the TLS handshake, or the application itself - instead of guessing.

### dig - DNS-specific investigation

```bash
## Fast answer only, no extra noise - good for scripting and quick checks
dig +short payments-db.internal

## Trace the full resolution path from root servers down - use when a name
## resolves correctly from one location but not another
dig +trace payments-db.internal
```

-

## Hands-On Lab

Work through these in order. Each step produces evidence you would actually pull during a real incident.

1. **Reproduce TIME_WAIT growth under load.** On a test host, write a small script that opens 200 short-lived HTTP connections per second to a local test server (no connection reuse). While it runs, watch `ss -Htn state time-wait | wc -l` climb. Note the ephemeral port range with `sysctl net.ipv4.ip_local_port_range` and calculate roughly how long until exhaustion at your observed rate.

2. **Trigger and diagnose a CLOSE_WAIT leak.** Write a minimal TCP client that connects, has the server close the connection first, but deliberately skips calling `close()` on the client socket. Confirm with `ss -tnp state close-wait` that the connection is stuck, then find the offending PID and its open file descriptors under `/proc/<pid>/fd`.

3. **Capture a TLS handshake with tcpdump.** Run `sudo tcpdump -i lo port 443 -w handshake.pcap` against a local HTTPS test server, then open the capture and identify the `ClientHello`, `ServerHello`, and `Certificate` packets. Cross-check the certificate details against `openssl s_client -connect localhost:443 -showcerts`.

4. **Trace a DNS failure path.** Point `/etc/resolv.conf` temporarily at an unreachable resolver IP, then run `dig payments-db.internal` and observe the timeout behavior. Restore the correct resolver and confirm resolution succeeds again. Note how long the failure took to surface - this is what a real DNS outage looks like from the client side.

5. **Find a connection pool exhaustion with ss.** Configure a small app with a deliberately tiny outbound connection pool (for example, 2 connections) against a downstream service, then send concurrent requests exceeding that limit. Use `ss -tn dst <downstream-ip>` to observe connections queuing or failing, and correlate with application-level timeout errors.

6. **Overflow a SYN backlog on purpose.** Set `net.core.somaxconn` and a matching `listen()` backlog to a deliberately tiny value (for example, 4) on a test server, then fire far more concurrent connection attempts at it than that limit. Confirm the drops with `netstat -s | grep -i "listen\|overflowed"`, then raise both values and re-run the test to confirm the overflow disappears.

7. **Compare HTTP/1.1 and HTTP/2 under simulated packet loss.** Using a tool like `tc` (traffic control) to inject artificial packet loss on a test interface, request several resources over HTTP/1.1 (multiple connections) and HTTP/2 (one connection) from the same lossy path. Observe which protocol degrades more visibly, and explain why using the transport-layer head-of-line blocking concept from this module.

8. **Trace a Kubernetes Service packet path end to end.** Deploy a small two-pod Service in a test namespace, then trace a request from a client pod through to a backend pod using `kubectl get endpoints`, the appropriate `iptables -t nat -L` or `ipvsadm -L -n` inspection for your cluster's kube-proxy mode, `conntrack -L`, and `tcpdump` on the receiving node. Delete and recreate one backend pod, then confirm whether an in-flight connection to the old pod IP fails and why.

-

## Quick Reference

| Symptom | Likely cause | First command to run |
|:---|:---|:---|
| Outbound requests fail with `EADDRNOTAVAIL` | Ephemeral port exhaustion from TIME_WAIT | `ss -Htn state time-wait \| wc -l` |
| File descriptors slowly climbing over hours | CLOSE_WAIT leak - app not closing sockets | `ss -tnp state close-wait` |
| Intermittent failures that spike with traffic | DNS cache stampede on a short TTL | `dig +noall +answer <name>` |
| HTTPS fails for all clients at once | Expired certificate | `openssl s_client ... \| openssl x509 -noout -dates` |
| gRPC pod stays "Ready" but every RPC fails | TCP/HTTP probe cannot see gRPC health state | `grpc_health_probe -addr=...` |
| One pod consistently slower than siblings under equal load | Load balancer algorithm mismatch with request cost | Check LB algorithm + per-pod connection count |
| "Slow API" reports with no clear cause | Any of the above - need to isolate the stage | `curl -w "@curl-format.txt"` |
| Clients time out connecting, server shows no errors | SYN or accept queue overflow, not app slowness | `ss -tlnp`, `netstat -s \| grep overflow` |
| HTTP/2 traffic on a lossy network is slower than expected | Transport-layer head-of-line blocking (TCP under HTTP/2) | `tcpdump` for retransmissions on the connection |
| Pod cannot reach a Service, Endpoints look correct | kube-proxy rules not synced, or stale conntrack entry | `kubectl logs -n kube-system -l k8s-app=kube-proxy`, `conntrack -L` |

## Common Mistakes

Engineers reach for `tcp_tw_recycle` when they see high `TIME_WAIT` counts because older tutorials still recommend it. That flag was removed from modern Linux kernels because it broke connections from any client sitting behind NAT, silently rejecting legitimate users. The correct fix is `tcp_tw_reuse` combined with actual connection pooling in the application, which prevents the port churn in the first place rather than just tolerating it.

Teams confuse `TIME_WAIT` and `CLOSE_WAIT` because the names sound similar and both show up in the same `ss` output. They represent opposite roles in the connection close sequence and have opposite fixes - `TIME_WAIT` is a volume-tuning problem, `CLOSE_WAIT` is an application bug where `close()` is never called. Treating one as the other wastes hours chasing the wrong layer.

DNS TTLs get lowered five minutes before a planned cutover instead of hours or a day before. Clients holding the old, longer TTL in cache never see the change in time, and the "instant" cutover takes as long as the *old* TTL to propagate, not the new one.

Gruesomely aggressive TCP or HTTP liveness probes get configured for gRPC services because that is what Kubernetes ships by default, and the port genuinely does accept connections - so the probe reports healthy while every actual RPC behind it is failing due to an exhausted database pool or similar internal fault.

Load balancer algorithm choice gets treated as a one-time setup decision instead of something to revisit as traffic patterns change. A service that started with uniform, cheap requests and grew a few expensive endpoints often still runs round robin, quietly queuing new traffic behind pods stuck on slow requests.

Certificate expiry alerts get set for the actual expiry date instead of a 30-day warning window, leaving no time to test and roll out a renewal before the outage happens - by the time anyone notices, every client is already failing the handshake.

`openssl s_client` gets reached for immediately on any HTTPS failure, even when the real symptom is a handshake timeout with zero response - which means TLS never started at all, and the actual problem is a firewall, security group, or network policy blocking the port before any TLS negotiation could occur.

`net.core.somaxconn` gets raised on its own and the team assumes the connection-timeout problem is solved. The kernel actually uses whichever is smaller between that setting and the application's own `listen()` backlog argument, so an unchanged low backlog value in the application config silently caps the queue at the old limit regardless of the kernel change.

HTTP/2 gets assumed to be strictly faster than HTTP/1.1 because of multiplexing, and a lossy-network latency spike gets blamed on the application instead of the transport layer. A single dropped packet on an HTTP/2 connection can stall every multiplexed stream sharing it, a failure mode HTTP/1.1's multiple parallel connections do not share to the same degree.

A pod-to-Service connectivity failure gets "fixed" by restarting the pod before anyone traces the actual packet path. Most of these incidents are a stale iptables or IPVS rule, an out-of-sync kube-proxy, or a conntrack entry still pointing at a pod IP that no longer exists - restarting the destination pod does not touch any of those, and the same failure often reappears minutes later.

