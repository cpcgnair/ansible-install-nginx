# Ansible - Install HashiCorp Vault

## Overview

This project contains Ansible playbooks to automate the installation and configuration of HashiCorp Vault on Linux servers.

The repository follows a modular directory structure using inventories, group variables, host variables, reusable task files, templates, and handlers, making it easy to extend and maintain.

---

## Features

- Automated package installation
- Configuration management
- Idempotent playbooks
- Environment-based inventory
- Group and host specific variables
- Jinja2 templates
- Handlers for service restart
- Easy to customize and extend

---

## Project Structure

```text
.
├── files/
├── filter_plugins/
├── handlers/
├── inventory/
│   ├── dev/
│   ├── stage/
│   └── prod/
├── tasks/
├── templates/
├── vars/
├── ansible.cfg
└── README.md
```

---

## Requirements

- Ansible 2.15+
- Python 3.x
- SSH access to target servers
- Linux target hosts
- Sudo privileges

---

## Inventory

Example inventory:

```yaml
all:
  children:
    webservers:
      hosts:
        server01:
          ansible_host: x.x.x.x
```

---

## Variables

### Group Variables

Located under:

```
inventory/<environment>/group_vars/
```

Used for variables shared across an entire group.

Example:

```yaml
nginx_port: 80
timezone: UTC
```

---

### Host Variables

Located under:

```
inventory/<environment>/host_vars/
```

Used for host-specific configuration.

Example:

```yaml
server_name: web01
```

---

### vars/

Located under:

```
vars/
```

Contains playbook or application-specific variables loaded explicitly using:

```yaml
vars_files:
  - vars/example.yml
```

---

## Running the Playbook

Example:

```bash
ansible-playbook \
-i inventory/dev/hosts.yml \
-u ubuntu \
main_install.yml
```

Run against a specific host:

```bash
ansible-playbook \
-i inventory/dev/hosts.yml \
--limit server01 \
-u ubuntu \
main_install.yml
```

Syntax check:

```bash
ansible-playbook main_install.yml --syntax-check
```

Dry run:

```bash
ansible-playbook main_install.yml --check
```

---

## Tags

Run only installation tasks

```bash
ansible-playbook main_install.yml --tags install
```

Run only configuration tasks

```bash
ansible-playbook main_install.yml --tags configure
```

Run only verification

```bash
ansible-playbook main_install.yml --tags verify
```

---

## Directory Description

| Directory | Description |
|------------|-------------|
| inventory | Environment-specific inventories |
| group_vars | Variables shared by host groups |
| host_vars | Variables for individual hosts |
| tasks | Reusable task files |
| templates | Jinja2 templates |
| handlers | Service restart/reload handlers |
| files | Static files copied to remote hosts |
| vars | Playbook-specific variables |
| filter_plugins | Custom Jinja filters |

---

## Best Practices

- Store reusable variables in `group_vars`
- Store server-specific variables in `host_vars`
- Keep playbooks small by importing task files
- Use templates for configuration files
- Validate configuration before restarting services
- Use handlers to restart services only when required
- Never hardcode secrets in playbooks

---

## Customization

Update the following files before running the playbook:

```
inventory/dev/hosts.yml
inventory/dev/group_vars/
inventory/dev/host_vars/
vars/
```

---

## Future Enhancements

- Ansible Roles
- Molecule testing
- Ansible Vault integration
- Dynamic Inventory
- GitHub Actions
- CI/CD Pipeline
- AWS provisioning
- Terraform integration

---

## License

This project is provided for learning and demonstration purposes.