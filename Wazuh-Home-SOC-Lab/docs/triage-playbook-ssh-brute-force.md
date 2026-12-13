# Triage playbook: SSH brute force (rule 100001)

**Trigger:** Wazuh rule 100001, level 10, ATT&CK T1110 (Brute Force). The lab's active response may already have blocked the source (rule 651).

## 1. Read the alert
Note the source IP (`data.srcip`), the targeted user (`data.dstuser`), the agent, the time window and how many failures occurred.

## 2. Scope it
- Search the same source IP over the last 24 hours in Discover.
- Did it target one user or many? Many users from one IP suggests password spraying.
- **Did any login succeed?** On the server: `journalctl -u ssh | grep -E "Accepted|Failed"`. A success after many failures is the worst case.

## 3. Add context
- Is the IP internal or external? Is it a known asset or a planned test?
- For a public IP, check its reputation (for example AbuseIPDB or VirusTotal lookups).
- Is the targeted account privileged (root, admin)?

## 4. Decide

| Finding | Verdict | Action |
|---|---|---|
| Few failures, known user and known IP | Likely false positive (mistyped password) | Close with a note |
| Many failures, no success | True positive, attack blocked | Confirm the block, document, monitor |
| Any success after failures | Possible compromise | **Escalate immediately** |
| Many usernames, or an external IP with bad reputation | True positive | Escalate if the host is exposed |

## 5. Contain and harden
- Confirm the block is active: `sudo iptables -L INPUT -n | grep DROP`.
- Consider a permanent firewall block for repeat offenders.
- Recommend key-based SSH logins and disabling password authentication on exposed hosts.

## 6. Document
Record: alert ID and time, source IP, targeted user, number of attempts, whether any login succeeded, verdict, actions taken, and whether it was escalated.
