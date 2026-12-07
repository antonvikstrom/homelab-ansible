# Ansible: home lab automation

![ansible-lint](https://github.com/antonvikstrom/homelab-ansible/actions/workflows/ansible-lint.yml/badge.svg)

Ansible playbooks and roles for my home lab. They take a Linux machine from a clean snapshot to sending logs to my SIEMs, with one command per step and no manual changes.
 
So far there are two parts:
 
- **Splunk Universal Forwarder:** playbooks that install, upgrade and configure the forwarder.
- **Elastic Agent:** a role that installs Elastic Agent and enrolls it in Fleet. Built for my [Elastic detection lab](https://github.com/antonvikstrom/elastic-detection-lab).
 
This is part of my home lab. See [Building a Secure Enterprise Cyber Lab](https://github.com/antonvikstrom/building-secure-home-lab) for the network and the SIEM.
 
## Splunk Universal Forwarder
 
- `bootstrap.yml` logs in with the local admin account once and creates an `ansible` user with sudo rights and key-only login.
- `install_uf.yml` installs or upgrades the Splunk Universal Forwarder, sends to the Splunk server on port 9997, and monitors `/var/log/auth.log` (as `linux_secure`) and `/var/log/syslog` (as `syslog`) into the `linux` index.
- A second run reports `changed=0`. The playbooks only change what is missing.

<img width="1512" height="136" alt="First playbook run on a clean snapshot" src="https://github.com/user-attachments/assets/7ec5e2c5-14f0-454c-9c2c-f1e08548cf3e" />

*First run against nix-client01 rolled back to its July snapshot. The old forwarder is stopped, upgraded, configured and started again.*

<img width="1200" height="135" alt="Both log sources arriving in Splunk" src="https://github.com/user-attachments/assets/70ce241d-96f5-4eb2-9e1c-d73a1530ac55" />

*Both log sources arriving in Splunk with the right sourcetypes, a few minutes after the run.*

## Elastic Agent
 
`install_elastic_agent.yml` runs the `elastic_agent` role:
 
```
roles/elastic_agent/
├── defaults/main.yml   # agent version, Fleet URL, CA path, temp folder
├── files/              # the lab CA certificate (public, not secret)
└── tasks/main.yml
```
 
The role checks first whether the agent is already installed. If it is, it skips the whole install, so the second run reports `changed=0`. Otherwise it copies the CA, downloads the agent and checks it against Elastic's published SHA-512, installs it and enrolls it in Fleet. The enrollment token comes from Ansible Vault, and `no_log` keeps it out of the output. The temporary files are removed afterwards, even if a step fails.
 
I made this a role instead of a single playbook, since it was the second thing I automated and I wanted it reusable for more machines.
 
## Setup
 
| Machine | Role | IP |
|---|---|---|
| ansible-ctl | Control node (Ubuntu 24.04 LXC on Proxmox) | 10.1.1.30 |
| nix-client01 | Target (Ubuntu) | 10.1.3.101 |
| splunk-siem | Splunk Enterprise | 10.1.1.10 |
| elastic-01 | Elasticsearch, Kibana, Fleet Server | 10.1.1.40 |
 
pfSense only allows SSH from ansible-ctl to the target.
 
## Usage
 
```bash
# Put the Splunk UF .deb in files/ (not in git, see files/README.md)
ansible-vault create group_vars/linux_clients/vault.yml   # see vault.yml.example
ansible-playbook bootstrap.yml -k -K                       # once per new machine
ansible-playbook install_uf.yml --ask-vault-pass
ansible-playbook install_elastic_agent.yml --ask-vault-pass
```
 
## Decisions
 
- **A separate control node instead of my Mac.** It sits in the server zone, so the firewall rule is one host and one port.
- **A dedicated `ansible` user with key login.** Not root, and not my own account. Easy to see in the logs what Ansible did.
- **Secrets in Ansible Vault.** The sudo password and the Elastic enrollment token are never typed in or stored in plain text. The vault file itself is not in the repo either, since it can be cracked offline if the vault password is weak.
- **A deploy key for GitHub.** The control node can push to this repo only, not to my whole account.
- **ansible-lint in GitHub Actions.** Every push is checked against the production profile.
 
## Problems I ran into
 
- **sudo-rs.** Newer Ubuntu uses sudo-rs, and Ansible timed out waiting for a sudo prompt it didn't recognize. Classic sudo is still installed as `sudo.ws`, so I set `become_exe = sudo.ws` in `ansible.cfg`.
- **Wrong documentation.** My notes said the client was `linux-client01` at 10.1.3.150. The first connection test showed it was really `nix-client01` at 10.1.3.101. I fixed the notes, not the machine. The inventory file is now where machine names and IPs live. Ansible uses it on every run, so if it's wrong, I find out right away, unlike a table in my notes.
- **The forwarder stopped after an upgrade.** The new version waited for license acceptance and never started, so no data arrived. Searching with `_index_earliest` (arrival time) instead of `earliest` showed it right away, since old syslog lines keep their old timestamps.
- **The upgrade failed on a clean snapshot.** Splunk will not migrate while it is running. The playbook now does a dry run of the install, stops the forwarder only if an upgrade is needed, and accepts the license before starting it again. These tasks must run before handlers would, so they have a `noqa` comment explaining why.
- **Local lint passed, CI failed.** Ubuntu's ansible-lint was older than the one in GitHub Actions and missed the `partial-become` rule. CI is the version that counts.
- **No space left on device.** The first Elastic Agent run failed while unpacking, even though the disk had 14 GB free. `/tmp` on the client turned out to be a tmpfs, a small filesystem in RAM, only 822 MB. The role now unpacks in `/var/tmp`, which is on disk.
 
## Next
 
- Windows clients over WinRM (forwarder, Sysmon and Elastic Agent)
- Move the Splunk forwarder playbook into a role too, like the Elastic one
