# Secure AWS Bastion Host Architecture

Hands-on cloud security lab | AWS EC2, VPC, Linux and OpenSSH

## Overview
This project implements controlled administrative access to an EC2 instance in a private subnet through a public-facing bastion host. It demonstrates network segmentation, security group referencing, SSH authentication, troubleshooting and security validation.

## Architecture
![AWS lab architecture](architecture/architecture.svg)

| Component | Configuration |
|---|---|
| Region / AZ | Stockholm (eu-north-1), eu-north-1a |
| VPC | Practice — 10.0.0.0/16 |
| Public subnet | 10.0.1.0/24 |
| Private subnet | 10.0.2.0/24 |
| Bastion | Ubuntu EC2 t3.micro, 10.0.1.243, public IPv4 |
| Private workload | Ubuntu EC2 t3.micro, 10.0.2.212, no public IPv4 |
| Public routing | Local VPC route and default route to Internet Gateway |
| Private routing | Intended local-only routing; final saved table evidence pending |
| Authentication | OpenSSH agent forwarding in a trusted training environment |

## Security controls
- Bastion SSH ingress configured for a single administrator IPv4 address (/32).
- Private workload SSH ingress configured to reference Bastion-SG rather than an internet CIDR.
- No public IPv4 assigned to the replacement workload.
- Private key permissions restricted on Windows; key loaded into the local SSH agent.
- IMDSv2 required on the replacement instance.

## Results
Successful SSH access to the bastion and replacement private workload, successful Linux privilege elevation and return to the ordinary user, and orderly termination of both SSH sessions. An outbound HTTPS request from the private workload timed out, consistent with the intended isolation.

## Troubleshooting
The initial workload was mistakenly placed in the public subnet (10.0.1.211). I identified the discrepancy, provisioned a replacement in the private subnet (10.0.2.212), and repeated the connectivity and privilege tests. I also resolved an OpenSSH private-key permissions error using Windows ACLs.

## Documentation
- [Implementation guide](documentation/implementation-guide.md)
- [Troubleshooting report](documentation/troubleshooting-report.md)
- [Validation results](documentation/validation-results.md)
- [Security considerations](documentation/security-considerations.md)
- [Lessons learned](documentation/lessons-learned.md)
- [Evidence inventory](screenshots/README.md)

## Scope and limitations
This is a single-AZ training lab, not a production deployment. The private EC2 instance is designated for database workloads; no database engine installation is claimed. Final route-table and applied security-group screenshots, direct-access negative testing and original-instance cleanup confirmation remain outstanding in the published evidence. Raw screenshots are withheld pending redaction and upload.
