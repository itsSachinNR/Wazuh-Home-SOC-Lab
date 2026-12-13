# Test commands

Used to trigger each detection rule. **Lab use only**: run these only on machines you own or have permission to test.

| Rule | Where to run | Expected alert |
|---|---|---|
| 100001 | Kali, against the Ubuntu server | 100001 (T1110), then 651 (host blocked), then 652 (unblocked after 180 s) |
| 100002 | Windows victim VM, elevated Command Prompt | 100002 (T1136) |
| 100003 | Windows victim VM, elevated Command Prompt | 100003 (T1070.001) |
| 100004 | Windows victim VM | 100004 (T1059.001) |
| 100005 | Windows victim VM | 100005 (T1565.001), plus default FIM rules 553 and 554 |

## 100001: SSH brute force

```bash
# on Kali: a small list of wrong passwords
printf "123456\npassword\nadmin\nletmein\nqwerty\nwelcome\nabc123\ntest123\nroot\nguest\n" > passlist.txt

# attack the lab Ubuntu server only
hydra -l ubuntu -P passlist.txt ssh://<ubuntu-server-ip> -t 4
```

After a few failed attempts Kali should be blocked: `ping <ubuntu-server-ip>` stops replying. The block lifts after 180 seconds.

Check on the server:

```bash
sudo tail -n 10 /var/ossec/logs/active-responses.log
sudo iptables -L INPUT -n | grep DROP      # run while the block is active
```

## 100002: new user

```cmd
net user labtest P@ssw0rd123! /add
net user labtest /delete
```

## 100003: audit log cleared

```cmd
wevtutil cl Security
```

This clears the Security log on the lab VM.

## 100004: suspicious PowerShell

```cmd
powershell -enc dwBoAG8AYQBtAGkA
```

The encoded text is just `whoami`.

## 100005: file integrity monitoring

Open `C:\Impdata\passwd.txt` on the victim VM, add a line and save. Create and delete another file in the same folder to see the "added" and "deleted" alerts.

## Useful Discover searches

```
rule.id: 100001
rule.id: (100002 or 100003 or 100004 or 100005)
rule.id: (651 or 652)
rule.groups: syscheck
```
