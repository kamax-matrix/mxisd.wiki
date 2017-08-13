# Preparation
The current Matrix API requires that the identity server is reachable using the same URL from clients and from servers.  
First step is to choose a domain name that will fit this requirement. `example.org` will be used here.  
It is recommended to use the same domain name as the one used for the homeserver.

# Synapse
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