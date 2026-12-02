# Experiment 8: IAM Operations — Managing Users, Groups and Permissions (Codespaces Edition)

Continuation of the Experiment 3–7 GitHub Codespaces walkthrough series, adapting the same free, no-billing cloud environment to Experiment 8 of the Cloud Computing Lab manual.

## Original aim

Perform basic IAM (Identity and Access Management) operations in AWS: explore users and groups, add users to groups, and test permissions using IAM policies. The lab uses user-1 (S3 read-only), user-2 (EC2 read-only), and user-3 (EC2 view, start, and stop).

## Adapted aim

Reproduce the same IAM model inside a GitHub Codespace using Linux users, groups, file permissions, and `sudo`: create three users, put them in groups with different permissions, and verify that each user can do only what its group allows.

## Why this substitution is valid

AWS IAM cannot be practised in Codespaces without an AWS account, and the lab accounts used in the manual are provided by the institution rather than being freely available. Linux implements the same access-control ideas that IAM teaches: identities (users), collections of identities (groups), permissions attached to groups rather than individuals, least privilege, and a default of no access unless granted. Each task in the original experiment has a Linux counterpart, preserving the learning objective of managing who can do what and testing it as each identity.

A Codespace is a Linux container with passwordless `sudo`, so no extra accounts or billing are needed. Use a disposable Codespace: these commands create users, write under `/srv`, and install a sudoers rule.

| AWS IAM concept | Codespaces (Linux) equivalent |
| --- | --- |
| IAM users (`user-1`, `user-2`, `user-3`) | Linux users created with `useradd` |
| IAM groups (`S3-Support`, `EC2-Support`, `EC2-Admin`) | Linux groups (`s3-support`, `ec2-support`, `ec2-admin`) |
| Managed policy: S3 read-only | Group read permission on `/srv/s3-bucket` (`chown root:s3-support`, `chmod 750/640`) |
| Managed policy: EC2 read-only | Group read permission on `/srv/ec2` (`chown root:ec2-support`, `chmod 750/640`) |
| Inline policy: EC2 describe, start, stop | Sudoers rule allowing `ec2-admin` to run only `/usr/local/bin/ec2-ctl` |
| Add user to group | `usermod -aG <group> <user>` |
| Sign in with the IAM sign-in URL | `sudo -iu <user>` (opens a shell as that user) |
| “Not authorized” error | “Permission denied” or sudo refusal |
| New user starts without permissions | New user belongs only to its private group and cannot read protected folders |

GitHub’s closest equivalent is an organization with teams and repository roles (Read, Write, Admin). It needs several separate GitHub accounts to test properly, so the Linux version is used for this hands-on procedure.

## Requirements

- A free GitHub account and a running Codespace (created as in Experiment 7)
- Terminal access inside the Codespace (the default user has passwordless `sudo`)

## Step-by-step procedure

### Task 1: Create users and confirm they have no permissions

The three users stand in for the pre-created IAM users. The simulated resources are a folder standing in for an S3 bucket and a state file standing in for an EC2 instance.

```bash
sudo useradd -m -s /bin/bash user-1
sudo useradd -m -s /bin/bash user-2
sudo useradd -m -s /bin/bash user-3

id user-1
```

The output shows `user-1` belongs only to its own private group—the same as an IAM user that starts with no permissions and no group membership.

### Task 2: Create groups and attach the “policies”

Create the groups:

```bash
sudo groupadd s3-support
sudo groupadd ec2-support
sudo groupadd ec2-admin
```

Create the simulated S3 bucket and EC2 instance, then assign each protected folder to its group with read-only permissions:

```bash
sudo mkdir -p /srv/s3-bucket /srv/ec2
printf 'quarterly report data\n' | sudo tee /srv/s3-bucket/report.txt
printf 'running\n' | sudo tee /srv/ec2/i-001.state

sudo chown root:s3-support /srv/s3-bucket /srv/s3-bucket/report.txt
sudo chmod 750 /srv/s3-bucket
sudo chmod 640 /srv/s3-bucket/report.txt

sudo chown root:ec2-support /srv/ec2 /srv/ec2/i-001.state
sudo chmod 750 /srv/ec2
sudo chmod 640 /srv/ec2/i-001.state
```

Create an EC2 control script with the allowed actions (describe, start, stop):

```bash
sudo tee /usr/local/bin/ec2-ctl > /dev/null <<'EOF'
#!/bin/bash
case "$1" in
  describe) cat /srv/ec2/i-001.state ;;
  start)    echo running > /srv/ec2/i-001.state; echo "i-001 started" ;;
  stop)     echo stopped > /srv/ec2/i-001.state; echo "i-001 stopped" ;;
  *)        echo "usage: ec2-ctl describe|start|stop" ;;
esac
EOF
sudo chmod 755 /usr/local/bin/ec2-ctl
```

Allow members of `ec2-admin` to run that command as root without a password, and validate the sudoers rule:

```bash
echo '%ec2-admin ALL=(root) NOPASSWD: /usr/local/bin/ec2-ctl' | sudo tee /etc/sudoers.d/ec2-admin
sudo chmod 440 /etc/sudoers.d/ec2-admin
sudo visudo -cf /etc/sudoers.d/ec2-admin
```

> The script accepts only the three hard-coded actions and does not pass user-supplied values to a shell. Keep the sudoers rule limited to this script; do not broaden it to a shell or general-purpose command.

### Task 3: Add users to groups

```bash
sudo usermod -aG s3-support user-1
sudo usermod -aG ec2-support user-2
sudo usermod -aG ec2-admin user-3

getent group s3-support ec2-support ec2-admin
```

Verify that each group lists exactly one member. The numeric group IDs (`<gid>`) will vary:

```text
s3-support:x:<gid>:user-1
ec2-support:x:<gid>:user-2
ec2-admin:x:<gid>:user-3
```

### Task 4: Sign in as each user and test permissions

For `user-1` (S3 Support)—can read the bucket, cannot access EC2:

```bash
sudo -iu user-1
ls /srv/s3-bucket              # report.txt
cat /srv/s3-bucket/report.txt  # quarterly report data
ls /srv/ec2                    # Permission denied
exit
```

For `user-2` (EC2 Support)—can view the instance, cannot change it or read S3:

```bash
sudo -iu user-2
cat /srv/ec2/i-001.state                  # running
echo stopped > /srv/ec2/i-001.state       # Permission denied
sudo -n /usr/local/bin/ec2-ctl stop       # sudo refuses: no matching sudo rule
ls /srv/s3-bucket                         # Permission denied
exit
```

For `user-3` (EC2 Admin)—can view, stop, and start the instance, but cannot read S3:

```bash
sudo -iu user-3
sudo /usr/local/bin/ec2-ctl describe      # running
sudo /usr/local/bin/ec2-ctl stop          # i-001 stopped
sudo /usr/local/bin/ec2-ctl start         # i-001 started
ls /srv/s3-bucket                         # Permission denied
exit
```

### Optional: Revoke access (least privilege in action)

Remove `user-2` from its group and confirm the access disappears in a new login session:

```bash
sudo gpasswd -d user-2 ec2-support
sudo -iu user-2
cat /srv/ec2/i-001.state  # Permission denied
exit
```

### Clean up

Run these commands only in the disposable lab Codespace. The final command removes the lab-created files and sudoers rule:

```bash
sudo userdel -r user-1
sudo userdel -r user-2
sudo userdel -r user-3
sudo groupdel s3-support
sudo groupdel ec2-support
sudo groupdel ec2-admin
sudo rm -rf /srv/s3-bucket /srv/ec2 /usr/local/bin/ec2-ctl /etc/sudoers.d/ec2-admin
```

## Full command reference

```bash
sudo useradd -m -s /bin/bash user-1  # repeat for user-2 and user-3
sudo groupadd s3-support             # repeat for ec2-support and ec2-admin
sudo chown / sudo chmod on /srv/s3-bucket and /srv/ec2
sudo tee /usr/local/bin/ec2-ctl ...  # and create /etc/sudoers.d/ec2-admin
sudo usermod -aG <group> <user>
getent group s3-support ec2-support ec2-admin
sudo -iu <user>                      # test, then exit
sudo gpasswd -d user-2 ec2-support   # optional revoke
```

## Result

Three users and three groups were created in a GitHub Codespace, each user was added to one group, and permissions were verified by signing in as each identity. `user-1` had read-only access to the simulated S3 bucket, `user-2` had read-only access to the simulated EC2 instance, and `user-3` could view, start, and stop it. Each user was denied access outside its assigned permissions. This reproduces the outcome of the AWS IAM experiment—permissions granted through groups, least privilege, and “not authorized” for everything else—without an AWS account.

## Sample viva questions (adapted)

1. What is IAM, and which Linux features correspond to IAM users, groups, and policies in this experiment?
2. Why is it better to attach permissions to a group than to each user individually?
3. What does “least privilege” mean, and how do the `chmod 750/640` settings and sudoers rule demonstrate it?
4. Compare an AWS inline policy with the sudoers rule used for `ec2-admin`. What actions does each allow?
5. Why did `user-2` get “Permission denied” when trying to stop the instance, while `user-3` could do it?
6. What happens to a user’s access when it is removed from a group, and why does the change show up only at the next sign-in?
7. How does an IAM role differ from an IAM user, and what is the nearest Linux idea to temporarily assuming a role?
