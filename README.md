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

3.  **Run the installation tasks:**

    This will install all the necessary packages on the server.

    ```bash
    ansible-playbook -i inventory.ini playbook.yml --tags "install"
    ```

4.  **Run the configuration tasks:**

    This will configure the services. You can run this step with the `--check` flag for a dry run.

    ```bash
    ansible-playbook -i inventory.ini playbook.yml --tags "configure"
    ```

    For a dry run:

    ```bash
    ansible-playbook -C -D -i inventory.ini playbook.yml --tags "configure"
    ```

## Roles

### `server_init`

This role performs basic server setup and installs the following packages:

- `tmux`
- `htop`
- `docker.io`

### `wireguard_server`

This role sets up a WireGuard VPN server, generates server and client keys, configures the server, enables IP forwarding, and prints the client configuration to the console. It uses variables defined in `ansible/group_vars/all.yml` for configurable options like port, VPN subnet, and DNS servers.