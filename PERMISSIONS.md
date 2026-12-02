# User Group Permissions

| User | Group | Resource | Permissions |
|---|---|---|---|
| `user-1` | `S3-Support` | S3 | Read-only |
| `user-2` | `EC2-Support` | EC2 | Read-only (View) |
| `user-3` | `EC2-Admin` | EC2 | View, Start, Stop |

## Permission Summary

- **user-1** belongs to **S3-Support** and can read S3 resources but cannot manage EC2.
- **user-2** belongs to **EC2-Support** and can view EC2 resources only.
- **user-3** belongs to **EC2-Admin** and can view, start, and stop EC2 resources.

## Linux Codespaces Mapping

| AWS-style group | Linux group | User | Test |
|---|---|---|---|
| `S3-Support` | `s3-support` | `user-1` | Read `/srv/s3-bucket/report.txt` |
| `EC2-Support` | `ec2-support` | `user-2` | Read `/srv/ec2/i-001.state`; cannot start or stop |
| `EC2-Admin` | `ec2-admin` | `user-3` | Run `ec2-ctl describe`, `ec2-ctl start`, and `ec2-ctl stop` |

```bash
sudo usermod -aG s3-support user-1
sudo usermod -aG ec2-support user-2
sudo usermod -aG ec2-admin user-3
```
