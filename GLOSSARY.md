# Home Lab Gateway

An always-on device that wakes home lab servers when one of their services is requested and puts them back to sleep when nobody needs them.

## Language

**Gateway**:
The always-on Raspberry Pi together with the software on it that receives requests and controls the servers.
_Avoid_: Proxy, Pi, controller

**Server**:
A physical machine that the gateway wakes and puts to sleep.
_Avoid_: Host, node, machine, target

**Service**:
An application on a server that the gateway forwards requests to. Each service is assigned to one server.
_Avoid_: App, backend, upstream

**Asleep**:
The state of a server that is not running, whether it is suspended or powered off.
_Avoid_: Off, down, offline

**Awake**:
The state of a server that is running, however it was started. Its services may not be ready yet.
_Avoid_: On, up, online

**Ready**:
The state of a service that can actually answer requests. A server being awake does not make its services ready.
_Avoid_: Healthy, available, up

**Idle**:
The state of an awake server that nothing is keeping awake.
_Avoid_: Inactive, unused

**Wake attempt**:
One try of the gateway to bring a server from asleep to its requested service being ready. It fails if that takes longer than the server's startup timeout.
_Avoid_: Boot, startup, retry
