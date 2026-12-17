<div align="center">

# 🔌 Home Lab Gateway

**Servers that sleep until someone needs them.**

An always-on Raspberry Pi that wakes home lab servers on demand, forwards traffic once they are ready, and shuts them down again when idle.

</div>

---

> [!NOTE]
> **Status: concept.** Nothing is implemented yet. This README describes the intended design; the first step is a [proof of concept](#-first-step-proof-of-concept).

## 💡 Why?

Home lab servers that run around the clock make noise and use power even when nobody is using them. The gateway keeps only a Raspberry Pi running and starts each server when one of its services is requested.

## ⚙️ How it works

1. A request arrives at the Pi, which terminates HTTPS and filters suspicious traffic.
2. The Pi looks up the service and its assigned server in the routing configuration.
3. If the server is off, the Pi wakes it and polls the service until it is actually ready.
4. The Pi proxies the traffic to the service.
5. After a period of inactivity, the Pi shuts the server down gracefully.

Servers are managed independently, so one can run while another stays off.

### While a server starts

| Client | Behaviour |
| --- | --- |
| Browser | Animated status page that opens the service once it is ready, with an error and retry option on failure |
| API | Configurable per service: wait for a bounded time, or answer `503` with `Retry-After` |

### When a server shuts down

A server shuts down after its idle timeout (30 minutes by default, configurable per server), but only if it has:

- no active requests or connections
- no running jobs dispatched by the Pi
- no services marked as permanently available

Background tasks running inside a service are not detected at first. Services that need uninterrupted processing must be configured accordingly.

## 🎯 Planned scope

- **Ingress:** reverse proxy with domain-based routing on the Pi
- **Power management:** central control of server state, wake and shutdown
- **Scheduler:** cron jobs that wake their target, wait for readiness and track completion
- **Web administration:** configuration of servers, services and jobs
- **Wake authorization per service:** unrestricted, human verification while the server is offline, or authenticated

**Deferred:** multiple servers per service, failover, load balancing, and an asynchronous job queue for API requests.

**Proposed stack:** Raspberry Pi 5, Nginx and a custom wake/power-management service. WireGuard on the Pi is a candidate for private, non-web access.

## 🚀 First step: proof of concept

With one physical server:

- [ ] Verify that the hardware can be woken from the powered-off state
- [ ] Wake it on an HTTP request
- [ ] Wait until the application is ready
- [ ] Proxy requests to it
- [ ] Shut it down gracefully after inactivity

## ❓ Open questions

- Do both servers support Wake-on-LAN from the powered-off state, or IPMI?
- How are SSH connections and timeouts handled while a server boots?
- Can SFTP replace FTP, or are FTP data connections needed?
- Which other protocols, routing rules and security requirements are needed?
- How does Nginx integrate with the wake service?
- Is the Pi's TLS and proxy throughput sufficient?

**Untested assumption:** the Pi and both servers are on the same network.

## 📄 License

Home Lab Gateway is free software under the [GNU General Public License v3.0](LICENSE).
