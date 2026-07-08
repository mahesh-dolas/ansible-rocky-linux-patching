# Multi-OS System Patching Ansible Playbook

A comprehensive Ansible playbook for patching multiple operating systems including Rocky Linux, CentOS, RHEL, Debian, and Ubuntu with pre-flight checks, configurable update policies, and post-patching verification.

## Overview

This playbook provides a robust, unified solution for managing system patches across diverse Linux distributions. It includes:

- **Multi-OS Support:** Rocky Linux, CentOS, RHEL, Debian, and Ubuntu
- **Pre-patching validation:** System information gathering, configuration backups, and service discovery
- **Flexible patching modes:** Security updates only or full system updates
- **Intelligent reboot handling:** Automatic detection and configurable reboot policies
- **Post-patching verification:** System health checks and status reporting
- **Error handling:** Rescue blocks to handle failures gracefully
- **OS-specific optimizations:** Leverages native package managers (DNF, APT)

## Supported Operating Systems

### RedHat Family
- Rocky Linux 8.x and 9.x
- CentOS 8.x and 9.x (Stream)
- RHEL 8.x and 9.x

### Debian Family
- Debian 10 (Buster), 11 (Bullseye), 12 (Bookworm)
- Ubuntu 18.04 LTS, 20.04 LTS, 22.04 LTS, 24.04 LTS

## Prerequisites

### Control Node Requirements
- Ansible 2.9 or higher
- SSH access to target systems
- Appropriate SSH keys or credentials configured

### Target Node Requirements
- Supported Linux distribution (see above)
- `sudo` access for the Ansible user
- Python 3.x installed
- Package manager (DNF for RedHat, APT for Debian)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/mahesh-dolas/ansible-rocky-linux-patching.git
cd ansible-rocky-linux-patching
```

2. Create an inventory file with mixed OS groups:
```bash
cp inventory-multi-os.ini inventory.ini
```

3. Update the inventory with your actual hostnames/IPs and credentials:
```ini
[rocky_servers]
server1.example.com

[ubuntu_servers]
server2.example.com

[debian_servers]
server3.example.com

[all_servers:children]
rocky_servers
ubuntu_servers
debian_servers

[all_servers:vars]
ansible_user=ansible
ansible_python_interpreter=/usr/bin/python3
```

## Usage

### Basic Usage - Patch All Systems
Run the playbook with default settings (security updates only, no reboot):
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini
```

### Patch Specific OS Groups

**Patch only Rocky Linux servers:**
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini -l rocky_servers
```

**Patch only Ubuntu servers:**
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini -l ubuntu_servers
```

**Patch only Debian servers:**
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini -l debian_servers
```

### Full System Updates (All Packages)
Override the security-only mode to apply all available updates:
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -e "security_only=false"
```

### Allow Automatic Reboot
Enable automatic system reboot if kernel updates are detected:
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -e "reboot_allowed=true"
```

### Combine Options
Apply all updates with automatic reboot on Rocky Linux servers:
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -l rocky_servers \
  -e "security_only=false reboot_allowed=true"
```

### Dry Run Mode
Test patching without making changes:
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -e "dry_run=true" --check
```

### Run Specific Tasks

**Execute only pre-flight checks:**
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini --tags pre_checks
```

**Execute only patching tasks:**
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini --tags patch
```

**Execute only post-patching verification:**
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini --tags post_checks
```

## Playbook Variables

### Global Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `patch_reboot_allowed` | `false` | Allow automatic system reboot if required |
| `patch_security_only` | `true` | Apply only security updates (false for all updates) |
| `patch_dry_run` | `false` | Run in check/dry-run mode without applying changes |
| `reboot_connect_timeout` | `30` | Timeout for reconnecting after reboot (seconds) |
| `reboot_timeout` | `900` | Maximum reboot timeout (seconds) |
| `reboot_pre_delay` | `60` | Delay before reboot (seconds) |
| `reboot_post_delay` | `60` | Delay after reboot before resuming (seconds) |

### OS-Specific Variables

OS-specific variables are loaded from:
- `vars/redhat.yml` - For RedHat family systems
- `vars/debian.yml` - For Debian family systems

## Playbook Structure

### Pre-Tasks
1. **Validate OS compatibility** - Ensures supported OS
2. **Load OS-specific variables** - Imports appropriate configuration
3. **Set package manager** - Configures package manager for the OS
4. **Create logging directory** - Sets up logging infrastructure
5. **Gather package facts** - Collects current package information
6. **Get kernel version** - Detects current kernel
7. **Get available updates** - Checks for pending updates
8. **Display pre-patch information** - Shows system details before patching
9. **Create backup** - Backs up critical configuration files
10. **Check running services** - Identifies affected services
11. **Check system resources** - Verifies available resources
12. **Verify repository connectivity** - Tests package manager connectivity

### Main Tasks
1. **Apply security updates** - Installs security patches (RedHat/Debian)
2. **Apply all updates** - Installs all available updates (RedHat/Debian)
3. **Generate update summary** - Reports what was updated
4. **Check reboot requirement** - Detects if reboot is needed
5. **Handle system reboot** - Manages reboot if allowed and required

### Post-Tasks
1. **Wait for connectivity** - Ensures system is accessible after reboot
2. **Verify system integrity** - Checks system health
3. **Check systemd status** - Verifies system is running
4. **Check package manager** - Ensures package manager is healthy
5. **Check failed services** - Identifies any failed services
6. **Restart critical services** - Restarts affected services if needed
7. **Generate post-patch report** - Creates comprehensive report
8. **Verify success** - Asserts all checks passed

## Tags

Use tags to run specific portions of the playbook:

```bash
# Available tags: pre_checks, patch, post_checks, backup, services, logging

# Run only pre-checks
ansible-playbook multi-os-patching.yml -i inventory.ini --tags pre_checks

# Run patching tasks only
ansible-playbook multi-os-patching.yml -i inventory.ini --tags patch

# Skip post-checks
ansible-playbook multi-os-patching.yml -i inventory.ini --skip-tags post_checks

# Run backup tasks
ansible-playbook multi-os-patching.yml -i inventory.ini --tags backup
```

## Reboot Behavior

### When `patch_reboot_allowed: false` (Default)
- System will **not reboot** automatically
- If kernel updates are detected, a warning message is displayed
- Manual intervention required for reboot

### When `patch_reboot_allowed: true`
- If kernel updates are detected, system will **automatically reboot**
- 60-second pre-reboot delay
- 60-second post-reboot delay before resuming
- Connection verified after reboot completion

## Output & Logging

The playbook provides detailed output including:
- Pre-patch system information
- List of running services that may need restart
- Number of packages updated
- Reboot requirement status
- Post-patching system health checks
- Final comprehensive patching report

### Log Files
Logs are written to: `/var/log/ansible-patching/patching-TIMESTAMP.log`

## Error Handling

The playbook includes comprehensive error handling:

- **OS validation:** Ensures only supported operating systems are targeted
- **Skip broken packages:** DNF skips broken packages on RedHat
- **Service discovery:** Gracefully handles systems with no matching services
- **Post-patch verification:** Rescue block catches and reports verification failures
- **Conditional reboot:** Safe handling when reboot is required but not allowed
- **Repository connectivity:** Tests package manager before patching

## Security Considerations

1. **Backup creation:** Configuration files are automatically backed up before patching
2. **Limited scope:** Only patches packages, does not modify system configuration
3. **Non-destructive:** Security updates are stable and well-tested
4. **Service awareness:** Identifies running services that may be affected
5. **Audit trail:** Detailed output for compliance and auditing
6. **OS validation:** Only supports approved operating systems

## Troubleshooting

### Issue: "This playbook supports RedHat...Debian only"
**Solution:** Ensure target system is one of the supported operating systems. Check with `ansible -i inventory.ini all -m debug -a "var=ansible_os_family"`

### Issue: "Authentication failed"
**Solution:** Verify SSH key is installed on target system and `ansible_user` has sudo access without password prompt.

### Issue: "Package manager not found"
**Solution:** Ensure the system has DNF (RedHat) or APT (Debian) installed. Check with `which dnf` or `which apt-get`.

### Issue: "Reboot required but not allowed"
**Solution:** Either set `patch_reboot_allowed=true` or manually reboot after patching.

### Issue: "Failed to gather package facts"
**Solution:** Ensure target system has Python 3 installed and `ansible_python_interpreter=/usr/bin/python3` is set in inventory.

### Issue: "Post-patch verification detected issues"
**Solution:** Review the log file at `/var/log/ansible-patching/patching-TIMESTAMP.log` for details.

## Maintenance Window Planning

Recommended practices:

1. **Test first:** Run on a test/staging system before production
2. **Schedule during maintenance windows:** Plan patching during low-usage periods
3. **Monitor services:** Have monitoring ready to detect service issues post-patch
4. **Document changes:** Keep records of when systems were patched
5. **Incremental rollout:** Patch systems in batches to catch issues early
6. **OS-specific testing:** Test on each OS type separately before rolling out

## Examples

### Example 1: Security Updates Only (No Reboot)
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini
```

### Example 2: Full Patching with Automatic Reboot on All Systems
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -e "security_only=false reboot_allowed=true"
```

### Example 3: Patch Only Ubuntu Systems
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -l ubuntu_servers
```

### Example 4: Patch Only Rocky Linux with Reboot
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -l rocky_servers \
  -e "reboot_allowed=true"
```

### Example 5: Dry Run to See What Would Change
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -e "dry_run=true" --check
```

### Example 6: Patch Single Host
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  -l server1.example.com
```

### Example 7: Pre-checks and Verification Only
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini \
  --tags pre_checks,post_checks --skip-tags patch
```

### Example 8: Verbose Output for Debugging
```bash
ansible-playbook multi-os-patching.yml -i inventory.ini -vvv
```

## Comparing Rocky Linux vs Multi-OS Playbooks

### When to use `rocky-linux-patching.yml`
- Patching only Rocky Linux systems
- Leveraging Rocky-specific features (DNF repositories)
- Single OS environment

### When to use `multi-os-patching.yml`
- Mixed OS environments
- Standardized patching across teams
- Supporting multiple Linux distributions
- Simplified inventory management for diverse infrastructure

## Contributing

To contribute improvements:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Future Enhancements

- Support for SUSE/openSUSE
- Nagios/Prometheus integration for monitoring
- Slack/Email notifications
- Scheduled patching with cron integration
- Patch rollback capabilities
- Enhanced reporting and dashboards

## License

This project is open source and available under the MIT License.

## Support

For issues or questions:
- Open an issue on the GitHub repository
- Check Rocky Linux documentation: https://docs.rockylinux.org
- Check Debian documentation: https://www.debian.org/doc/
- Check Ubuntu documentation: https://ubuntu.com/server/docs
- Consult Ansible documentation: https://docs.ansible.com

## Version History

### v2.0.0 (2026-07-08)
- **NEW:** Multi-OS support for Debian and Ubuntu
- **NEW:** OS-specific variable files for modular configuration
- **NEW:** Unified playbook for mixed environments
- **IMPROVED:** Conditional logic for OS-specific package managers
- **IMPROVED:** Enhanced documentation for multi-OS usage
- Added example inventory with mixed OS groups

### v1.0.0 (2026-07-08)
- Initial Rocky Linux only release
- Pre-patching checks and backups
- Security and full patching modes
- Configurable reboot handling
- Post-patching verification
- Comprehensive error handling

---

**Last Updated:** 2026-07-08  
**Maintainer:** mahesh-dolas
