# Day 03 - Disable Root SSH Login

## Objective
Disable direct root SSH login on all three application servers.

## Configuration
File: `/etc/ssh/sshd_config`

```bash
sudo vi /etc/ssh/sshd_config
```

Set:
```bash
PermitRootLogin no
```

Restart SSH:
```bash
sudo systemctl restart sshd
```

Verify:
```bash
sudo sshd -T | grep permitrootlogin
```

Expected output:
```text
permitrootlogin no
```

## What I Learned
- Understanding SSH configuration.
- Restricting direct root access.
- Restarting SSH services.
- Verifying configuration changes.

## Key Takeaway
Securing server access starts with controlling privileged login.
