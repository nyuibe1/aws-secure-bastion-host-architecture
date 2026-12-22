# Implementation guide
1. Create VPC Practice with IPv4 CIDR 10.0.0.0/16 in Stockholm.
2. Create public subnet 10.0.1.0/24 and private subnet 10.0.2.0/24 in eu-north-1a.
3. Attach Bastion-IGW to the VPC.
4. Associate the public route table with the public subnet; add 0.0.0.0/0 targeting the IGW. Retain the local route.
5. Associate a separate private route table with the private subnet; retain the local route only for this lab. Verify saved associations.
6. Create Bastion-SG allowing TCP 22 from administrator IPv4 /32. Create Database-SG allowing TCP 22 from Bastion-SG. Verify applied rules.
7. Launch Ubuntu t3.micro instances with the appropriate subnet and security group. Enable public IPv4 only on the bastion. Use an authorized SSH key pair.
8. On Windows, start ssh-agent (elevated PowerShell if necessary), restrict the private key ACL to the authorized user, and load it:
```powershell
Start-Service ssh-agent
ssh-add "D:\Key\Bastion-Key.pem"
ssh-add -l
ssh -A ubuntu@<BASTION_PUBLIC_IP>
```
Verify server host fingerprints against trusted instance records before accepting.
9. On the bastion, confirm forwarded identity with ssh-add -l and connect:
```bash
ssh ubuntu@10.0.2.212
hostname -I
curl -I --connect-timeout 10 https://google.com
sudo -i
whoami
exit
whoami
exit
exit
```
10. Verify the replacement instance subnet, no public IP, applied SGs and route tables. Clean up unused resources after preserving evidence to avoid charges.

Agent forwarding is used for this trusted lab; prefer ProxyJump or Systems Manager for stronger production designs.