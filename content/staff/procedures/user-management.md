---
title: "User Management Playbooks"
date: 2024-12-17
draft: false
tags: ["ansible", "user-management", "ipa"]
categories: ["operations"]
---

Ansible playbooks for managing user accounts on Ulisse and Trantor clusters are available in [Ansible reopository](https://github.com/chpcsns/Ansible) (currently in `Ulisse/`).

## Available Playbooks

| Playbook | Purpose | Systems |
|----------|---------|---------|
| `create_new_user.yml` | Create new user account | Ulisse + Trantor |
| `update_user_expiration.yml` | Update account expiration date | Ulisse + Trantor |
| `update_user_password_ulisse.yml` | Reset password | Ulisse only |
| `update_user_password_trantor.yml` | Reset password | Trantor only |

## Requirements

- Admin credentials for IPA on both systems
- Kerberos tickets (handled automatically by playbooks)
- Email templates in `mail_templates/` directory (those are in the repository too)

## Running the Playbooks

### Standard Execution (Ulisse + modern systems)

```bash
ansible-playbook create_new_user.yml
ansible-playbook update_user_expiration.yml
ansible-playbook update_user_password_ulisse.yml
```

### Trantor Compatibility (Legacy Python 3.6)

Trantor runs CentOS 7 with Python 3.6.8, incompatible with newer Ansible versions. Use [`uv`](https://docs.astral.sh/uv/) to run with compatible dependencies:

```bash
uv run \
  --with-requirements monitor02/target_legacy/trantor/ansible_req.txt \
  --python 3.10 \
  ansible-playbook update_user_password_trantor.yml
```

The same approach applies to any playbook that targets Trantor hosts.

## User Creation Workflow

1. **Input collection**: First name, last name, email, expiration date, groups
2. **Username generation**: Automatically generated as `{first_initial}{lastname}` (lowercase)
3. **Ulisse creation**: 
   - Validates group existence
   - Creates user with main group GID
   - Sets expiration date
   - Adds to all specified groups
4. **UID extraction**: Retrieves assigned UID from Ulisse
5. **Trantor creation**: 
   - Uses same UID from Ulisse for consistency
   - Applies Trantor-specific group list (`users` + requested groups)
   - Sets expiration and adds to groups

## Password Management

- Random 24-character passwords generated automatically
- Passwords sent via email notification (if enabled)
- Passwords also printed in debug output during creation (remove for production use)

## Email Notifications

All playbooks support optional email notifications using templates from `mail_templates/`:

- `ulisse/new_user.j2` - New account on Ulisse
- `trantor/new_user.j2` - New account on Trantor  
- `ulisse/update_password.j2` - Password reset on Ulisse
- `trantor/update_password.j2` - Password reset on Trantor
- `hpc/update_expiration.j2` - Expiration update notification

## Important Notes

### Trantor Legacy System Considerations

Trantor is an outdated system requiring special handling:

- **Python version**: Must use Python 3.10 via `uv` (system has 3.6.8)
- **Ansible version**: Pinned to `ansible-core==2.16.19` in requirements
- **Module compatibility**: Some modules may behave differently than on Ulisse
- **UID synchronization**: Always create users on Ulisse first to maintain UID consistency

### Common Issues

**User already exists**: Playbooks detect existing users and skip creation, showing a warning.

**Group not found**: On Trantor, missing groups are filtered out automatically. On Ulisse, missing groups cause failure.

**Expiration date format**: Must be `DD-MM-YYYY` (validated by playbooks).

## Alternative Approaches for Trantor

If `uv` is not available or preferred:

1. Use a centos container via `podman` or `docker`
2. **Remote execution**: SSH to a system with the correct python version (eg. trantor) and run playbooks remotely

The `uv` approach is recommended as it provides isolation without requiring additional infrastructure.