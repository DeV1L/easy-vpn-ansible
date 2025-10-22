# Easy-VPN

This project provides Ansible playbooks to set up a Debian/Ubuntu VPS with basic server initialization and a WireGuard VPN server.

## Getting Started

### Prerequisites

- An Ansible control machine.
- SSH access to your Debian/Ubuntu VPS.

### Usage

1.  **Navigate to the `ansible` directory:**

    ```bash
    cd ansible
    ```

2.  **Create an inventory file** (e.g., `inventory.ini`) with your VPS details:

    ```ini
    [vps]
    your_vps_ip_address ansible_user=your_ssh_username
    ```

    Replace `your_vps_ip_address` and `your_ssh_username` with your actual VPS IP and SSH username.

3.  **Run the playbook:**

    ```bash
    ansible-playbook -i inventory.ini playbook.yml
    ```

## Roles

### `server_init`

This role performs basic server setup and installs the following packages:

- `tmux`
- `htop`
- `docker.io`

### `wireguard_server`

This role sets up a WireGuard VPN server, generates server and client keys, configures the server, enables IP forwarding, and prints the client configuration to the console. It uses variables defined in `ansible/group_vars/all.yml` for configurable options like port, VPN subnet, and DNS servers.
