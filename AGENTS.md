# Task
Create an Ansible code for install the following roles to a new Debian / Ubuntu VPS.

# Roles
## Server init
The role does basic setup and install packages from the list.
Packages list:
- tmux
- htop
- Docker

## WireGuard server
The role setup a WireGuard server and saves the client config.

## VLESS server
The role setup a VLESS REALITY server and saves the client config.

# Allowed commands
You are allowed to execute the following commands.
1. ansible-playbook -C -D -i inventory.ini playbook.yml | tee dry-run.txt # to run the playbook in a dry-run mode and check the result 
2. ansible-playbook -i inventory.ini playbook.yml -l gcp-tmp # to make the real changes on the test server

# Additional instructions
- Always update README.md when you change anything in the project
- Ask user if you miss any details about the project or have any doubts about how to achieve the goal
