# Easy-VPN-Ansible

This project provides Ansible playbooks for quickly setting up a VPS to bypass internet censorship. 
The following roles can be set together or separately (all in Docker):
- WireGuard VPN server
- VLESS (XTLS-Reality) server
- Telegram proxy (MTProxy)

After a successful deployment, client configuration files are saved locally under `ansible/client_configs`

## Getting Started

### Control Machine (your laptop)

- An Ansible control machine with the following:
  - `ansible` package installed
  - SSH access to your Debian/Ubuntu VPS.

#### Install Prerequisites on Ubuntu/Debian:
```bash
# Install Ansible
sudo apt update
sudo apt install -y ansible

```

#### Install Prerequisites on macOS:
```bash
# Install Ansible using Homebrew
brew install ansible
```

### Target Server (VPS)

Before running the Ansible playbook, prepare your new server:

#### 2. Set Up SSH Key Authentication
Copy your public key to the server:
```bash
ssh-copy-id your_username@YOUR_SERVER_IP
```

#### 3. Configure Passwordless Sudo (Required for Ansible)
SSH into your server and configure passwordless sudo with one command:

```bash
# SSH to your server
ssh your_username@YOUR_SERVER_IP

# Configure passwordless sudo in one command
echo "$(whoami) ALL=(ALL) NOPASSWD:ALL" | sudo -k tee /etc/sudoers.d/$(whoami)
```

**Test passwordless sudo:**
```bash
# Should run without asking for password
sudo whoami
# Expected output: root
```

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

    # For multiple servers, add additional lines:
    # server2.example.com ansible_user=your_ssh_username
    # server3.example.com ansible_user=your_ssh_username
    ```

    Replace `your_vps_ip_address` and `your_ssh_username` with your actual VPS IP and SSH username.

4.  **Run the server initialization tasks:**

    This will install all the necessary packages on the server, including Docker, and configure the system.

    ```bash
    ansible-playbook -i inventory.ini playbook.yml --tags "init"
    ```

5.  **Deploy the necessary role:**

    EXAMPLE: Run all services

    ```bash
    ansible-playbook -i inventory.ini playbook.yml --tags "deploy_wireguard,deploy_vless,deploy_mtproxy"
    ```

    EXAMPLE: Run only WireGuard
      ```bash
      ansible-playbook -i inventory.ini playbook.yml --tags "deploy_wireguard"
      ```

    EXAMPLE: Run only VLESS
      ```bash
      ansible-playbook -i inventory.ini playbook.yml --tags "deploy_vless"
      ```

    EXAMPLE: Run only MTProxy (Telegram)
      ```bash
      ansible-playbook -i inventory.ini playbook.yml --tags "deploy_mtproxy"
      ```

    EXAMPLE: A dry run:
    ```bash
    ansible-playbook -C -D -i inventory.ini playbook.yml --tags "deploy_wireguard,deploy_vless,deploy_mtproxy"
    ```


## GitHub Actions Deployment

This project includes a GitHub Actions workflow that allows you to deploy the VPN services through the GitHub web interface, without needing to run Ansible commands locally.

### Setup Requirements

1. **SSH Private Key**: Add your SSH private key as a GitHub repository secret:
   - Go to your repository Settings > Secrets and variables > Actions
   - Click "New repository secret"
   - Name: `SSH_PRIVATE_KEY`
   - Value: Paste your complete SSH private key content

2. **Inventory File (Optional)**: You can optionally set the inventory content as a GitHub variable:
   - Go to Settings > Secrets and variables > Actions > Variables
   - Click "New repository variable"
   - Name: `INVENTORY_CONTENT`
   - Value: The complete content of your inventory file (leave empty to use default `ansible/inventory.ini`)

### Running the Deployment

1. Navigate to the **Actions** tab in your GitHub repository
2. Select **"Deploy services"** workflow from the list
3. Click **"Run workflow"**
4. Choose your deployment options:
   - **Deploy WireGuard**: Check this to install WireGuard VPN service
   - **Deploy VLESS**: Check this to install VLESS proxy service
   - **Deploy MTProxy**: Check this to install Telegram MTProxy service
5. Click **"Run workflow"** to start the deployment

### Deployment Options

- **Deploy WireGuard**: Sets up WireGuard VPN server using the `deploy_wireguard` tag
- **Deploy VLESS**: Sets up VLESS proxy server using the `deploy_vless` tag
- **Deploy MTProxy**: Sets up Telegram MTProxy server using the `deploy_mtproxy` tag
- You can select any combination of services in a single run

### Downloading Client Configurations

After the deployment completes successfully:

1. Go to the workflow run summary
2. Click on the **Artifacts** section
3. Download the `client-configurations-{run_number}` artifact
4. Extract the ZIP file to access your client configurations

The artifact will contain:
- WireGuard client configuration files (.conf) and QR codes (.png)
- VLESS client configuration files and QR codes
- MTProxy client configuration files (tg:// proxy links)
- All files are organized in server-specific directories

### Workflow Features

- **Manual Trigger**: Workflow runs only when manually initiated
- **Flexible Deployment**: Choose to deploy WireGuard, VLESS, MTProxy, or any combination
- **SSH Authentication**: Secure key-based authentication using GitHub secrets
- **Configurable Inventory**: Use custom inventory content or fall back to project default
- **Artifact Collection**: Automatically collects and uploads client configuration files
- **Error Handling**: Validates deployment options before execution

## Ansible Roles

### `server_init`

This role performs basic server setup and installs the following packages:

- `tmux`
- `htop`
- `docker.io`

### `wireguard_server`

This role sets up a WireGuard VPN server using the `linuxserver/wireguard` Docker image. It creates a configuration directory on the host, runs the container, and prints the client configuration to the console. It uses variables defined in `ansible/group_vars/all.yml` for configuration.

**Note:** The WireGuard container generates client configuration files with the naming pattern `peer_{{ client_name }}/peer_{{ client_name }}.conf`.

After running the configuration tasks, the client configuration file and QR code will be saved locally in the `ansible/client_configs/` directory.

**For single server setups:**
```
client_configs/
└── your_vps_ip_address/
    ├── wireguard/
    │   ├── peer1.conf - WireGuard client configuration file
    │   └── peer1.png - QR code for easy mobile client setup
    ├── vless/
    │   ├── vless_client.conf - VLESS client configuration URL
    │   └── client_qr.png - QR code image for mobile client setup
    └── mtproxy/
        └── mtproxy_client.conf - tg://proxy link for Telegram
```

**For multiple servers:** Each server gets its own subdirectory named after the server hostname/IP address:
```
client_configs/
├── server1.example.com/
│   ├── wireguard/
│   │   ├── peer1.conf
│   │   └── peer1.png
│   ├── vless/
│   │   ├── vless_client.conf
│   │   └── client_qr.png
│   └── mtproxy/
│       └── mtproxy_client.conf
├── server2.example.com/
│   ├── wireguard/
│   │   ├── peer1.conf
│   │   └── peer1.png
│   ├── vless/
│   │   ├── vless_client.conf
│   │   └── client_qr.png
│   └── mtproxy/
│       └── mtproxy_client.conf
└── ...
```

### `vless_server`

This role sets up a VLESS server using the `myelectronix/xtls-reality` Docker image. It creates a secure proxy server that mimics HTTPS traffic and displays a client QR code for easy mobile setup. The role automatically generates a random SHORT_ID for security.

**Features:**
- Automatically generates a unique SHORT_ID for each deployment
- Uses port 443 for HTTPS traffic mimicry
- Displays client QR code in the console output
- Generates QR code image inside the container
- Copies QR code image to local machine
- Saves client configuration as text file
- Persistent configuration via Docker volume

**Client Configuration Files:**
After running the VLESS setup, you'll get:
- VLESS client URL saved to `client_configs/{{ inventory_hostname }}/vless/vless_client.conf`
- QR code image saved to `client_configs/{{ inventory_hostname }}/vless/client_qr.png`
- Client configuration displayed in console output

The `{{ inventory_hostname }}` will be replaced with the actual server IP address or hostname from your inventory file.

### `mtproxy_server`

This role sets up a Telegram MTProxy server using the community `uppal/telemt-docker` image, which runs the `telemt` proxy in Fake TLS mode. MTProxy allows Telegram users to bypass internet censorship by obfuscating their Telegram traffic. See the [official documentation](https://core.telegram.org/proxy) for more details.

**Features:**
- Produces a `tg://proxy?...` link — open it directly in Telegram to connect
- Uses Fake TLS mode (`ee` prefix) with SNI fronting for stronger traffic camouflage
- Persists the MTProxy user secret on the VPS and generates a `telemt.toml` config automatically

**Client Configuration Files:**
After running the MTProxy setup, you'll get:
- Proxy link saved to `client_configs/{{ inventory_hostname }}/mtproxy/mtproxy_client.conf`
- The link is also displayed in the Ansible console output

To connect, open the `tg://proxy?...` link on your device, or manually enter the server, port, and Fake TLS secret in Telegram under *Settings > Data and Storage > Proxy*.

### Firewall Configuration

The firewall configuration automatically handles WireGuard, VLESS, and MTProxy ports. It supports multiple firewall tools and uses existing ones without installing additional packages:

- **UFW**: If UFW is already installed, it will be enabled and configured
- **firewalld**: If firewalld is available, it will be used instead of UFW
- **iptables**: If neither UFW nor firewalld is available but iptables is present, the port will be opened via iptables
- The role checks if ports are already open before making changes

**Ports configured:**
- WireGuard port (default: 51820/UDP)
- VLESS port (default: 443/TCP)
- MTProxy port (default: 8443/TCP)

**Note:** The VLESS server uses port 443 (HTTPS), which is typically already open on most systems, but the firewall role will ensure it's accessible if needed.

#### Configuration Variables

The following variables in `ansible/group_vars/all.yml` are used to configure the services:

**WireGuard Variables:**
- `wireguard_docker_image`: The Docker image for WireGuard server (default: `linuxserver/wireguard`).
- `wireguard_port`: The UDP port for the WireGuard server (default: `51820`).
- `wireguard_vpn_subnet`: The VPN subnet (default: `10.13.13.0/24`).
- `wireguard_dns_servers`: DNS servers for the VPN clients (default: `1.1.1.1`).
- `wireguard_client_name`: The name of the client peer to be created (default: `peer1`).
- `wireguard_config_dir`: The directory on the host to store the WireGuard configuration (default: `/etc/wireguard-docker`).

**VLESS Variables:**
- `vless_docker_image`: The Docker image for VLESS server (default: `myelectronix/xtls-reality:latest`).
- `vless_config_dir`: The directory on the host to store the VLESS configuration (default: `/etc/vless-docker`).
- `vless_sni`: The SNI (Server Name Indication) for TLS masking (default: `www.microsoft.com`).
- `vless_port`: The TCP port for the VLESS server (default: `443`).
- **Note:** SHORT_ID is automatically generated at runtime for security.

**MTProxy Variables:**
- `mtproxy_docker_image`: The Docker image for MTProxy server (default: `uppal/telemt-docker:latest`).
- `mtproxy_port`: The TCP port for the MTProxy server (default: `8443`).
- `mtproxy_config_dir`: The directory on the host to store the MTProxy configuration (default: `/etc/mtproxy-docker`).
- `mtproxy_tls_domain`: The Fake TLS SNI domain embedded into the client secret (default: `www.cloudflare.com`).
- **Note:** The proxy secret is auto-generated on first run, persisted in the config directory, and combined with the SNI to produce an `ee...` Fake TLS client secret.

**System Variables:**
- `wireguard_puid`: The user ID to run WireGuard container as (default: `1000`).
- `wireguard_pgid`: The group ID to run WireGuard container as (default: `1000`).
- `wireguard_tz`: The timezone for WireGuard container (default: `Etc/UTC`).

**Client Configuration Variables:**
- `client_config_base_dir`: Base directory for client configurations (default: `"{{ playbook_dir }}/client_configs"`)
- `client_config_server_dir`: Server-specific directory (automatically set to `"{{ client_config_base_dir }}/{{ inventory_hostname }}"`)
