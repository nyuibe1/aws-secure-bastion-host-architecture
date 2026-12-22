# Troubleshooting and remediation

## Incident 1 — Private key permissions
OpenSSH rejected the PEM file because its Windows ACL allowed access by Authenticated Users. The authorized local user was identified with whoami. Using icacls, full access was explicitly granted to that user and inherited permissions were removed. The ACL was inspected again and ssh-add succeeded. Never share the PEM file.

## Incident 2 — Incorrect subnet placement
Initial workload IP: 10.0.1.211, within public subnet 10.0.1.0/24. Although SSH through the bastion worked and the workload had no public IP, the placement did not meet the segmentation objective.
A replacement instance, Database-Server-Private, was provisioned in Private-subnet (10.0.2.0/24) with IP 10.0.2.212 and no public IPv4. SSH access, outbound HTTPS timeout, sudo and session exits were subsequently observed. The original instance termination is not confirmed in published evidence.

## Lessons
Connectivity success alone does not establish correct network architecture. Validate subnet membership, route tables, address assignment and security group rules independently.