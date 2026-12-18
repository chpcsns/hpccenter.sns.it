---
title: SSH on Compute with Running Jobs
weight: 20
---

Users can SSH into a compute node only if they have a job on it. The session is adopted into the job's `extern` step. Members of the admin group can always log in.

## Slurm configuration

Managed with Ansible playbook `Ulisse/slurm_pam_slurm_adopt.yaml` + approriate `slurm.conf` configuration updated with `Ulisse/slurm_config_update.yaml`.

```ini
# slurm.conf
PrologFlags=Contain
ProctrackType=proctrack/cgroup
TaskPlugin=task/cgroup,task/affinity

# cgroup.conf
ConstrainCores=yes
ConstrainRAMSpace=yes
ConstrainDevices=yes
```

After changing `PrologFlags`, restart `slurmctld` and all `slurmd`. Jobs started before the change cannot be adopted.

## Node image

### What is changed

| Item | Change |
| --- | --- |
| Package | `slurm-pam_slurm-ohpc` |
| `/etc/pam.d/sshd` | `pam_slurm.so` already not present, `pam_slurm_adopt.so` added |
| authselect | custom profile `slurm-compute` without `pam_systemd` |
| `systemd-logind` | masked |

PAM lines, after `account include password-auth`:

```text
account    sufficient   pam_succeed_if.so quiet user ingroup hpcstaff
-account   required     pam_slurm_adopt.so
```

`pam_systemd` is removed because it would move the SSH session out of the job's cgroup.

{{< callout type="warning" >}}
Local accounts can be accepted by `password-auth` before reaching `pam_slurm_adopt`. With FreeIPA, HBAC rules also apply.
{{< /callout >}}

To make the mechanism work, all users in `hpcusers` groups are allowed from HBAC rules to login in a host group called `compute-nodes`;
the filtering is performed afterwards by PAM.

{{< callout type="info" >}}
The custom authselect profile does not receive template updates from the distribution. Review it after major upgrades.
{{< /callout >}}

### Deployment - 17 Dec 2026

Tested on a copy of the image first.

{{% steps %}}

### Copy the image and apply the playbook

```bash
sudo wwctl image copy almalinux-10 almalinux-10-test
ansible-playbook warewulf-pam-slurm-adopt.yml -e image=almalinux-10-test
```

The playbook uses `--force` with `authselect select`, which overwrites manual PAM changes in the image.

### Assign it to one node

```bash
sudo wwctl node set tuscany01 --image almalinux-10-test
sudo wwctl overlay build tuscany01
```

Reboot the node, then resume it with `scontrol update nodename=tuscany01 state=resume`.

### Verify

Run the [checks](#verification) below.

{{% /steps %}}

## Verification

As a normal user (`testuser`, added to `tuscany-users` group), from the login node:

| Test | Expected result |
| --- | --- |
| `ssh tuscany01` without a job | Refused |
| `ssh tuscany01` with a job on it | Allowed |
| `cat /proc/self/cgroup` in that session | Contains `job_<id>/step_extern` |
| `nproc` in that session | Matches the cores allocated on the node |
| Job ends | Session is closed |
| Admin login without a job | Allowed |

## To Do

{{< callout type="error" >}}
Probably for a further hardening I would like to also add to PAM module a stricter configuration of the options [`action_generic_failure`](https://slurm.schedmd.com/pam_slurm_adopt.html#action_generic_failure) and [`action_adopt_failure`](https://slurm.schedmd.com/pam_slurm_adopt.html#action_adopt_failure).
{{< /callout >}}
