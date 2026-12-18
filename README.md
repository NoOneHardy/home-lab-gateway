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

1. A request arrives at the Pi, which will later also terminate HTTPS and filter suspicious traffic.
2. The Pi looks up the service by hostname and finds its assigned server in the configuration.
3. If the server is off, the Pi wakes it and polls the service until it is actually ready.
4. The Pi proxies the traffic to the service.
5. After a period of inactivity, the Pi shuts the server down gracefully.

Servers are managed independently, so one can run while another stays off.

### While a server starts

| Client | Behaviour |
| --- | --- |
| Browser | Animated status page that opens the service once it is ready, with an error and retry option on failure |
| API | Configurable per service: wait for a bounded time, or answer `503` with `Retry-After` (the proof of concept always answers `503`) |

### When a server shuts down

A server shuts down after its idle timeout (30 minutes by default, configurable per server), but only if it has:

- no active requests or connections
- nobody logged in over SSH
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

**Stack:** a Raspberry Pi 5 running the gateway, a Go service in Docker Compose that forwards traffic itself ([ADR 0001](docs/adr/0001-gateway-proxies-traffic-itself.md)). Nginx can be placed in front of it later, for example for TLS. Servers are put to sleep over SSH with a key restricted to a single script ([ADR 0002](docs/adr/0002-sleep-through-restricted-ssh-key.md)). WireGuard on the Pi is a candidate for private, non-web access.

The terms used here are defined in the [glossary](GLOSSARY.md).

## 🚀 First step: proof of concept

With one physical server running Alexandria, on the LAN over plain HTTP:

- [ ] Find out which sleep and wake methods the servers support (suspend, power-off, Wake-on-LAN, IPMI)
- [ ] Wake the server on an HTTP request, showing browsers a status page and answering other clients with `503`
- [ ] Wait until the service is ready
- [ ] Proxy requests to it
- [ ] Put it to sleep after inactivity, unless someone is logged in over SSH
- [ ] Measure the throughput through the gateway on the Pi

## ❓ Open questions

- Do both servers support Wake-on-LAN from suspend or the powered-off state, or IPMI?
- Can SFTP replace FTP, or are FTP data connections needed?
- Which other protocols, routing rules and security requirements are needed?
- Is the Pi's TLS and proxy throughput sufficient?

SSH goes directly to a server and does not wake it: open a service first, then connect. The Pi and both servers are on the same network, the LAN for the proof of concept and a DMZ later.

## 📄 License

Home Lab Gateway is free software under the [GNU General Public License v3.0](LICENSE).
