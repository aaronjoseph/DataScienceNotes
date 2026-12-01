---
tags:
  - devops
---

SSH Tunneling - allows you to access to certain part of the network

`Tunneling`, here some ports on a network are not accessible while other ports are accessible, so in tunneling you enter through the open port and then listen to the blocked ports

### Local Port Forwarding

- Here there is a need to access remote resources that cannot be accessed
- Internal Remote Database

### Remote Port Forwarding

- If you wish to share the resources that others don't have access to 
- This is the opposite of Local Port Forwarding
- `This is rarely used`

### Dynamic Tunnel 

- It creates SOCKS Proxy in Client side
- All client application are configured to SOCKS proxy settings
- 