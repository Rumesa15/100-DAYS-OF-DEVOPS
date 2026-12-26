# Day 02 - Create a Temporary User

## Objective
Create a temporary user named `mariyam` on App Server 1 with an account expiry date.

## Commands Used
```bash
sudo useradd -e YYYY-MM-DD mariyam
id mariyam
sudo chage -l mariyam
```

## What I Learned
- Creating users in Linux.
- Setting account expiry dates.
- Verifying user details.
- Checking account aging information.

## Key Takeaway
Managing user accounts also means managing how long they should remain active.
