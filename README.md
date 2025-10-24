# Easy-VPN

This project provides Ansible playbooks to set up a Debian/Ubuntu VPS with basic server initialization, a WireGuard VPN server, and a VLESS REALITY server running in Docker containers.

## Getting Started

### Prerequisites

- An Ansible control machine.
- SSH access to your Debian/Ubuntu VPS.

### Usage

1.  **Navigate to the `ansible` directory:**

    ```bash
    cd ansible
    ```

2.  **Install Ansible collections:**

    ```bash
    ansible-galaxy collection install -r collections/requirements.yml
    ```

3.  **Create an inventory file** (e.g., `inventory.ini`) with your VPS details:

    ```ini
    [vps]
    your_vps_ip_address ansible_user=your_ssh_username
    ```

    Replace `your_vps_ip_address` and `your_ssh_username` with your actual VPS IP and SSH username.

4.  **Run the installation tasks:**

    This will install all the necessary packages on the server, including Docker.

    ```bash
    ansible-playbook -i inventory.ini playbook.yml --tags "install"
    ```

5.  **Run the configuration tasks:**

    This will configure the services and start the WireGuard and VLESS REALITY Docker containers. You can run this step with the `--check` flag for a dry run.

    ```bash
    ansible-playbook -i inventory.ini playbook.yml --tags "configure"
    ```

    For a dry run:

    ```bash
    ansible-playbook -C -D -i inventory.ini playbook.yml --tags "configure"
    ```

6.  **Run specific services only:**

    - Run only WireGuard setup:
      ```bash
      ansible-playbook -i inventory.ini playbook.yml --tags "wireguard"
      ```

    - Run only VLESS REALITY setup:
      ```bash
      ansible-playbook -i inventory.ini playbook.yml --tags "vless"
      ```

## Roles

### `server_init`

This role performs basic server setup and installs the following packages:

- `tmux`
- `htop`
- `docker.io`

### `wireguard_server`

This role sets up a WireGuard VPN server using the `linuxserver/wireguard` Docker image. It creates a configuration directory on the host, runs the container, and prints the client configuration to the console. It uses variables defined in `ansible/group_vars/all.yml` for configuration.

**Note:** The WireGuard container generates client configuration files with the naming pattern `peer_{{ client_name }}/peer_{{ client_name }}.conf`.

After running the configuration tasks, the client configuration file and QR code will be saved locally in the `ansible/client_configs/` directory:
- `peer1.conf` - WireGuard client configuration file
- `peer1.png` - QR code for easy mobile client setup

### `vless_reality`

This role sets up a VLESS REALITY server using the `myelectronix/xtls-reality` Docker image. It creates a secure proxy server that mimics HTTPS traffic and displays a client QR code for easy mobile setup. The role automatically generates a random SHORT_ID for security.

**Features:**
- Automatically generates a unique SHORT_ID for each deployment
- Uses port 443 for HTTPS traffic mimicry
- Displays client QR code in the console output
- Persistent configuration via Docker volume

### Firewall Configuration

The WireGuard server role automatically configures the firewall to allow incoming UDP traffic on the WireGuard port (default: 51820). It uses existing firewall tools without installing additional packages:

- **UFW**: If UFW is already installed, it will be enabled and configured
- **iptables**: If UFW is not available but iptables is present, the port will be opened via iptables
- The role checks if the port is already open before making changes

**Note:** The VLESS REALITY server uses port 443 (HTTPS), which is typically already open on most systems. If you have firewall restrictions, ensure port 443 is accessible.

#### Configuration Variables

The following variables in `ansible/group_vars/all.yml` are used to configure the services:

**WireGuard Variables:**
- `wireguard_port`: The UDP port for the WireGuard server (default: `51820`).
- `wireguard_vpn_subnet`: The VPN subnet (default: `10.13.13.0/24`).
- `wireguard_dns_servers`: DNS servers for the VPN clients (default: `1.1.1.1`).
- `wireguard_client_name`: The name of the client peer to be created (default: `peer1`).
- `wireguard_config_dir`: The directory on the host to store the WireGuard configuration (default: `/etc/wireguard-docker`).

**VLESS REALITY Variables:**
- `vless_reality_sni`: The SNI (Server Name Indication) for TLS masking (default: `www.microsoft.com`).
- **Note:** SHORT_ID is automatically generated at runtime for security.

**System Variables:**
- `puid`: The user ID to run containers as (default: `1000`).
- `pgid`: The group ID to run containers as (default: `1000`).
- `tz`: The timezone for containers (default: `Etc/UTC`).
