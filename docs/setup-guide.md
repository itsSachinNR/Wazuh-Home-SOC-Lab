# Setup guide

How the lab was built. Use the commands from the official Wazuh documentation for your version.

## 1. Machines

| Machine | Role |
|---|---|
| MacBook Air (Apple Silicon), VirtualBox | Ubuntu Server 24.04 **ARM64** (Wazuh server) and Kali Linux **ARM64** (attacker) |
| Windows laptop (x64), VirtualBox | Windows 11 victim |

On Apple Silicon every VM image must be ARM64. A Windows 11 ARM VM in VirtualBox had no working network adapter, so the Windows victim runs on a separate x64 laptop.

## 2. Networking

Set each VM's network adapter to **Bridged Adapter** (the host's Wi-Fi or Ethernet) so all VMs get addresses on the same LAN. NAT and NAT Network only work between VMs on the same host.

Tips:
- Reserve each VM's IP in the router (DHCP reservation), because the Wazuh agent points at the server's IP.
- If bridged Wi-Fi drops, restart networking in the VM (`sudo systemctl restart systemd-networkd`) and check `ip a`.
- On macOS, allow the browser under Privacy and Security, Local Network, or the dashboard will not open.

## 3. Wazuh server (Ubuntu)

1. Install Ubuntu Server 24.04 ARM64 with OpenSSH server enabled.
2. Run the Wazuh assisted installer (`wazuh-install.sh -a`) from the Wazuh quickstart documentation.
3. Keep `wazuh-install-files.tar` private. It contains the admin password.
4. Open `https://<server-ip>` and log in as `admin`.
5. Always shut the VM down with `sudo poweroff`, not by closing the window.

## 4. Windows agent and Sysmon

1. In the dashboard open Agents, Deploy new agent, choose Windows and enter the server IP. Run the generated command on the victim VM.
2. Install Sysmon with a community configuration (record which one you use here).
3. Forward Sysmon events by adding the `localfile` entry from [configs/windows-agent-fim-snippet.xml](../configs/windows-agent-fim-snippet.xml).
4. Add the FIM directory line from the same file, then restart the Wazuh service.
5. Confirm the agent shows **Active** in the dashboard.

## 5. Custom rules

1. Copy [rules/local_rules.xml](../rules/local_rules.xml) to `/var/ossec/etc/rules/local_rules.xml` on the server.
2. Check it: `sudo /var/ossec/bin/wazuh-analysisd -t`
3. Restart: `sudo systemctl restart wazuh-manager`

Rule IDs must be unique. Wazuh's default `local_rules.xml` contains a sample rule with ID 100001, so remove it before adding the custom rules.

## 6. Active response

Add the block from [configs/manager-active-response-snippet.xml](../configs/manager-active-response-snippet.xml) to the manager's `ossec.conf`, then restart the manager. Test with the commands in [attacks/test-commands.md](../attacks/test-commands.md).

## 7. Dashboard

Create visualizations in Discover or Visualize and add them to one dashboard. For the MITRE panel use the field `rule.mitre.id`.

## Troubleshooting

- Manager shows `failed` after a restart: `sudo /var/ossec/bin/wazuh-control stop`, then `sudo systemctl restart wazuh-manager`.
- Windows agent service hangs (Error 1053): end the stuck process in an elevated PowerShell, then `Start-Service WazuhSvc`.
