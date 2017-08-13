# HTTPS
Curreny synapse implementation enforces HTTPS when talking to the identity server. It is therefore required to be implemented.
This can be done either by mxisd directly (native mode) or using a reverse proxy in front of it (typical use case).

## Native
To be documented in details, but can be done the same way you would get Tomcat to listen on HTTPS.

## Reverse proxy
Most likely, you already have a reverse proxy sitting in front of your synapse server for all client-server comms.  
We can leverage this to also handle HTTPS at this level.
### Apache2
In the VirtualHost handling the domain with SSL, add the following line, replacing `0.0.0.0` by the right address/host.  
**This line MUST be present before the one for the homeserver!**
```
ProxyPass /_matrix/identity http://0.0.0.0:8090/_matrix/identity
```