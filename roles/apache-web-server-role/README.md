# Apache Web Server Ansible Role

A comprehensive Ansible role for managing Apache HTTP Server across Ubuntu and RHEL-based distributions (AlmaLinux, Rocky Linux).

## Features

- **Multi-OS Support**: Works with Ubuntu and RHEL-based distributions
- **Idempotent Operations**: Safe to run multiple times
- **Comprehensive Error Handling**: Block/rescue/always patterns
- **Detailed Debugging**: Optional verbose output
- **Flexible Operations**: Install, update, remove, and verify
- **Tag-based Execution**: Run specific operations using tags

## Requirements

- Ansible >= 2.9
- Target systems: Ubuntu 20.04+, AlmaLinux 8+, Rocky Linux 8+
- Privileges: root or sudo access

## Role Variables

### Default Variables (`defaults/main.yml`)

```yaml
# Desired state of Apache (present, absent, latest)
apache_state: present

# Service management
apache_enabled: true
apache_started: true

# Apache configuration
apache_listen_port: 80
apache_listen_port_ssl: 443

# Package management
apache_package_state: present  # present, latest, absent

# Firewall configuration
apache_configure_firewall: false

# Debug output
apache_debug: true
```

## Dependencies

None

## Example Playbook

### Basic Installation

```yaml
- hosts: webservers
  roles:
    - role: apache-web-server-role
```

### Install with Custom Variables

```yaml
- hosts: webservers
  roles:
    - role: apache-web-server-role
      vars:
        apache_state: latest
        apache_enabled: true
        apache_configure_firewall: true
```

### Update Apache

```yaml
- hosts: webservers
  roles:
    - role: apache-web-server-role
      vars:
        apache_state: latest
  tags:
    - update
```

### Remove Apache

```yaml
- hosts: webservers
  roles:
    - role: apache-web-server-role
      vars:
        apache_state: absent
  tags:
    - remove
```

### Verify Installation

```yaml
- hosts: webservers
  roles:
    - role: apache-web-server-role
  tags:
    - verify
```

## Tags

The role supports the following tags:

- `install` - Run installation tasks only
- `update` - Run update tasks only
- `remove` - Run removal tasks only
- `verify` / `info` - Run verification tasks only
- `apache` - Run all Apache-related tasks
- `setup` - Initial setup tasks
- `maintenance` - Maintenance operations
- `cleanup` - Cleanup operations
- `firewall` - Firewall configuration tasks

### Tag Usage Examples

```bash
# Install only
ansible-playbook playbook.yml --tags install

# Verify only
ansible-playbook playbook.yml --tags verify

# Update and verify
ansible-playbook playbook.yml --tags update,verify

# Everything except firewall
ansible-playbook playbook.yml --skip-tags firewall
```

## Supported Operating Systems

- Ubuntu 20.04, 22.04, 24.04
- AlmaLinux 8, 9
- Rocky Linux 8, 9
- Other Debian-based and RHEL-based distributions (may work but not extensively tested)

## Idempotency

All tasks are idempotent and can be safely run multiple times. The role will:
- Only make changes when necessary
- Report `changed` status accurately
- Maintain desired state across runs

## Error Handling

Each major task includes:
- **Block**: Main task execution
- **Rescue**: Error handling and recovery
- **Always**: Cleanup and final status

## Testing

```bash
# Test installation on Ubuntu
ansible-playbook tests/test.yml -i tests/inventory --limit ubuntu

# Test installation on Rocky Linux
ansible-playbook tests/test.yml -i tests/inventory --limit rocky

# Check mode (dry run)
ansible-playbook tests/test.yml -i tests/inventory --check

# Verify idempotency
ansible-playbook tests/test.yml -i tests/inventory
ansible-playbook tests/test.yml -i tests/inventory  # Should show no changes
```

## License

MIT

## Author Information

Created for CDN automation project