# Active Directory Home Lab

## Goal
Build a small Windows domain in VirtualBox and practice the account and access tasks a help desk handles every day.

## Environment

| Item | Detail |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain controller | Windows Server (evaluation), DC01, 192.168.10.10 |
| Client | Windows 11 (evaluation), domain-joined |
| Domain | lab.local |
| Network | Isolated internal network |
| OUs | IT, HR, Sales |
| Groups | IT-Helpdesk, Sales-Team, and others |

All users are fictional.

## Tasks completed

### Password reset
Reset a user's password with "User must change password at next logon."
![Reset dialog](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p1.png)
![Confirmation](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p2.png)

### Disable an account
![Disabled](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p3.png)

### Move a user between OUs and change groups
![Move](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p4.png)
![Groups](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p5.png)

### Update user details
![Telephones](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p6.png)
![Organization](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p7.png)

### Group Policy
Created a policy named HR-Restrict Control Panel, linked it to the HR OU, and enabled "Prohibit access to Control Panel and PC settings." Forced an update on the client and confirmed the restriction.
![New GPO](Active%20Directory%20Lab/Active%20Directory%20Step%205%20p1.png)
![Setting enabled](Active%20Directory%20Lab/Active%20Directory%20Step%205%20p2.png)
![gpupdate](Active%20Directory%20Lab/Active%20Directory%20Step%206%20p4.png)
![Restriction message](Active%20Directory%20Lab/Active%20Directory%20Step%206%20p5.png)

### Domain join and sign-in
![Ping](Active%20Directory%20Lab/Active%20Directory%20Step%206%20p1.png)
![Domain sign-in](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p2.png)
![Domain user](Active%20Directory%20Lab/Active%20Directory%20Step%204%20p3.png)

### Account lockout and unlock
![Locked out](Active%20Directory%20Lab/Active%20Directory%20Step%206%20p6.png)
![Unlock](Active%20Directory%20Lab/Active%20Directory%20Step%206%20p7.png)
![Sign-in after unlock](Active%20Directory%20Lab/Active%20Directory%20Step%206%20p8.png)

## Problem I ran into
The client's first ping to the domain controller timed out. The cause was due to the other domain being non-active once I booted up the other domain. After it was up, the ping succeeded and domain sign-in worked.

## What I learned
- How OUs, groups, and Group Policy fit together
- The daily account tasks of a help desk: resets, unlocks, disables, moves
- To check that the server is online before troubleshooting a client

## Notes
Built with evaluation copies of Windows Server and Windows 11 for learning purposes.
