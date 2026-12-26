# Day 04 - Linux File Permissions

## Objective
Provide executable permissions to `/tmp/xfusioncorp.sh` on App Server 1.

## Command Used
```bash
sudo chmod 755 /tmp/xfusioncorp.sh
```

## Verification
```bash
ls -l /tmp/xfusioncorp.sh
```

Expected permission:
```text
-rwxr-xr-x
```

## Understanding 755
- Owner (7): Read, Write, Execute
- Group (5): Read, Execute
- Others (5): Read, Execute

## What I Learned
- Modifying file permissions using `chmod`.
- Understanding numeric permission values.
- Verifying permissions using `ls -l`.

## Key Takeaway
Correct file permissions ensure that users have only the access they need.
