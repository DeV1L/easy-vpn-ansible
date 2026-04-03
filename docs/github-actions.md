# GitHub Actions Deployment

This repository includes a manual GitHub Actions workflow that runs the same Ansible deployment from the web UI.

## Required Setup

Add your SSH private key as a repository secret:
- Name: `SSH_PRIVATE_KEY`
- Value: your full private key contents

Optional: add inventory contents as a repository variable:
- Name: `INVENTORY_CONTENT`
- Value: full contents of `ansible/inventory.ini`

If `INVENTORY_CONTENT` is empty, the workflow uses [ansible/inventory.ini](/home/ubuntu/git/dev1l/easy-vpn/ansible/inventory.ini) from the repo.

## Run the Workflow

1. Open the GitHub repository Actions tab.
2. Select `Deploy services`.
3. Click `Run workflow`.
4. Choose any combination of:
   - WireGuard
   - VLESS
   - MTProxy
5. Start the run.

The workflow always includes the `init` tag, then adds the selected deployment tags.

## Artifacts

After the run completes, download the `client-configurations-{run_number}` artifact from the workflow summary.

It includes:
- WireGuard client configs and QR codes
- VLESS client config and QR code
- MTProxy `tg://proxy` client links

Files are grouped by inventory host under `ansible/client_configs/<inventory_hostname>/`.
