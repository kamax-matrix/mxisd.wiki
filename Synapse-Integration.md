# Synapse integration

## Preparation
The current Matrix API requires that the identity server is reachable using the same URL from clients and from servers.  
First step is to choose a domain name that will fit this requirement. `example.org` will be used here.  
It is recommended to use the same domain name as the one used for the homeserver.

## Configure synapse
Add this domain name into the `homeserver.yaml` at `trusted_third_party_id_servers` and restart synapse.
In a typical configuration, you would end up with this:
```
[...]

trusted_third_party_id_servers:
    - matrix.org
    - vector.im
    - example.org

[...]
```

## Configure HTTPS
Curreny synapse implementation enforces HTTPS when talking to the identity server. It is therefore required to be implemented.
This can be done either by mxisd directly (native mode) or using a reverse proxy in front of it (typical use case).

### Native
To be documented in details, but can be done the same way you would get Tomcat to listen on HTTPS.

### Reverse proxy
Most likely, you already have a reverse proxy sitting in front of your synapse server for all client-server comms.  
We can leverage this to also handle HTTPS at this level.
#### Apache2
In the VirtualHost handling the domain with SSL, add the following line, replacing `0.0.0.0` by the right address/host.  
**This line MUST be present before the one for the homeserver!**
```
ProxyPass /_matrix/identity http://0.0.0.0:8090/_matrix/identity
```
## Gotchas
### NATing
If you are using NAT and doing port forwarding to the homeserver/identity server running on the same box, then you will most likely run into the issue that the homeserver is not able to talk to the identity server.

This is because the domain used is a public one that will give a public IP, forcing your gateway to rewrite the packet, sending it back to the homeserver/identity server box for a connection it is not aware of (and sending a RST packet).  

You will need to either:
- have a mechanism to resolve the DNS name to the internal IP via:
  - local `/etc/hosts` or equivalent
  - your internal DNS (Bind9 with split view or dnsmasq with record overwrite)
- handle mirror NAT and perform a rewrite of the source IP after NATing (so essentially double NAT)