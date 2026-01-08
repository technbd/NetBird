## NetBird:

NetBird is an open-source, WireGuard-based mesh VPN (similar to Tailscale) designed for teams and self-hosters. It creates a secure private network between servers, laptops, and cloud instances without exposing public ports. 


### Key Features:

#### 1. Security
- Built on WireGuard
- End-to-end encrypted traffic
- Identity-based access (OIDC, SSO)
- Fine-grained network policies

#### 2. Networking
- Peer-to-peer mesh (NAT traversal)
- Automatic relay (TURN-like) if direct connection fails
- Private IPv4 addressing
- DNS management (MagicDNS-like)

#### 3. Access Control
- Network policies instead of static firewall rules
- Group-based access
- Device posture checks (paid/self-hosted advanced)

#### 4. DevOps-friendly
- CLI + Web UI
- Kubernetes support
- Works great for:
    - SSH
    - Databases
    - Internal dashboards
    - Hybrid cloud networking



### NetBird vs Tailscale:

| Feature          | NetBird | Tailscale                |
| ---------------- | ------- | ------------------------ |
| WireGuard        | ✅       | ✅                        |
| Open Source      | ✅       | ❌                        |
| Self-hosted      | ✅       | ❌ (control plane closed) |
| SaaS option      | ✅       | ✅                        |
| ACL / Policies   | ✅       | ✅                        |
| MagicDNS         | ✅       | ✅                        |
| Exit Node        | ✅       | ✅                        |
| Setup Simplicity | Medium  | Very easy                |






### Install NetBird:

_Linux Install Script:_
```
curl -fsSL https://pkgs.netbird.io/install.sh | sh
```


_Check version:_
```
netbird version
```


_Check status:_
```
systemctl status netbird
```



### Run NetBird and log in the browser:

```
netbird up
```


_For Disconnect:_
```
netbird down
```


_Show peers:_
```
netbird status
```


```
ip addr show wt0
```




### Enable SSH Access:

```
netbird up --allow-server-ssh --enable-ssh-root
```




### Use Cases:

- Secure SSH to servers (no public IP)
- Access internal services (MySQL, PostgreSQL, MongoDB)
- Homelab + cloud networking
- Replace OpenVPN / SoftEther
- Zero-trust internal access



### Ref: 
- [NetBird Install](https://docs.netbird.io/get-started/install/linux)
- [github.com | netbird](https://github.com/netbirdio/netbird)
- [NetBird Self-hosting](https://docs.netbird.io/selfhosted/selfhosted-quickstart)
- [Netbird into Proxmox](https://www.youtube.com/watch?v=KD58QgXNCgo)


