# Security considerations
The lab uses network segmentation, narrowly scoped SSH ingress, security-group references and a locally stored SSH private key. Agent forwarding avoids copying the key onto the bastion but a compromised bastion may misuse the forwarded agent during a session. Prefer SSH ProxyJump or AWS Systems Manager Session Manager for production, with appropriate IAM and endpoint connectivity.

Production improvements include least-privilege IAM, controlled patching connectivity, logging and monitoring, encrypted storage, hardened SSH settings, key lifecycle management, and multi-AZ architecture where availability requires it. These are recommendations, not implemented controls. Root access was demonstrated for training, not proposed as routine administration.

Do not publish private keys, credentials, administrator public IPs, account identifiers or workstation usernames. Review resource charges and remove unused instances and volumes.