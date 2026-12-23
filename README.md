# Detection-Rule Lab (Wazuh)

Deploy Wazuh agents on two VMs, run simulated attacks against them, and write and tune custom detection rules. Each alert is documented as a true or false positive.

## Lab setup
- [ ] Wazuh manager running on VM 1
- [ ] Agent installed on VM 1 and VM 2
- [ ] Both agents show as active in the Wazuh dashboard

## Attack simulations
Record each one: what you ran, which rule fired, and whether it was a true or false positive.
- [ ] Failed SSH logins (brute force)
- [ ] Sudo or privilege escalation attempt
- [ ] Suspicious new user account creation

| # | Simulation | Rule ID | Fired? | True / false positive | Notes |
|---|-----------|---------|--------|-----------------------|-------|
| 1 | | | | | |

## Custom rules
- Rules live in `rules/local_rules.xml`. Keep each rule's ID and description in the file so the writeup can point to it.

## Writeup checklist
- [ ] What each rule detects and what it misses
- [ ] Tuning change you made after a false positive
- [ ] Limits of the lab (single host, simulated traffic, no real attacker)
