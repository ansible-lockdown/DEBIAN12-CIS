# Changes to DEB12CIS

## CIS Benchmark v2.0.0
## December 2026 - QA fixes

- 1.1.1.11: script follows the v2.0.0 benchmark audit, warns only when modules need review
- 1.3.1.2: apparmor=1 security=apparmor no longer added to the grub cmdline
- 3.1.2: wireless modules set to /bin/false and unloaded
- 5.4.2.2: uid 0 accounts and / or /root homes warned, not moved
- 6.2.1.3, 6.2.1.4: audit and audit_backlog_limit set in GRUB_CMDLINE_LINUX
- 6.2.3.28: kernel module rules use auid!=unset
- 7.2.5 - 7.2.7: pwck pipe removed
- 7.2.8: duplicate group names sorted as text
- 7.2.9: NIST tag added
- auditd rules use the discovered UID_MIN
- UID_MIN discovered before the pre-remediation audit, min_int_uid passed to the audit
- check mode skips tasks for packages not yet installed
- discovery tasks fail on real errors
- pre-remediation audit no longer removes the audit content directory
- ci: PR pipelines merged into lockdown_workflow.yml, triggered on pull_request
- ci: Tofu Destroy runs unless ENABLE_DEBUG is true
- ci: aws-actions/configure-aws-credentials 6.3.2
- ci: add-to-project action pinned to v2.0.1
- docs: README pipeline badges read lockdown_workflow.yml

## CIS Benchmark v2.0.0 - upgrade

- benchmark_version v2.0.0, 333 controls
- 50 controls retired, 78 renumbered, 73 added
- 1.2.1.3 to 1.2.1.9 apt key, source and auth file access
- 1.5.x kernel parameters split per control, coredump settings via coredump.conf.d
- 1.6.4, 1.6.5, 1.6.9, 1.6.10 motd and sshd banner
- 1.7.x GDM lock files folded into their base controls, 1.7.7 Wayland disabled
- 2.1.19 telnet server, 2.4.1.7 cron.yearly
- 3.2.1 and 3.2.2 atm and can modules
- 3.3.1.x IPv4 and 3.3.2.x IPv6 sysctl controls, one per parameter
- section 4 rebuilt as 4.1.x ufw; nftables and iptables controls removed
- 5.1.23 post-quantum key exchange, 5.1.24 sshd ListenAddress
- 5.3.1.4 cracklib-runtime
- 5.3.3.1.x faillock arguments removed from pam_faillock lines only
- 5.4.2.6 weak root umask tightened in .profile and .bashrc, no file created
- 6.1.x journald and rsyslog controls re-filed to v2.0.0 layout
- 6.1.2.8 to 6.1.2.10 rsyslog TLS forwarding
- 6.2.3.x audit rules split per v2.0.0 control, 6.2.3.6 to 6.2.3.16 added
- privileged command discovery gated on 6.2.3.10
- vars/is_container.yml updated for v2.0.0 controls
- audit binary syver v0.22.0, audit file syver.yml
- optional signed checksum check of the audit binary (audit_bin_verify_signature)
- kernel parameters set live every run, conflicting entries in /etc commented out
- 3.3.x router and IPv6 kernel gating
- kernel modules unloaded, in use sets reboot required
- mount option handlers keep the fstab source, dump and passno
- service masks only stop and disable installed services
- sshd settings written to deb12cis_sshd_config_file, before Include and Match
- user lists matched by line, locked accounts get no home directory
- 5.4.2.2 GID 0 accounts moved to their own group
- 5.4.2.7 system accounts selected by UID, deb12cis_system_users_shell
- deb12cis_inactivelock_include_root and deb12cis_playbook_user added
- pam-auth-update handlers flushed after 5.3
- rsyslog remote forwarding only with deb12cis_remote_log_server
- 6.1.3.1 log file classes, owner and group from the benchmark
- auditd immutable state read from the kernel, log_group written to auditd.conf
- 7.1.11 and 7.1.12 use the benchmark mount filter and exclusions
- route flush handlers use sysctl -w
- 98_auditd_exception.rules excludes the listed users
- journald SystemKeepFree 500M, RuntimeKeepFree 50M
- community.crypto removed
- GitHub Actions pinned to release tags, actions.lock
- README rendered from the canonical template
- deb12cis_sshd_banner_file, deb12cis_sshd_listen_address, deb12cis_rsyslog_ca_certificate added
- unused journal-upload, apparmor mode and ipv4_required variables removed
- iptables persistence and journal-upload handlers removed, Restart exim4 added

## CIS Benchmark v1.1.0
## December 2026 - QA fixes

- 1.1.1.x, 3.2.x: modules unloaded, in use sets reboot required
- 1.1.1.6: overlay module unloaded by its kernel name
- 1.1.1.6: install and blacklist lines use the overlay module name
- 1.1.1.10: discovery script run with the script module
- 1.1.2.x.1: partition absent warnings fire
- 1.1.2.1.2 - 1.1.2.1.4: tmpfs /tmp in fstab gets its options
- mount option handlers keep the fstab source, dump and passno
- 1.2.2.1: package cache refreshed before upgrade
- 1.3.1.2: apparmor=1 and security=apparmor set in GRUB_CMDLINE_LINUX
- 1.4.1: grub user file not world readable, no_log
- 1.4.2: grub.cfg mode set without touch
- 1.7.10: XDMCP Enable=true commented out in the xdmcp section only
- 2.1.x: mask tasks only stop and disable installed services
- 2.1.2: avahi-daemon and avahi-autoipd removed
- 2.1.3, 2.1.4, 2.1.18: mask unit names corrected (isc-dhcp-server6, named, nginx)
- 2.1.18: nginx-plus removed with nginx
- 2.1.20: X server kept when deb12cis_desktop_required
- 2.2.1: gated on deb12cis_nis_client_required
- 2.4.1.8: cron.allow group crontab when the group exists
- 3.1.2: wireless modules only captured when an adapter exists
- 4.1.1: more than one firewall warning fires
- 5.1.x: settings written to deb12cis_sshd_config_file
- 5.1.x: regexps skip Match blocks, new lines go before Include and Match
- 5.1.1: sshd_config.d files covered
- 5.2.2: Defaults !use_pty changed to use_pty
- 5.2.6: timestamp_timeout replace matches -1
- 5.3.3.x: pam-auth-update handlers flushed after section 5.3
- 5.3.3.2.x: discovery tagged automated and manual
- 5.4.1.1: stricter per-user max days kept
- 5.4.1.5: deb12cis_inactivelock_include_root added
- 5.4.1.x, 5.4.2.x, 7.2.x: user lists matched by line
- 5.4.2.1: extra UID 0 accounts locked, no longer abort the play
- 5.4.2.2: GID 0 users moved to their own group, no longer deleted
- 5.4.2.7: system accounts selected by UID, deb12cis_system_users_shell added
- 5.4.2.8, 7.2.2: locked accounts no longer get a home directory
- 5.4.3.1: nologin commented out in /etc/shells
- 6.1.1.1, 6.1.1.2: patch tag added
- 6.1.1.2: checks the tmpfiles.d override
- 6.1.1.4: rsyslog enabled when deb12cis_syslog_type is rsyslog
- 6.1.2.2: ForwardToSyslog change restarts journald
- 6.1.3.2: rsyslog started and unmasked
- 6.1.3.3: restarts journald
- 6.1.4.1: find follows symlinks, lastlog, wtmp and btmp anchored
- 6.2.x: immutable state read from the kernel
- auditd rules reload when not immutable, reboot requested when immutable
- 98_auditd_exception.rules excludes the listed users
- 6.2.2.4, 6.2.3.x: missing tags added
- 6.3.3: level 2 tags
- 7.1.11: world writable search uses the benchmark exclusions
- 7.2.2: empty password loop fixed
- 7.2.9: permissions and ACLs only on existing home directories
- 7.2.10: dot file owner matched by exact home directory
- level tags corrected (1.1.1.10, 1.7.8, 1.7.9, 2.1.11, 2.1.20, 3.3.11, 4.4.3.1, 6.2.3.15)
- titles aligned (1.1.1.7, 1.3.1.3, 5.2.4, 5.4.1.1, 6.1.3.5, 7.1.11, 7.1.13)
- tag typos fixed (automation, permissionss)
- interactive user filters exclude false shells, account names anchored
- playbook user shadow check matches the exact account, skipped for NOPASSWD excluded users
- route flush handlers use sysctl -w
- Restart rsyslog handler skipped in check mode without rsyslog
- audit content directory removed before each copy
- audit capture skipped in check mode
- journald SystemKeepFree 500M, RuntimeKeepFree 50M
- deb12cis_sshd_config_file and deb12cis_inactivelock_include_root passed to the audit
- community.crypto and the disa galaxy tag removed
- actions/checkout v7.0.1, workflow actions on release tags, actions.lock, dependabot
- 1.5.x, 3.3.x: live sysctl values set, conflicting entries in /etc commented out
- 1.5.3: ignoreerrors and /etc/sysctl.conf write removed
- 3.3.1, 3.3.2: sysctl template lines skipped when deb12cis_is_router
- IPv6 sysctl settings skipped when the kernel has no IPv6
- procps installed for sysctl
- 1.6.4 - 1.6.6: absent banner files skipped
- 5.2.4: NOPASSWD fix works with an empty exclude list
- 5.4.1.1 - 5.4.1.3: password hashes matched, root included when forced
- 5.4.1.1: root without a last change date warned, not expired
- 5.4.1.5: INACTIVE above 45 or unset corrected, stricter kept
- 5.4.2.6: root umask fixed in .bash_profile and .bashrc when present, no file created
- 5.4.3.3: UMASK added to login.defs when absent, weak profile umask values tightened
- 6.1.3.3: ForwardToSyslog=yes in a journald drop-in, other entries commented out
- 6.1.3.6: remote log forwarding only with deb12cis_remote_log_server, omfwd action
- 6.1.3.7: imtcp receive lines commented out in rsyslog.conf and rsyslog.d
- 6.1.3.7: log servers get the imtcp module and input lines
- 6.1.4.1: log file classes, owner and group from the benchmark
- 6.2.4.1 - 6.2.4.3: rotated audit logs included, skipped without auditd.conf
- 6.2.4.3: log_group written to auditd.conf
- 7.1.12: unowned directories found, benchmark mount filter
- deb12cis_remote_log_server passed to the audit
- dependabot target set to the benchmark line
- 1.1.1.10: script follows the benchmark audit, warns only when modules need review
- 1.2.2.1: NIST tag without a benchmark reference removed
- 1.6.1 - 1.6.3: banner files owned by root
- 3.1.2: wireless modules set to /bin/false and unloaded
- 5.4.2.2: uid 0 accounts and / or /root homes warned, not moved
- 6.2.1.3, 6.2.1.4: audit and audit_backlog_limit set in GRUB_CMDLINE_LINUX
- 6.2.3.19: kernel module rules use auid!=unset
- 7.2.5 - 7.2.7: pwck pipe removed
- auditd rules use the discovered UID_MIN
- UID_MIN discovered before the pre-remediation audit, min_int_uid passed to the audit
- check mode skips tasks for packages not yet installed
- discovery tasks fail on real errors
- NIST tags added from the benchmark references
- Update-grub handler skipped in containers, ignore_errors removed
- pre-remediation audit no longer removes the audit content directory
- ghost container toggles and telnet server vars removed
- orphan registers removed
- test_inv and prompt.md ignored
- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: aws-actions/configure-aws-credentials 6.3.2
- docs: README rendered from the canonical template

## Based on CIS v1.1.0 - October 2026 Updates

- pam-configs templates: managed-by-ansible header removed
- unix.j2 Password line ends {% endif +%}
- pwquality.j2 Password-Initial module line added
- pwhistory.j2 hardcoded enforce_for_root and try_first_pass removed
- pam_unix profile renamed to unix, deb12cis_pam_pwunix_file default unix
- 3.2.1 to 3.2.4 modprobe loops converted to per-item regexp and line pairs
- 3.1.2 wireless modprobe regexp and install line corrected
- 7.1.13 SUID/SGID find expression corrected
- 7.2.7 duplicate user warning register name corrected
- 2.3.1.1 mask task uses ansible.builtin.systemd
- 2.2.1, 2.3.2.2 and 2.3.3.3 given the patch tag
- uas removal moved out of tags: always, tagged rule_1.1.1.9
- uas blacklist given a regexp, create and mode (same as ansible-lockdown/DEBIAN13-CIS#12) - Thank you @masterjanic
- 1.3.1.3 and 1.3.1.4 report changed only when the profile count changes
- 1.1.2.1.1 missing /tmp warning now fires
- 5.4.2.5 trailing colon check reads the PATH value instead of running it
- 6.1.2.1.2 journal-upload.conf changes restart systemd-journal-upload
- /tmp systemd handler enables and unmasks tmp.mount
- sysctl route table flush handlers notified from post
- 6.2.4.5 to 6.2.4.7 register renamed to discovered_auditd_conf_files
- Boot type detection moved before the pre-remediation audit
- Container discovery guarded when virtualization_type is undefined
- ansible_env and ansible_local replaced with ansible_facts
- check_mode false added to read-only discovery tasks
- automated and manual tags added from the benchmark
- Company name updated to MindPoint Group - A Quantum Sky Company
- README tracking tags aligned, RHEL-only known issue removed
- ansible-lint pre-commit hook v26.9.0
- 1.7.2 and 1.7.3 write the gdm profile and the gdm dconf database
- 1.7.4 to 1.7.9 use the user profile with system-db deb12cis_dconf_db_name
- deb12cis_force_user_maxdays, mindays and warnage passed to the audit
- 7.1.12 unowned search path no longer double-wrapped in the audit bridge

## Based on CIS v1.1.0 - Branch sept_auditd_update

- sept_auditd_update branch
  - fixed the collection of audit privileged commands
  - 6.2.3.6 registered discovered_privileged_commands but the template reads discovered_privilege_processes, so no rules were written
  - Audit: 6.2.3.6 placeholder replaced with conf and running checks

## Based on CIS v1.1.0 - Branch align_1.1.0

- 7.2.9 set default ACLs on home directories but never removed excessive permissions from the
  directory itself, so /home/<user> stayed at 0755 while the audit expects 0750 or tighter
- prelim_interactive_users was declared as an empty list in vars/main.yml and never populated, so
  the 7.2.9 ACL and permission tasks looped over nothing and silently did nothing
- Added the acl package to prelim; ansible.posix.acl needs it and the empty loop had been hiding
  the missing dependency
- Corrected the section 4.3.3.x comment in defaults, "Configure IPv5 iptables" - these are the
  ip6tables controls
- align_1.1.0 branch
  - ansible_facts bracket notation applied
  - Audit constants moved to defaults/main//audit.yml
  - audit_bin_validate_certs added and wired to goss download
  - goss updated to v0.5.0, links moved to krameff
  - ansible_vars_goss.yml.j2 renamed lockdown_audit.yml.j2
  - deb12cis_shell_executable added, pipefail applied
  - 3.1.2: orphan warn_control_id removed
  - 1.1.1.9: foreign var prefix corrected
  - 5.2.4: vagrant added to deb12cis_sudoers_exclude_nopasswd_list
  - 5.4.2.7: create_home false added, fixes idempotency for accounts with tmpfs homes
  - benchmark facts gate now tests post_audit_results, post_audit_summary was never defined
  - /tmp handlers made mutually exclusive on deb12cis_tmp_svc
  - tmp.mount.j2: managed-by-Ansible warning typo corrected
  - 1.1.2.x: aligned mount logic and naming
    - redundant prelim_mount_names gate removed from 1.1.2.2.1 - 1.1.2.7.1
    - 1.1.2.1.1 absent/present condition aligned with siblings
    - 1.1.2.3.1 - 1.1.2.7.1 audit sub-task names corrected to benchmark wording
    - 1.1.2.3.1 - 1.1.2.7.1 retagged level2, matching benchmark and audit repo
    - /tmp systemd branch kept as a full tmp.mount unit
  - Update_Initramfs handler added, prelim UAS removal notified a handler that did not exist
  - 6.2.3.6: stray notify to undefined handler 'update auditd' removed
  - 6.1.1.3: journald.conf.d mode converted from octal to symbolic
  - actions/checkout pinned to v7.0.0
  - 5.4.1.x fix file path fro debian pam unix
  - 5.4.1.5: user list detection now compares against deb12cis_inactivelock_lock_days
    - was a fixed 30 day regex, so the 45 day default was re-applied every run
    - stale 30 days or less wording removed from the sub-task name
  - 6.2.4.1: mode corrected to u-x,g-wx,o-rwx, o-x was a typo for u-x
  - 6.2.4.1 - 6.2.4.3: log file group now deb12cis_auditd_log_group, default adm
    - auditd re-applies log_group on every restart, forcing root looped forever
  - auditd template: 99_auditd.rules mode tightened to u-x,g-wx,o-rwx
    - go-wx left the rules world readable until the next run
  - readme updated
  - 7.2.8 updated to exclude non-interactive users
  - many prelim tasks moved closer to required tasks
  - pre-commit updates
  - README updates and updated contributing and contributors

## Based on CIS v1.1.0 - Branch 2026_May_QA

- Update min_ansible_version to 2.16.1
- Remove incorrect 'stig' galaxy tag
- Fix LICENSE company name casing (MindPoint)
- Standardize changelog filename to CHANGELOG.md
- Remove export_badges_public.yml and update_galaxy.yml from private repo
- Add community.docker.docker to container detection
- Rewrite is_container.yml with correct Deb12 CIS rule IDs
- Remove unused deb12cis_selinux_disable variable (addresses DEBIAN12-CIS #141)
- Add container guards to auditd handlers
- Add sshd -t validation to Restart sshd handler
- Fix double-space in handler name (Set reboot required)
- Add args: executable: /bin/bash to piped shell commands (Debian uses dash)
- Fix register order (register after changed_when/failed_when)
- Add no_log to shadow file tasks
- Add file_managed_by_ansible header to audit template
- Fix SELinux references to AppArmor
- Fix sudoers use_pty backrefs silent skip on fresh systems
- Fix goss template 6.1.2.x variables sourcing from wrong rule toggles
- Fix missing opening quote on 3.3.4 task name
- Add no_log to shadow file read task in main.yml
- Convert sshd handler from block to listen pattern (Ansible 2.19 compatibility)
- Add ufw to molecule prepare packages
- Update meta author to Ansible-Lockdown Team
- Create molecule scenarios (default, localhost, wsl) with audit enabled
- Fix check_prereqs.yml: replace libselinux with python3-apt

### March 2026

- renamed several variables inline with remediation role
- deb12cis_gui to deb12cis_desktop_required
- deb12_time_pool_name to deb12_time_pool
- aligned var names with audit to match remediate
- removed unnecessary file and variables
- tidy up
- meta alignment
- title alignment with documentation
- linting and standards

Feb 2026 QA Updates

  - QA updates and linting fixes
    - Updated .ansible-lint config (removed deprecated `parseable` and `verbosity` options)
    - Updated .yamllint config (`comments-indentation` set to `false` for ansible-lint compatibility)
    - Fixed grammar issues across multiple files
      - defaults/main.yml: `wont` -> `won't`, `of of` -> `of`, `variables is` -> `variable is`, `values is` -> `value is`, `5Allow` -> `Allow`, `the the` -> `to the`
      - templates/ansible_vars_goss.yml.j2: `of of` -> `of`
    - Fixed audit template indentation for time_servers block consistency (templates/ansible_vars_goss.yml.j2)
- Added corresponding task to 6.1.3.x `deb12cis_rule_6_1_3_8`
- pre-commit updates
- 4.2.5 variable updates for ports and ntp added logic improved thanks to @Aryvr
- 6.3.2 aide timer added and cron template updates

Aug 2025 Updates

- ansible audit template update for better var usage and aligned with audit
- 1.3.1.4 updated to make ansible-core 2.19 compliant
- 5.3.1.x updated logic improved and ansible-core 2.19 compliant
- thanks to @polski-g
  - issue 85 from public
- thanks to dderemiah
  - issue 98
    - dconf handler name update
    - typo in mode 1.7.2
  - issue 99
    - rsync service name
    - handler systemd_daemon_reload rename
- thanks to @matt-j-griffin
  - auditd template updated for ansible-core 2.19

Oct 2025

- added fixes thanks to @tomtrix and @dvic #96
- added fix for #101 thanks to @aveset
- audit files updated and max-concurrent option added
- workflow updates
- README update
- updated 1.1.1.7 thanks to @aderumier
- audit rules logic updated

July 2025 QA Updates

  - Fix for #89 and #90, thank you @Arvyr

June 2025 QA Updates

  - Update to audit_only to allow fetching results
  - resolved false warning for fetch audit
  - Improved documentation and variable compilation for crypto policies

May 2025

Thank you @DianaMariaDDM
 - Decoupling sshd vars in defaults/main. Adresses #40
Thank you @polski-g for the following:
  - discovered_group_check fix for 7.2.8 based on PR #72
  - failed_when logic improvement based on PR #73
  - /etc/systemd/journald.conf.d improvement on logic for directory existence based on PR #74
  - task/prelim check_mode logic improvement based on PR #75
  - shell logic fix from getent passwd to getent group based on PR #76
- QA Typo Fixes and .github update
- Rules updated, removed, moved(renumbered), updated
- new functions added
- ansible.facts created
- ability to fetch/copy audit logs to centralised location
- Alignment with 1.0.1 in public

Initial release of playbook
