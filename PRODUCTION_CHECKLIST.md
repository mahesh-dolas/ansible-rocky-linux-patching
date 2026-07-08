# Production Deployment Checklist

Use this checklist to ensure proper production readiness before deploying the Rocky Linux patching playbook.

## Pre-Deployment (1-2 weeks before)

### Infrastructure Preparation
- [ ] Review all target Rocky Linux 8.x/9.x servers
- [ ] Verify current OS versions match requirements
- [ ] Identify critical vs. non-critical servers
- [ ] Document server dependencies and relationships
- [ ] Create server groups in inventory (prod, staging, dev)

### Access & Credentials
- [ ] Create dedicated `ansible` user on all target servers
- [ ] Generate SSH key pair for Ansible access
- [ ] Distribute public key to all target servers
- [ ] Configure passwordless sudo for `ansible` user:
  ```bash
  echo "ansible ALL=(ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers.d/ansible
  ```
- [ ] Verify SSH connectivity: `ansible -i inventory.ini rocky_servers -m ping`
- [ ] Verify sudo access: `ansible -i inventory.ini rocky_servers -m raw -a "sudo -n true"`

### Playbook Preparation
- [ ] Clone/download playbook repository
- [ ] Review playbook code for your environment
- [ ] Customize backup directory paths if needed
- [ ] Adjust backup retention period for your policy
- [ ] Customize reboot timeout values if needed
- [ ] Configure serial batch sizes for your infrastructure

### Testing Strategy
- [ ] Identify 1-2 non-critical test servers
- [ ] Prepare development environment for dry-runs
- [ ] Set up test inventory separate from production
- [ ] Document expected behaviors and outcomes

## One Week Before Production Deployment

### Testing Execution
- [ ] **Test 1: Dry Run on Development**
  ```bash
  ansible-playbook rocky-linux-patching.yml -i inventory.dev.ini --check
  ```
  Verify all pre-checks pass without errors.

- [ ] **Test 2: Actual Run on Non-Critical Server**
  ```bash
  ansible-playbook rocky-linux-patching.yml -i inventory.ini \
    -l test-server1 \
    -e "patch_security_only=true" \
    -e "patch_reboot_allowed=false"
  ```
  Verify patches apply, services remain operational.

- [ ] **Test 3: Reboot Handling (if applicable)**
  ```bash
  ansible-playbook rocky-linux-patching.yml -i inventory.ini \
    -l test-server1 \
    -e "patch_reboot_allowed=true"
  ```
  Verify reboot process, connection restoration, post-checks pass.

- [ ] **Test 4: Full Cycle (All Updates + Reboot)**
  ```bash
  ansible-playbook rocky-linux-patching.yml -i inventory.ini \
    -l test-server1 \
    -e "patch_security_only=false" \
    -e "patch_reboot_allowed=true"
  ```
  Verify all updates install, system recovers after reboot.

### Test Result Documentation
- [ ] Document all test results in TESTING_LOG.md
- [ ] Note any warnings or unexpected behaviors
- [ ] Capture sample output for reference
- [ ] Identify any pre-deployment fixes needed
- [ ] Verify backup creation and integrity

### Stakeholder Communication
- [ ] Present testing results to team
- [ ] Get approval from change management
- [ ] Notify business owners of patching window
- [ ] Document maintenance window in calendar
- [ ] Prepare rollback procedures (if needed)

### Monitoring Preparation
- [ ] Verify monitoring agents running on all servers
- [ ] Configure alerts for critical services
- [ ] Set up dashboard for real-time monitoring
- [ ] Prepare metrics baseline for comparison
- [ ] Set notification channels active during patching

## 24 Hours Before Production Deployment

### Final Pre-Deployment Checks
- [ ] Verify no active deployments or maintenance windows
- [ ] Confirm backup systems are operational
- [ ] Verify database backup jobs have completed
- [ ] Check disk space on all target servers (minimum 2GB each)
- [ ] Confirm network connectivity to all servers
- [ ] Verify NTP synchronization on all servers
- [ ] Run final inventory verification: `ansible -i inventory.ini rocky_servers -m ping`

### Escalation & Support Preparation
- [ ] Ensure on-call engineer availability
- [ ] Prepare escalation contacts
- [ ] Set up war room/incident channel if needed
- [ ] Prepare communication templates for issues
- [ ] Document rollback procedures clearly

### Backup & Recovery Verification
- [ ] Full backup of critical configurations
- [ ] Test backup restoration procedure
- [ ] Verify backup storage accessibility
- [ ] Confirm backup encryption if required

## During Production Deployment

### Pre-Patching (30 minutes before)
- [ ] All stakeholders on standby
- [ ] Monitoring dashboards active
- [ ] War room established if high-risk
- [ ] Playbook command prepared and reviewed
- [ ] Dry-run with --check flag if possible:
  ```bash
  ansible-playbook rocky-linux-patching.yml -i inventory.ini --check
  ```

### Batch 1 Deployment (Non-Critical Servers)
- [ ] Run patching on first batch:
  ```bash
  ansible-playbook rocky-linux-patching.yml -i inventory.ini \
    -l batch1 \
    -e "patch_security_only=true" \
    -e "patch_reboot_allowed=true"
  ```
- [ ] Monitor execution in real-time
- [ ] Watch for errors or warnings
- [ ] Verify services restart if needed
- [ ] Capture full output for logging

### Post-Batch 1 Verification (30 minutes)
- [ ] Check all services operational
- [ ] Verify application functionality
- [ ] Review error logs on target servers
- [ ] Confirm no unexpected restarts
- [ ] Gather feedback from monitoring systems

### Batch 2 Deployment (If Multi-Batch)
- [ ] Verify Batch 1 stability before proceeding
- [ ] Run patching on next batch:
  ```bash
  ansible-playbook rocky-linux-patching.yml -i inventory.ini \
    -l batch2 \
    -e "patch_security_only=true" \
    -e "patch_reboot_allowed=true"
  ```
- [ ] Monitor as above
- [ ] Document any deviations

### Critical Servers Deployment (Final Batch)
- [ ] Ensure previous batches 100% stable
- [ ] Have rollback team standing by
- [ ] Deploy to critical infrastructure:
  ```bash
  ansible-playbook rocky-linux-patching.yml -i inventory.ini \
    -l critical-servers \
    -e "patch_security_only=true" \
    -e "patch_reboot_allowed=true"
  ```
- [ ] Heightened monitoring during and after
- [ ] Immediate notification if issues arise

## Post-Deployment (24-48 hours after)

### Immediate Post-Deployment (1-4 hours)
- [ ] All servers patched successfully
- [ ] No critical alerts from monitoring
- [ ] All applications responding normally
- [ ] Database connections verified
- [ ] No unexpected service failures

### Extended Monitoring (24 hours)
- [ ] Overnight batch jobs completed successfully
- [ ] Backup jobs completed without errors
- [ ] No anomalies in application logs
- [ ] No memory leaks or performance degradation
- [ ] All users report normal operations

### Documentation & Reporting
- [ ] Generate patching report:
  ```bash
  # Compile logs and create summary
  mkdir -p patching_reports/$(date +%Y%m%d)
  cp /tmp/system_state_*.txt patching_reports/$(date +%Y%m%d)/
  cat > patching_reports/$(date +%Y%m%d)/SUMMARY.md << 'EOF'
  # Production Patching Report - $(date)
  
  ## Deployment Summary
  - Total Servers Patched: X
  - Successful: X
  - Failed: 0
  - Duration: X minutes
  
  ## Packages Updated
  - Security Updates: X
  - Non-Security Updates: Y
  - Total Updates: Z
  
  ## Issues Encountered
  - None
  
  ## Services Restarted
  - List of services
  
  ## Rollback Actions
  - None needed
  
  EOF
  ```
- [ ] Archive all execution logs
- [ ] Update patch inventory spreadsheet
- [ ] Document any issues and resolutions
- [ ] Create incident report if needed

### Stakeholder Notification
- [ ] Send completion notification to business owners
- [ ] Provide patching summary report
- [ ] Thank IT team for execution
- [ ] Close change management ticket

### Infrastructure Documentation
- [ ] Update server documentation with patch dates
- [ ] Record package versions updated
- [ ] Document any configuration changes needed
- [ ] Update architecture diagrams if relevant
- [ ] Add notes to runbooks for future reference

## Rollback Procedures (If Issues Occur)

### Immediate Rollback Decision
- [ ] Critical application down: **ACTIVATE ROLLBACK**
- [ ] Partial service degradation: **INVESTIGATE 15 MINUTES**
- [ ] Minor issues: **CONTINUE MONITORING 1 HOUR**

### Rollback Steps
- [ ] Stop any ongoing patching: `Ctrl+C` on playbook
- [ ] SSH to affected server
- [ ] Restore DNF configuration from backup:
  ```bash
  LATEST_BACKUP=$(ls -t /var/backups/ansible-patching/dnf.conf.backup_* 2>/dev/null | head -1)
  sudo cp -r "$LATEST_BACKUP"/* /etc/dnf/
  ```
- [ ] Review system state file: `/tmp/system_state_before.txt`
- [ ] If kernel update caused issues, manually revert (if possible)
- [ ] Verify services operational
- [ ] Contact support team for critical issues

## Success Criteria

A successful production deployment includes:

- ✅ 100% of targeted servers patched
- ✅ 0 deployment failures or forced rollbacks
- ✅ All post-patch verification checks passing
- ✅ No critical service interruptions
- ✅ All monitoring systems operational
- ✅ Complete audit trail logged
- ✅ Documented and approved by change management
- ✅ All stakeholders satisfied with execution
- ✅ Systems stable 48 hours post-deployment

## Lessons Learned

After deployment, document:

1. **What Went Well**
   - Any unexpected successes
   - Processes that worked smoothly
   - Team performance positives

2. **What Could Be Improved**
   - Timing adjustments needed
   - Process improvements
   - Better tooling or documentation

3. **Action Items for Next Deployment**
   - Process improvements to implement
   - Training needs identified
   - Documentation updates needed

---

**Last Updated:** 2026-07-08  
**Document Version:** 1.0  
**Approval Required:** Yes
