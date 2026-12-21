# Expense Tracker · Ansible Configuration

Ansible roles and playbook that configure every server of the **Expense Tracker** DEV environment: the DevOps EC2 (Jenkins, Prometheus, Grafana) and the two application servers (Nginx on the frontend, Node.js + systemd on the backend), plus node_exporter everywhere. The playbook is **idempotent**: a second run reports `changed=0`.

> Part of a four-repo DevOps project. See the [infra repo](https://github.com/mtalhaleo2002/expense-tracker-infra) for the full architecture.

---

## Screenshots

| Playbook rerun: changed=0 | Jenkins installed by Ansible |
|---|---|
| ![Ansible idempotent](docs/screenshots/01-ansible-idempotent.png) | ![Jenkins](docs/screenshots/02-jenkins-home.png) |

| Prometheus targets all UP | Grafana Node Exporter dashboard |
|---|---|
| ![Prometheus targets](docs/screenshots/03-prometheus-targets.png) | ![Grafana](docs/screenshots/04-grafana-dashboard.png) |

---

## What gets configured

| Role | Hosts | What it does |
|---|---|---|
| `common` | devops | Base packages, Java 21, Git, AWS CLI v2, Terraform |
| `jenkins` | devops | Adds the Jenkins apt repo (2026 signing key), installs Jenkins as a systemd service, installs plugins with the Jenkins plugin manager |
| `prometheus` | devops | Installs Prometheus (Ubuntu package), renders `prometheus.yml` and `alerts.yml` from Jinja2 templates |
| `grafana` | devops | Installs Grafana, provisions Prometheus as a data source, sets the admin password from Vault |
| `node_exporter` | devops, frontend, backend | Installs `prometheus-node-exporter`, metrics on port 9100 |
| `nginx` | frontend | Web root `/var/www/expense-frontend`, site `expense-frontend`, `location /api/` proxied to the backend private IP on port 5000 |
| `nodejs` | devops, backend | Node.js 22 from NodeSource; on the backend also creates `/opt/expense-backend` and the `expense-backend` systemd unit (`EnvironmentFile=.env`, `Restart=always`) |

**Service mode:** Jenkins, Prometheus, Grafana, node_exporter and the backend all run as **systemd** services (no Docker).

**Jenkins plugins installed** (`roles/jenkins/defaults/main.yml`, plugin manager 2.13.2): `git`, `workflow-aggregator`, `credentials-binding`, `ssh-agent`, `aws-credentials`, `pipeline-stage-view`, `github` (webhook trigger), `prometheus` (Jenkins metrics), plus their dependencies.

## Repository layout

```
expense-tracker-ansible/
├── ansible.cfg                  # inventory, remote_user, private key, roles_path
├── inventory/
│   └── hosts.ini                # groups: devops, frontend, backend, app_servers
├── group_vars/
│   ├── devops/
│   │   └── vault.yml            # Ansible Vault encrypted (Grafana admin password)
│   └── frontend.yml             # backend_private_ip for the Nginx /api/ proxy
├── roles/
│   ├── common/
│   ├── jenkins/
│   ├── prometheus/
│   │   └── templates/           # prometheus.yml.j2, alerts.yml.j2
│   ├── grafana/
│   ├── node_exporter/
│   ├── nginx/
│   └── nodejs/
├── dashboards/
│   └── node-exporter-full.json  # Grafana dashboard export (ID 1860)
├── site.yml                     # single top-level playbook
└── README.md
```

## Inventory and connectivity

`ansible.cfg` sets `inventory = inventory/hosts.ini`, `remote_user = ubuntu`, `private_key_file = ~/.ssh/expense-tracker-devops-key.pem`, `host_key_checking = False` and `roles_path = roles`, so no extra flags are needed on the command line.

| Group | Members | How Ansible connects |
|---|---|---|
| `devops` | DevOps EC2 (public IP) | Direct SSH with the `expense-tracker-devops-key` key |
| `frontend` | Frontend EC2 | Through the DevOps EC2 as a jump host (`ProxyCommand ssh -W`) |
| `backend` | Backend EC2 | Through the DevOps EC2 as a jump host |
| `app_servers` | `frontend` + `backend` (`:children`) | Used by the node_exporter play and the Prometheus template |

App servers only allow SSH from the DevOps security group, so the jump host is required and port 22 is never open to the internet.

IP addresses come from the Terraform outputs (`frontend_public_ip`, `backend_public_ip`, `backend_private_ip`) in the infra repo.

---

## Prerequisites

- Ansible core 2.17+ on the laptop
- DevOps EC2 created by the infra repo's `scripts/create-devops-ec2.sh`
- Frontend and backend EC2 created by Terraform (for the app server plays)
- The SSH private key in `~/.ssh/` and the Vault password

## Run

```bash
ansible all -m ping                       # check connectivity to all 3 servers
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --ask-vault-pass   # second run: changed=0
```

Edit the vault file (never commit it decrypted):

```bash
ansible-vault edit group_vars/devops/vault.yml
```

## Variables and secrets (names only)

| Name | Where | Purpose |
|---|---|---|
| `vault_grafana_admin_password` | `group_vars/devops/vault.yml` (Vault encrypted) | Replaces Grafana's default `admin/admin` |
| `backend_private_ip` | `group_vars/frontend.yml` | Target of the Nginx `/api/` proxy |

Backend database settings are **not** managed here: the backend Jenkins pipeline writes `/opt/expense-backend/.env` from Jenkins credentials at deploy time.

---

## Monitoring

**Prometheus scrape config** (`roles/prometheus/templates/prometheus.yml.j2`)

- Job for Prometheus itself on `localhost:9090`
- Job for node_exporter on the DevOps EC2 and, through a Jinja2 loop over `groups['app_servers']`, every app server on `ansible_host:9100`, each with a readable `instance` label. New servers in the inventory are scraped automatically on the next run.

**Alert rules** (`roles/prometheus/templates/alerts.yml.j2`)

| Alert | Condition |
|---|---|
| `InstanceDown` | A scrape target stops responding (`up == 0`) |
| `HighCPU` | CPU usage above 80% for 5 minutes |

**Grafana**

- Prometheus data source is provisioned by Ansible (no manual setup).
- Dashboard: Node Exporter Full (ID 1860) with CPU, memory, disk and network per server. Export committed at `dashboards/node-exporter-full.json`.

**Alert test (done)**

```bash
# on the frontend EC2
sudo systemctl stop prometheus-node-exporter    # target DOWN, InstanceDown FIRING
sudo systemctl start prometheus-node-exporter   # target UP, alert resolves
```

| Service | URL (admin IP only) |
|---|---|
| Jenkins | `http://<DEVOPS_PUBLIC_IP>:8080` |
| Prometheus | `http://<DEVOPS_PUBLIC_IP>:9090` |
| Grafana | `http://<DEVOPS_PUBLIC_IP>:3000` |

## Security notes

- Secrets are only in Ansible Vault; the vault password is never committed.
- No AWS keys on any server: the DevOps EC2 uses an IAM instance role.
- `.gitignore` excludes `*.pem`, `.vault_pass*` and `*.retry`.

## Related repositories

| Repo | Purpose |
|---|---|
| [expense-tracker-infra](https://github.com/mtalhaleo2002/expense-tracker-infra) | DevOps EC2 script, Terraform, Terraform pipeline, architecture |
| [expense-tracker-frontend](https://github.com/mtalhaleo2002/expense-tracker-frontend) | React (Vite) UI served by Nginx |
| [expense-tracker-backend](https://github.com/mtalhaleo2002/expense-tracker-backend) | Node.js + Express API with PostgreSQL |
