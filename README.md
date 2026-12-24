# Debian 12 CIS

## Configure a Debian 12 machine to be [CIS](https://www.cisecurity.org/cis-benchmarks/) compliant

### Based on [CIS Debian Linux 12 Benchmark v2.0.0](https://www.cisecurity.org/cis-benchmarks/)

Remediation role for Debian 12, with an optional [syver](https://github.com/krameff/syver) based audit that runs before and after remediation.

---

## Contents

- [Status](#status)
- [Caution(s)](#cautions)
- [Upgrading from v1.1.0](#upgrading-from-v110)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [Customising the Role](#customising-the-role)
- [Auditing](#auditing)
- [Documentation](#documentation)
- [Looking for support?](#looking-for-support)
- [Testing](#testing)
- [Known Issues](#known-issues)
- [Credits and Thanks](#credits-and-thanks)

---

## Status

### Public Repository

![Org Stars](https://img.shields.io/github/stars/ansible-lockdown?label=Org%20Stars&style=social)
![Stars](https://img.shields.io/github/stars/ansible-lockdown/DEBIAN12-CIS?label=Repo%20Stars&style=social)
![Forks](https://img.shields.io/github/forks/ansible-lockdown/DEBIAN12-CIS?style=social)
![Followers](https://img.shields.io/github/followers/ansible-lockdown?style=social)
[![X URL](https://img.shields.io/twitter/url/https/x.com/AnsibleLockdown.svg?style=social&label=Follow%20%40AnsibleLockdown)](https://x.com/AnsibleLockdown)
![Discord Badge](https://img.shields.io/discord/925818806838919229?logo=discord)
![License](https://img.shields.io/github/license/ansible-lockdown/DEBIAN12-CIS?label=License)

### Lint & Pre-Commit Tools

![YamlLint](https://img.shields.io/badge/yamllint-Present-brightgreen?style=flat&logo=yaml&logoColor=white)
![Ansible-Lint](https://img.shields.io/badge/ansible--lint-Present-brightgreen?style=flat&logo=ansible&logoColor=white)

### Community Release Information

![Release Branch](https://img.shields.io/badge/Release%20Branch-Main-brightgreen)
![Release Tag](https://img.shields.io/github/v/tag/ansible-lockdown/DEBIAN12-CIS?label=Release%20Tag&&color=success)
![Main Release Date](https://img.shields.io/github/release-date/ansible-lockdown/DEBIAN12-CIS?label=Release%20Date)
![Benchmark Version Main](https://img.shields.io/badge/dynamic/yaml?url=https://raw.githubusercontent.com/ansible-lockdown/DEBIAN12-CIS/main/defaults/main/main.yml&query=$.benchmark_version&label=Benchmark%20Version%20Main)
![Benchmark Version Devel](https://img.shields.io/badge/dynamic/yaml?url=https://raw.githubusercontent.com/ansible-lockdown/DEBIAN12-CIS/devel/defaults/main/main.yml&query=$.benchmark_version&label=Benchmark%20Version%20Devel)

[![Main Pipeline Status](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_linux_IaC/badges/DEBIAN12-CIS/pipeline-main.json)](https://github.com/ansible-lockdown/DEBIAN12-CIS/actions/workflows/lockdown_workflow.yml)
[![Devel Pipeline Status](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_linux_IaC/badges/DEBIAN12-CIS/pipeline-devel.json)](https://github.com/ansible-lockdown/DEBIAN12-CIS/actions/workflows/lockdown_workflow.yml)

![Devel Commits](https://img.shields.io/github/commit-activity/m/ansible-lockdown/DEBIAN12-CIS/devel?color=dark%20green&label=Devel%20Branch%20Commits)
![Open Issues](https://img.shields.io/github/issues-raw/ansible-lockdown/DEBIAN12-CIS?label=Open%20Issues)
![Closed Issues](https://img.shields.io/github/issues-closed-raw/ansible-lockdown/DEBIAN12-CIS?label=Closed%20Issues&&color=success)
![Pull Requests](https://img.shields.io/github/issues-pr/ansible-lockdown/DEBIAN12-CIS?label=Pull%20Requests)

### Subscriber Release Information

![Private Release Branch](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_linux_IaC/badges/Private-DEBIAN12-CIS/release-branch.json)
![Private Benchmark Version](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_linux_IaC/badges/Private-DEBIAN12-CIS/benchmark-version.json)
[![Private Remediate Pipeline](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_linux_IaC/badges/Private-DEBIAN12-CIS/pipeline-benchmark_v2.0.0.json)](https://github.com/ansible-lockdown/Private-DEBIAN12-CIS/actions/workflows/lockdown_workflow.yml)
![Private Pull Requests](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_linux_IaC/badges/Private-DEBIAN12-CIS/prs.json)
![Private Closed Issues](https://img.shields.io/endpoint?url=https://ansible-lockdown.github.io/github_linux_IaC/badges/Private-DEBIAN12-CIS/issues-closed.json)

---

## Caution(s)

This role **will make changes to the system** which may have unintended consequences. This is not an auditing tool but
rather a remediation tool to be used after an audit has been conducted.

- Testing is the most important thing you can do. Did we mention testing?
- Check mode is not supported. The role will complete in check mode without errors, but use it with caution.
- This role was developed against a clean install of the operating system. If you are applying it to an existing system,
  review the role for any site specific changes that are needed.
- To use a release version, point to the main branch and the release for the benchmark you wish to work with.
- Some controls are disruptive and are only applied when `deb12cis_disruption_high: true` (default `false`), for example password aging on existing accounts, locking or changing the shell of accounts, pam-auth-update profile changes and moving users out of GID 0. The audit reports those controls as skipped while it is `false`.
- Kernel parameters are set in the role's `/etc/sysctl.d/60-*.conf` files and applied to the running kernel on every run. Conflicting entries in other files under `/etc` are commented out; vendor files under `/usr/lib` are left unchanged.
- The audit binary checksums are always verified. Set `audit_bin_verify_signature: true` to also verify the signed syver release checksums with `gpgv` before the binary is used.

---

## Upgrading from v1.1.0

CIS v2.0.0 renumbers and restructures a large part of the benchmark, so review your overrides before upgrading. Full detail is in the [Changelog](./CHANGELOG.md).

- 310 -> 333 controls: 73 added, 50 retired, 78 renumbered. Any `deb12cis_rule_*` toggle or `rule_*` tag you override may now point at a different control.
- Section 3.3 network parameters are now one control per parameter: 3.3.1 IPv4 and 3.3.2 IPv6 (gated on `deb12cis_ipv6_required`).
- Section 4 is UFW only. The nftables and iptables sections have been removed from the benchmark.
- Section 6.1 is re-filed: journald 6.1.1.1.x, rsyslog 6.1.2.x, log files 6.1.3.1. The systemd-journal-remote controls have been removed. Only the subsection for the chosen `deb12cis_syslog_type` is applied.
- The audit uses syver in place of goss. The audit file is now `syver.yml` and `run_audit.sh` needs syver 0.20.0 or later.

---

## Requirements

**General:**

- Basic knowledge of Ansible. If you are unfamiliar with Ansible, these links help get started:
  - [Main Ansible documentation page](https://docs.ansible.com)
  - [Ansible Getting Started](https://docs.ansible.com/ansible/latest/user_guide/intro_getting_started.html)
  - [Ansible Community Info](https://docs.ansible.com/ansible/latest/community/index.html)
- A functioning Ansible installation (or AWX / Automation Controller), configured and able to reach the target hosts.
- Read through the tasks in this role to understand what each control does. Some tasks are disruptive and can have
  unintended consequences on a live production system. Also familiarise yourself with the variables in
  `defaults/main/main.yml`.

**Technical Dependencies:**

- Debian 12 (bookworm)
- ansible-core 2.16.1 or newer
- Collections listed in [collections/requirements.yml](collections/requirements.yml): `community.general`, `ansible.posix`
- If using the audit: access to download or add the syver binary and audit content to the system (other options are
  available for getting the content onto the host)
- python3-apt

---

## Quick Start

Install the collections, then point a playbook at the role:

```sh
ansible-galaxy collection install -r collections/requirements.yml
```

```yaml
- name: Apply CIS hardening
  hosts: debian12_servers
  become: true
  roles:
    - role: DEBIAN12-CIS
```

The repository includes a ready made `site.yml` that targets `all` hosts, or the hosts passed in the `hosts` variable:

```sh
ansible-playbook -i inventory site.yml -e hosts=debian12_servers
```

To run the audit before and after remediation, set `setup_audit: true` and `run_audit: true` (see [Auditing](#auditing)).

---

## Customising the Role

This role is designed so that the end user should not have to edit the tasks themselves. All customising should be done
by overriding variables from `defaults/main/main.yml` (remediation) and `defaults/main/audit.yml` (audit), for example
in `group_vars`, `host_vars` or with extra vars in the project, job or workflow.

- Every control has a toggle named after its ID, for example `deb12cis_rule_1_1_1_1`, so individual controls can be
  switched off.
- Each section can be switched off with `deb12cis_section1` to `deb12cis_section7`.

### Matching a Security Level

It is possible to only run level 1 or level 2 controls for CIS. This is managed using tags:

- level1-server
- level1-workstation
- level2-server
- level2-workstation

Select a level with `--tags`, for example `--tags level1-server`. Do not use `--skip-tags level2-server,level2-workstation`
to leave out Level 2: a control that is Level 1 Server and Level 2 Workstation carries both tags and would be skipped too.

The level variables in `defaults/main/main.yml` also need to reflect this, as they control the testing that takes place if
you are using the audit component.

### Tags

There are many tags available for added control precision. Each control has its own set of tags noting what level, what
OS element it relates to, whether it is a patch or audit, and the rule number. NIST references follow a specific
conversion format for consistency and clarity.

Below is an example of the tag section from a control within this role. Using this example, if you set your run to skip
all controls with the tag `cramfs`, this task will be skipped. The opposite can also happen where you run only controls
tagged with `cramfs`.

```yaml
  tags:
    - level1-server
    - level1-workstation
    - automated
    - patch
    - rule_1.1.1.1
    - cramfs
    - NIST800-53R5_CM-7
```

**Conversion format for NIST references:**

1. Standard prefix: all references are prefixed with "NIST".
2. Standard types:
   - "800-53" references are formatted as NIST800-53.
   - "800-53r5" references are formatted as NIST800-53R5 (with 'R' capitalised).
   - "800-171" references are formatted as NIST800-171.
3. Details:
   - Section and subsection numbers use periods (.) for numeric separators.
   - Parenthetical elements are separated by underscores (_), e.g., IA-5(1)(d) becomes IA-5_1_d.
   - Subsection letters (e.g., "b") are appended with an underscore.

---

## Auditing

This can be turned on or off with the variables `setup_audit` and `run_audit` in `defaults/main/audit.yml`. The value
is false by default, please refer to the wiki for more details. The role passes its variables to the audit, so only the
controls that are enabled in the role are checked.

The audit uses a small go binary called [syver](https://github.com/krameff/syver), the continuation of
[goss](https://github.com/krameff/goss), along with the relevant configurations to check, without the need for
infrastructure or other tooling. It is a quick, lightweight check of both
the configuration and the live/running settings, which aims to remove
[false positives](https://www.mindpointgroup.com/blog/is-compliance-scanning-still-relevant/) in the process.

Syver replaces goss as it is a signed fork that is regularly updated, and it reads the same goss audit content unchanged.

Refer to [DEBIAN12-CIS-Audit](https://github.com/ansible-lockdown/DEBIAN12-CIS-Audit).

### Example Audit Summary

From a clean Debian 12 host, no GUI, role defaults. More tests are run than there are controls, as both the config and the running state are checked; the remaining failures are manual controls.

```txt
ok: [default] => {
    "msg": [
        "The pre remediation audit results are: Count: 922, Failed: 366, Skipped: 68, Duration: 5.166s",
        "The post remediation audit results are: Count: 922, Failed: 6, Skipped: 59, Duration: 5.107s",
        "Full breakdown can be found in /opt",
        ""
    ]
}

PLAY RECAP *******************************************************************************************************************************************
default                    : ok=618  changed=241  unreachable=0    failed=0    skipped=276  rescued=0    ignored=0
```

---

## Documentation

- [Read The Docs](https://ansible-lockdown.readthedocs.io/en/latest/)
- [Getting Started](https://www.lockdownenterprise.com/docs/getting-started-with-lockdown#GH_AL_DEBIAN12_cis)
- [Customizing Roles](https://www.lockdownenterprise.com/docs/customizing-lockdown-enterprise#GH_AL_DEBIAN12_cis)
- [Per-Host Configuration](https://www.lockdownenterprise.com/docs/per-host-lockdown-enterprise-configuration#GH_AL_DEBIAN12_cis)
- [Getting the Most Out of the Role](https://www.lockdownenterprise.com/docs/get-the-most-out-of-lockdown-enterprise#GH_AL_DEBIAN12_cis)
- [Changelog](./CHANGELOG.md)

---

## Looking for support?

[Lockdown Enterprise](https://www.lockdownenterprise.com#GH_AL_DEBIAN12_cis)

[Ansible support](https://www.mindpointgroup.com/cybersecurity-products/ansible-counselor#GH_AL_DEBIAN12_cis)

### Community

On our [Discord Server](https://www.lockdownenterprise.com/discord) to ask questions, discuss features, or just chat with other Ansible-Lockdown users

### Contributing

Bug reports and feature requests are welcome from everyone, please raise an issue.

Pull requests are accepted from approved contributors only. To be onboarded, join the [Discord Server](https://www.lockdownenterprise.com/discord) and request contributor access. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full process.

---

## Testing

### Pipeline Testing

Automated tests run on pull requests into devel:

- self-hosted runners using OpenTofu
- ansible collections pulled at the latest version from the requirements file
- the audit runs using the devel branch

### Local Testing

Molecule scenarios: `default`, `localhost`, `wsl`.

```bash
molecule test -s default
```

---

## Known Issues

- **1.3.1.4 `kernel.apparmor_restrict_unprivileged_unconfined`** - the Debian 12 kernel does not provide this sysctl (it comes from an AppArmor kernel patch Debian 12 does not carry). The role reports a warning and the audit skips the control with that reason; a kernel that provides the sysctl is checked normally.
- **AppArmor profiles and control 1.3.1.3** - enforcing every profile in `/etc/apparmor.d` can break applications that ship profiles in complain mode. Set `deb12cis_rule_1_3_1_3: false`, or `deb12cis_apparmor_disable: true`, where that conflicts with your workload.

---

## Credits and Thanks

Massive thanks to the fantastic community and all its members.

This includes a huge thanks and credit to the original authors and maintainers.

Mark Bolwell, George Nalen, Steve Williams, Fred Witty
