# Setup NetBox with Docker & Ansible

Automated deployment of [NetBox](https://github.com/netbox-community/netbox-docker) using Docker Compose and Ansible.

This project provides an Ansible role that installs Docker and the Compose plugin,
generates the configuration and env files, and brings up the NetBox services.
Two database modes are supported: **PostgreSQL inside Compose** or an **external PostgreSQL**.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Project Structure](#project-structure)
- [Configuration (Variables)](#configuration-variables)
- [Quick Start](#quick-start)
- [Managing Secrets with Ansible Vault](#managing-secrets-with-ansible-vault)
- [Running the Playbook](#running-the-playbook)
- [Accessing NetBox](#accessing-netbox)
- [Day-to-Day Operations](#day-to-day-operations)
- [Troubleshooting](#troubleshooting)

---

## Features

- Automatic installation of Docker CE and the `docker compose` plugin on **Debian/Ubuntu** and **RedHat/CentOS/Rocky**
- Two database modes:
  - `compose`: a PostgreSQL container inside the same Compose stack
  - `external`: connect to an existing external PostgreSQL server
- Automatic generation of the `env/` files and `docker-compose.yaml` from templates
- Separate Redis and Redis-cache services with password authentication
- Background worker support (rqworker)
- Validation of values and secrets before deployment

---

## Architecture

Services managed by Compose:

| Service          | Role                                                  |
| ---------------- | ----------------------------------------------------- |
| `netbox`         | Main NetBox application (web)                          |
| `netbox-worker`  | Background job processing (rqworker)                   |
| `postgres`       | PostgreSQL database (only in `compose` mode)           |
| `redis`          | Task queue                                             |
| `redis-cache`    | Caching                                                |

---

## Requirements

**On the control node:**

- Ansible 2.12 or newer
- SSH access to the target host(s)
- Required collections (usually bundled with Ansible):
  - `ansible.builtin`
  - `community.docker` (if extending the role)

**On the target host:**

- A Debian/Ubuntu or RedHat/CentOS/Rocky distribution
- `sudo` (root) access — the playbook runs with `become: true`
- `python3` available

---

## Project Structure

```
.
├── site.yml                      # Main playbook
├── README.md
└── roles/
    └── netbox/
        ├── defaults/main.yml     # Default variable values
        ├── vars/main.yml         # Computed variables (db host/port)
        ├── handlers/main.yml     # Restart handler
        ├── tasks/
        │   ├── main.yml          # Entry point + validation
        │   ├── prerequisites.yml # Install Docker and Compose
        │   ├── files.yml         # Create directories and env files
        │   ├── compose.yml       # Generate docker-compose.yaml
        │   └── deploy.yml        # Run docker compose up
        └── templates/
            ├── docker-compose.yaml.j2
            ├── netbox.env.j2
            ├── postgres.env.j2
            └── redis.env.j2
```

---

## Configuration (Variables)

Default values are defined in `roles/netbox/defaults/main.yml` and can be overridden
in `group_vars/`, `host_vars/`, or the inventory.

| Variable                      | Default                          | Description                                                |
| ----------------------------- | -------------------------------- | ---------------------------------------------------------- |
| `netbox_project_dir`          | `/opt/netbox-docker`             | Project installation path on the host                      |
| `netbox_image`                | `netboxcommunity/netbox:latest`  | NetBox image                                               |
| `netbox_http_port`            | `9000`                           | HTTP port published on the host                            |
| `postgres_mode`               | `compose`                        | Database mode: `compose` or `external`                     |
| `postgres_image`              | `postgres:15-alpine`             | PostgreSQL image (only in `compose` mode)                  |
| `db_name`                     | `netbox`                         | Database name                                              |
| `db_user`                     | `netbox`                         | Database user                                              |
| `db_password`                 | `""`                             | **Database password (must be set)**                        |
| `db_wait_timeout`             | `30`                             | Timeout to wait for the DB to become ready                 |
| `external_db_host`            | `127.0.0.1`                      | External DB address (only in `external` mode)              |
| `external_db_port`            | `5432`                           | External DB port (only in `external` mode)                 |
| `redis_image`                 | `redis:7-alpine`                 | Redis image                                                |
| `redis_password`              | `""`                             | **Redis password (must be set)**                           |
| `netbox_allowed_hosts`        | `*`                              | `ALLOWED_HOSTS` value in NetBox                            |
| `netbox_secret_key`           | `""`                             | **NetBox secret key (at least 50 characters)**             |
| `netbox_superuser_api_token`  | `""`                             | API token for the superuser (optional)                     |

> ⚠️ The `db_password`, `redis_password`, and `netbox_secret_key` values are **required**;
> the playbook validates them before deployment. These should be supplied via
> **Ansible Vault**, not as plain text in files.

---

## Quick Start

### 1. Define the inventory

Create an `inventory.ini` file:

```ini
[netbox]
netbox-host ansible_host=192.168.1.10 ansible_user=ubuntu
```

### 2. Set the variables

Create a `group_vars/netbox.yml` file and set at least the secrets
(preferably encrypted with Vault — see the next section):

```yaml
postgres_mode: compose
netbox_http_port: 9000

db_password: "{{ vault_db_password }}"
redis_password: "{{ vault_redis_password }}"
netbox_secret_key: "{{ vault_netbox_secret_key }}"
```

---

## Managing Secrets with Ansible Vault

Create an encrypted file for the secrets:

```bash
ansible-vault create group_vars/netbox_vault.yml
```

Example content:

```yaml
vault_db_password: "a-strong-db-password"
vault_redis_password: "a-strong-redis-password"
# Secret key must be at least 50 characters — you can generate one with the command below
vault_netbox_secret_key: "................................................................"
```

Generate a secure secret key:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(50))'
```

---

## Running the Playbook

Run the playbook against hosts in the `netbox` group:

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```

Dry-run to preview changes without applying them:

```bash
ansible-playbook -i inventory.ini site.yml --ask-vault-pass --check --diff
```

Steps performed by the playbook:

1. Validate `postgres_mode` and the secrets
2. Install Docker and the Compose plugin
3. Create the project directory and generate the `env/` files
4. Generate `docker-compose.yaml`
5. Run `docker compose up -d` and show the service status

---

## Accessing NetBox

After the playbook completes successfully, NetBox is available on the configured port:

```
http://<host-address>:9000
```

> To create a superuser, run the following from inside the container:
>
> ```bash
> docker compose exec netbox /opt/netbox/netbox/manage.py createsuperuser
> ```

---

## Day-to-Day Operations

All commands below should be run from the project directory (`netbox_project_dir`, default `/opt/netbox-docker`):

```bash
cd /opt/netbox-docker

# View service status
docker compose ps

# View logs
docker compose logs -f netbox

# Stop services
docker compose down

# Restart services
docker compose up -d
```

---

## Troubleshooting

**Validation error about secrets**
Make sure `db_password` and `redis_password` are set, and that `netbox_secret_key`
is at least 50 characters long.

**The NetBox container does not start and keeps waiting for other services**
Check that the `postgres`, `redis`, and `redis-cache` services are healthy:

```bash
docker compose ps
docker compose logs postgres
```

**External database mode**
If `postgres_mode: external`, ensure the target host has network access to
`external_db_host` on port `external_db_port`, and that the user/database already exist.

---