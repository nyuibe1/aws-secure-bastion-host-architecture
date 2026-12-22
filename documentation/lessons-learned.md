# Lessons learned
- A private IPv4 address does not establish that an instance is in a private subnet.
- Route tables determine network paths; security groups control permitted traffic.
- Security-group referencing enables workload ingress from the bastion group without opening SSH to the internet.
- SSH agent forwarding permits nested authentication without transferring the private key file.
- Windows ACLs affect OpenSSH private-key acceptance.
- Validate intended architecture after deployment and repeat tests after remediation.
- Distinguish observed evidence from assumptions and production recommendations.