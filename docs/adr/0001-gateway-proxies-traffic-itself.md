# The gateway proxies traffic itself instead of Nginx

The gateway service accepts requests and forwards them to services itself, rather than sitting behind Nginx as a separate wake and power-management service. Nginx would need a module or scripts to hold requests until a server is ready and to tell the gateway which servers are in use, while one program in Go sees every request and connection directly, which is what the idle rule and the status page depend on. An Nginx reverse proxy can still be placed in front of the gateway later, for example for TLS.
