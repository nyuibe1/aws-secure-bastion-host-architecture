# Validation results

| Test | Observed result |
|---|---|
| Windows SSH agent and key loading | Successful |
| SSH to bastion | Successful |
| Replacement private subnet membership | Confirmed by EC2 networking summary |
| Replacement public IPv4 | None |
| Private workload login | Successful |
| Outbound HTTPS to google.com | Timed out after 10 seconds |
| sudo -i / whoami | root |
| Exit privileged shell / whoami | ubuntu |
| Exit workload SSH | Returned to bastion 10.0.1.243 |
| Exit bastion SSH | Returned to Windows |
| Replacement IMDSv2 | Required |

## Outstanding evidence
Final saved private route table, final applied SG rules, direct-access negative test and original instance termination. A single HTTPS timeout does not establish universal egress denial. Host-key verification against a trusted source is not independently documented.