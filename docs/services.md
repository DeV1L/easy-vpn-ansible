# Services and Configuration

## Roles

### `server_init`

Installs basic packages and configures the firewall. Current package set:
- `tmux`
- `htop`
- `docker.io`

Firewall handling prefers existing tools in this order:
- `ufw`
- `firewalld`
- `iptables`

Managed ports:
- WireGuard: `51820/udp` by default
- VLESS: `443/tcp` by default
- MTProxy: `8443/tcp` by default

### `wireguard_server`

Runs `linuxserver/wireguard` in Docker and saves the generated client config locally.

Outputs:
- `client_configs/{{ inventory_hostname }}/wireguard/peer1.conf`
- `client_configs/{{ inventory_hostname }}/wireguard/peer1.png`

### `vless_server`

Runs `myelectronix/xtls-reality` in Docker and generates a VLESS client URL plus QR code.

Outputs:
- `client_configs/{{ inventory_hostname }}/vless/vless_client.conf`
- `client_configs/{{ inventory_hostname }}/vless/client_qr.png`

### `mtproxy_server`

Runs `uppal/telemt-docker:latest` in Docker and generates a Fake TLS MTProxy configuration.

Features:
- Fake TLS client links with the `ee` prefix
- SNI fronting via `mtproxy_tls_domain`
- persistent proxy secret stored on the VPS
- generated `telemt.toml` config

Outputs:
- `client_configs/{{ inventory_hostname }}/mtproxy/mtproxy_client.conf`

## Configuration Variables

The defaults live in [ansible/group_vars/all.yml](/home/ubuntu/git/dev1l/easy-vpn/ansible/group_vars/all.yml).

WireGuard:
- `wireguard_docker_image`
- `wireguard_port`
- `wireguard_vpn_subnet`
- `wireguard_dns_servers`
- `wireguard_client_name`
- `wireguard_config_dir`
- `wireguard_puid`
- `wireguard_pgid`
- `wireguard_tz`

VLESS:
- `vless_docker_image`
- `vless_config_dir`
- `vless_sni`
- `vless_port`

MTProxy:
- `mtproxy_docker_image`
- `mtproxy_port`
- `mtproxy_config_dir`
- `mtproxy_tls_domain`

Client config output:
- `client_config_base_dir`
- `client_config_server_dir`

## Client Config Layout

Single host:

```text
client_configs/
└── your_vps_ip_address/
    ├── wireguard/
    │   ├── peer1.conf
    │   └── peer1.png
    ├── vless/
    │   ├── vless_client.conf
    │   └── client_qr.png
    └── mtproxy/
        └── mtproxy_client.conf
```

Multiple hosts:

```text
client_configs/
├── server1.example.com/
│   ├── wireguard/
│   ├── vless/
│   └── mtproxy/
├── server2.example.com/
│   ├── wireguard/
│   ├── vless/
│   └── mtproxy/
└── ...
```
