# Rocky Linux Patching Ansible Playbook

A comprehensive Ansible playbook for patching Rocky Linux systems with pre-flight checks, configurable update policies, and post-patching verification.

## Overview

This playbook provides a robust solution for managing system patches on Rocky Linux servers (8.x and 9.x). It includes:

- **Pre-patching validation:** System information gathering, configuration backups, and service discovery
- **Flexible patching modes:** Security updates only or full system updates
- **Intelligent reboot handling:** Automatic detection and configurable reboot policies
- **Post-patching verification:** System health checks and status reporting
- **Error handling:** Rescue blocks to handle failures gracefully

## Prerequisites

### Control Node Requirements
- Ansible 2.9 or higher
- SSH access to target Rocky Linux systems
- Appropriate SSH keys or credentials configured

### Target Node Requirements
- Rocky Linux 8.x or 9.x
- `sudo` access for the Ansible user
- DNF package manager (default on Rocky Linux 8+)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/mahesh-dolas/ansible-rocky-linux-patching.git
cd ansible-rocky-linux-patching
```

2. Create an inventory file (if you don't have one):
```ini
[rocky_servers]
server1.example.com
server2.example.com
server3.example.com

[rocky_servers:vars]
ansible_user=ansible
ansible_python_interpreter=/usr/bin/python3
```

## Usage

### Basic Usage
Run the playbook with default settings (security updates only, no reboot):
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini
```

### Full System Updates (All Packages)
Override the security-only mode to apply all available updates:
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini \
  -e "patch_security_only=false"
```

### Allow Automatic Reboot
Enable automatic system reboot if kernel updates are detected:
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini \
  -e "patch_reboot_allowed=true"
```

### Combine Options
Apply all updates and allow automatic reboot:
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini \
  -e "patch_security_only=false" \
  -e "patch_reboot_allowed=true"
```

### Run Specific Tasks
Execute only pre-flight checks:
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini --tags pre_checks
```

Execute only post-patching verification:
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini --tags post_checks
```

## Playbook Variables

### Configurable Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `patch_reboot_allowed` | `false` | Allow automatic system reboot if required |
| `patch_security_only` | `true` | Apply only security updates (false for all updates) |
| `package_manager` | `dnf` | Package manager to use (dnf for Rocky Linux) |

### Modify in Playbook
Edit the `vars` section in `rocky-linux-patching.yml`:
```yaml
vars:
  patch_reboot_allowed: false
  patch_security_only: true
  package_manager: dnf
```

## Playbook Structure

### Pre-Tasks
1. **Gather package facts** - Collects current package information
2. **Display system information** - Shows OS version, kernel, and package count
3. **Create backup of dnf configuration** - Backs up `/etc/dnf/dnf.conf`
4. **Check running services** - Identifies services that may require restart
5. **Display running services** - Lists detected services

### Main Tasks
1. **Update package manager cache** - Refreshes DNF cache
2. **Apply security updates** - Installs security patches (if `patch_security_only=true`)
3. **Apply all available updates** - Installs all updates (if `patch_security_only=false`)
4. **Check if reboot is required** - Detects kernel updates
5. **Display update summary** - Shows patching results
6. **Handle system reboot** - Manages reboot if allowed and required

### Post-Tasks
1. **Check systemd status** - Verifies system health after patching
2. **Display systemd status** - Reports systemd state
3. **Check package manager health** - Ensures DNF is functioning
4. **Display final status** - Provides comprehensive patching report

## Tags

Use tags to run specific portions of the playbook:

```bash
# Available tags: pre_checks, patch, post_checks, reboot_required

# Run only pre-checks
ansible-playbook rocky-linux-patching.yml -i inventory.ini --tags pre_checks

# Run patching tasks only
ansible-playbook rocky-linux-patching.yml -i inventory.ini --tags patch

# Skip post-checks
ansible-playbook rocky-linux-patching.yml -i inventory.ini --skip-tags post_checks

# Only run if reboot is required (will fail if not needed)
ansible-playbook rocky-linux-patching.yml -i inventory.ini --tags reboot_required
```

## Reboot Behavior

### When `patch_reboot_allowed: false` (Default)
- System will **not reboot** automatically
- If kernel updates are detected, a failure message is displayed
- Manual intervention required for reboot

### When `patch_reboot_allowed: true`
- If kernel updates are detected, system will **automatically reboot**
- 30-second post-reboot delay before resuming
- Connection verified after reboot completion

## Output & Logging

The playbook provides detailed output including:
- System information before patching
- List of running services that may need restart
- Number of packages updated
- Reboot requirement status
- Post-patching system health checks
- Final comprehensive patching report

### Checking Logs
Ansible execution logs are typically found in:
```bash
# Default Ansible log location (if configured)
$HOME/.ansible/log

# Or redirect output to file
ansible-playbook rocky-linux-patching.yml -i inventory.ini > patching.log 2>&1
```

## Error Handling

The playbook includes comprehensive error handling:

- **Skip broken packages:** DNF is configured to skip broken packages and continue
- **Service discovery:** Gracefully handles systems with no matching services
- **Post-patch verification:** Rescue block catches and reports verification failures
- **Conditional reboot:** Safe handling when reboot is required but not allowed

## Security Considerations

1. **Backup creation:** DNF configuration is automatically backed up before patching
2. **Limited scope:** Only patches packages, does not modify system configuration
3. **Non-destructive:** Security updates are stable and well-tested
4. **Service awareness:** Identifies running services that may be affected
5. **Audit trail:** Detailed output for compliance and auditing

## Troubleshooting

### Issue: "Authentication failed"
**Solution:** Verify SSH key is installed on target system and `ansible_user` has sudo access without password prompt.

### Issue: "DNF command not found"
**Solution:** Ensure Python interpreter is correctly set: `ansible_python_interpreter=/usr/bin/python3`

### Issue: "Reboot required but not allowed"
**Solution:** Either set `patch_reboot_allowed=true` or manually reboot after patching.

### Issue: "Failed to gather package facts"
**Solution:** Ensure target system has `dnf` installed and is running Rocky Linux 8+.

## Maintenance Window Planning

Recommended practices:

1. **Test first:** Run on a test/staging system before production
2. **Schedule during maintenance windows:** Plan patching during low-usage periods
3. **Monitor services:** Have monitoring ready to detect service issues post-patch
4. **Document changes:** Keep records of when systems were patched
5. **Incremental rollout:** Patch systems in batches to catch issues early

## Contributing

To contribute improvements:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For issues or questions:
- Open an issue on the GitHub repository
- Check Rocky Linux documentation: https://docs.rockylinux.org
- Consult Ansible documentation: https://docs.ansible.com

## Version History

### v1.0.0 (2026-07-08)
- Initial release
- Pre-patching checks and backups
- Security and full patching modes
- Configurable reboot handling
- Post-patching verification
- Comprehensive error handling

## Examples

### Example 1: Security Updates Only (No Reboot)
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini
```

### Example 2: Full Patching with Automatic Reboot
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini \
  -e "patch_security_only=false patch_reboot_allowed=true"
```

### Example 3: Patch Single Host
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini \
  -l server1.example.com
```

### Example 4: Dry Run (Check Mode)
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini --check
```

### Example 5: Verbose Output
```bash
ansible-playbook rocky-linux-patching.yml -i inventory.ini -vvv
```

---

**Last Updated:** 2026-07-08  
**Maintainer:** mahesh-dolas
