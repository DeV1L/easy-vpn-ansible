# Getting Started

## Requirements

Control machine:
- Ansible installed
- SSH access to your VPS

Target server:
- Debian or Ubuntu
- Your SSH public key installed
- Passwordless `sudo` for the Ansible user

## Install Ansible

Ubuntu or Debian:

```bash
sudo apt update
sudo apt install -y ansible
```

macOS:

```bash
brew install ansible
```

## Prepare the VPS

Copy your public key:

```bash
ssh-copy-id your_username@YOUR_SERVER_IP
```

Enable passwordless `sudo`:

```bash
ssh your_username@YOUR_SERVER_IP
echo "$(whoami) ALL=(ALL) NOPASSWD:ALL" | sudo -k tee /etc/sudoers.d/$(whoami)
sudo whoami
```

Expected output:

```text
root
```

## Inventory

Edit [ansible/inventory.ini](/home/ubuntu/git/dev1l/easy-vpn/ansible/inventory.ini):

```ini
[vps]
your_vps_ip_address ansible_user=your_ssh_username

# Additional servers:
# server2.example.com ansible_user=your_ssh_username
# server3.example.com ansible_user=your_ssh_username
```

## Local Deployment

Install collections:

```bash
cd ansible
ansible-galaxy collection install -r collections/requirements.yml
```

Initialize the server:

```bash
ansible-playbook -i inventory.ini playbook.yml --tags "init"
```

Deploy all services:

```bash
ansible-playbook -i inventory.ini playbook.yml --tags "deploy_wireguard,deploy_vless,deploy_mtproxy"
```

Deploy individual services:

```bash
ansible-playbook -i inventory.ini playbook.yml --tags "deploy_wireguard"
ansible-playbook -i inventory.ini playbook.yml --tags "deploy_vless"
ansible-playbook -i inventory.ini playbook.yml --tags "deploy_mtproxy"
```

Dry run:

```bash
ansible-playbook -C -D -i inventory.ini playbook.yml --tags "deploy_wireguard,deploy_vless,deploy_mtproxy"
```
