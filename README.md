# Linux Hardening Guide

## Objective
Harden a fresh Ubuntu 24.04 LTS installation and measure 
improvement using Lynis security auditing tool.

## Environment
- OS: Ubuntu 24.04.4 LTS (Desktop)
- VM: VirtualBox
- Audit Tool: Lynis 3.0.9

## Baseline Score (Before)
Hardening Index: 64/100
Tests performed: 249

## Controls Applied
| Control | What it does |
|---|---|
| UFW Firewall | Default deny all incoming traffic |
| SSH Hardening | Disabled root login, reduced MaxAuthTries |
| PAM Password Policy | Min 12 chars, complexity requirements |
| auditd | Logging passwd/sudoers changes + commands |
| Kernel Parameters (sysctl) | Disabled IP forwarding, redirects |
| fail2ban | Auto-bans brute force attempts |
| Disabled unused protocols | Removed dccp, sctp, rds, tipc |

## Post-Hardening Score (After)
Hardening Index: 71/100
Tests performed: 257

## Score Improvement
+7 points (64 → 71)

## Lessons Learned
- Lynis runs more tests after hardening, which can offset gains
- SSH configuration alone accounts for significant scoring
- Kernel parameters are quick wins with real security impact
