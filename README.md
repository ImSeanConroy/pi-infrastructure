# Pi Infrastructure

A centralised configuration management project for automating the setup, configuration, maintenance, and management of Raspberry Pi devices using Ansible.

This project provides a consistent and repeatable way to manage multiple Raspberry Pis, reducing manual configuration and making it easier to deploy new devices, maintain existing systems, and recover from hardware failures.

Using Ansible playbooks devices can be configured remotely over SSH without requiring an agent to be installed on each Raspberry Pi.

## Features

- **Automated provisioning** – Configure newly installed Raspberry Pi devices.
- **Consistent configuration** – Maintain a standard configuration across all devices.
- **System updates** – Automate package updates and system maintenance.
- **Security hardening** – Manage SSH configuration, users, permissions, and firewall rules.
- **Docker management** – Install and configure Docker and Docker Compose.
- **Device-specific configuration** – Maintain individual settings for each Raspberry Pi.
- **Reusable playbooks** – Organise configuration into modular, reusable tasks.
- **Idempotent execution** – Safely run playbooks multiple times without unnecessary changes.
- **Infrastructure as Code** – Version-control infrastructure configuration using Git.

## Project Structure

The project is organised to separate inventory, shared configuration, device-specific variables, and playbooks.

```
Pi-Infrastructure/
├── ansible.cfg
├── inventory/
│   ├── hosts.yml
│   ├── group_vars/
│   │   └── all.yml
│   └── host_vars/
│       ├── pi-octoprint.yml
│       ├── pi-general-01.yml
│       └── pi-general-02.yml
├── playbooks/
│   ├── base.yml
│   ├── bootstrap.yml
│   ├── docker.yml
│   ├── maintenance.yml
│   ├── monitoring.yml
│   ├── ping.yml
│   ├── reboot.yml
│   ├── security.yml
│   ├── shutdown.yml
│   ├── site.yml
│   └── updates.yml
```

## Getting Started

### 1. Requirements

The following are required to use this project:

- Ansible installed on a management machine.
- One or more Raspberry Pi devices.
- Raspberry Pi OS or another supported Debian-based Linux distribution.
- SSH access to each Raspberry Pi.
- Sudo privileges on managed devices.
- Network connectivity between the Ansible controller and Raspberry Pis.

Ansible does not need to be installed on the Raspberry Pis themselves.

### 2. Clone the Repository

Clone the project to your Ansible management machine.

```bash
git clone https://github.com/ImSeanConroy/raspberry-pi-ansible.git
cd raspberry-pi-ansible
```

### 3. Configure the Inventory

Edit `inventory/hosts.ini` and add your Raspberry Pi devices.

Each device should have a hostname, IP address, and SSH username.

Devices can also be assigned to groups to target specific types of Raspberry Pi. For example, a device can belong to both a general-purpose group and a Docker hosts group.

### 4. Configure Device Variables

Use `inventory/group_vars/all.yml` for settings shared across all devices, such as:
- Timezone.
- Common packages.
- Shared security settings.
- Default firewall configuration.

Use `inventory/host_vars/` for device-specific settings, such as:
- Device description and role.
- Application configuration.
- Device-specific firewall ports.
- Service-specific settings.

This keeps shared configuration separate from individual device configuration.

### 4. Configure SSH Access

Ensure SSH access is configured for each Raspberry Pi.

SSH key authentication is recommended.

Test connectivity from the project root:

```bash
ansible all -m ping
```

### 5. Configure Ansible Vault

Sensitive information, such as individual Raspberry Pi sudo passwords, should be stored using Ansible Vault.

Encrypt host variable files containing sensitive information:
```bash
ansible-vault encrypt inventory/host_vars/pi-general-02.yml
```
Repeat for other devices as required.

Update the `.vault-password` file with your Ansible Vault password.

To edit an encrypted file:
```bash
ansible-vault edit inventory/host_vars/pi-general-02.yml
```

When running playbooks that require encrypted variables, provide the Vault password:
```bash
ansible-playbook playbooks/site.yml --vault-password-file .vault-password
```

### 6. Run the Playbooks

Run the main playbook to configure your Raspberry Pis.

```bash
ansible-playbook playbooks/site.yml --vault-password-file .vault-password
```

Individual playbooks can also be executed independently when required.

## Playbooks

The project uses modular playbooks to separate different areas of system management.

| Playbook | Description |
|---|---|
| `base.yml` | Installs common packages and configures system settings. |
| `bootstrap.yml` | Initial configuration of new Raspberry Pi devices. |
| `docker.yml` | Installs and configures Docker. |
| `maintenance.yml` | Performs routine system maintenance. |
| `monitoring.yml` | Configures system monitoring tools. |
| `ping.yml` | Checks connectivity to Raspberry Pi devices. |
| `reboot.yml` | Performs controlled system reboots. |
| `security.yml` | Applies security-related configuration. |
| `shutdown.yml` | Performs controlled system shutdowns. |
| `site.yml` | Main playbook that orchestrates system configuration. |
| `updates.yml` | Updates installed packages and performs system maintenance. |

## Configuration Management

Configuration is maintained as code using Ansible YAML playbooks and reusable roles.

This provides several benefits:

- Changes can be tracked through Git.
- Configurations can be reviewed before deployment.
- Devices can be rebuilt consistently.
- Common configuration can be shared across devices.* 
- Device-specific settings can be maintained independently.
- Infrastructure changes can be rolled back when necessary.

Sensitive information such as passwords, API tokens, and other credentials should be encrypted using Ansible Vault.

Never commit plaintext secrets, private SSH keys, or Vault password files to the repository.

## Credential Management

Ansible Vault should be used to encrypt sensitive information, including:

- Sudo passwords.
- API tokens.
- Service credentials.
- Other sensitive configuration.

A local `.env` file may be used for local environment variables, such as the Vault password, but it should never be committed to the repository.

Ensure the following are included in .gitignore:
```bash
.env
.vault-password
.vault_pass
```

Never commit plaintext secrets, private SSH keys, or Vault password files to the repository.

## Running Individual Tasks

Run a specific playbook when you only need to perform a particular operation.

For example, to update all Raspberry Pis:

```bash
ansible-playbook playbooks/updates.yml --vault-password-file .vault-password
```

To install Docker:

```bash
ansible-playbook playbooks/docker.yml --vault-password-file .vault-password
```

To check connectivity:

```bash
ansible all -m ping --vault-password-file .vault-password
```

List all inventory hosts:
```bash
ansible-inventory --list
```

Display variables for a specific device:
```bash
ansible-inventory --host pi-general-02
```

List available hosts and groups:
```bash
ansible-inventory --graph
```

For a preview of changes before applying them, use Ansible's check mode:

```bash
ansible-playbook playbooks/site.yml --check --vault-password-file .vault-password
```

## Contributing

Contributions are welcome. Please open an issue or submit a pull request for any enhancements or bug fixes.

## License

This project is Distributed under the MIT License - see the [LICENSE](LICENSE) file for information.

## Support

If you are having problems, please let me know by [raising a new issue](https://github.com/ImSeanConroy/raspberry-pi-ansible/issues/new/choose).

