# 07 – Cloud Computing with AWS

## My setup vs the course

|              | Course                                 | Me                                    |
| ------------ | -------------------------------------- | ------------------------------------- |
| Computer     | Windows                                | Mac (Apple Silicon)                   |
| SSH client   | PuTTY (`.ppk` key)                     | Terminal, built-in `ssh` (`.pem` key) |
| EC2 OS       | CentOS 7 (end of life since June 2024) | CentOS Stream 9 (x86_64)              |
| SSH username | `centos`                               | `ec2-user`                            |
| Region       |                                        | `us-east-1` (N. Virginia)             |

## Contents

1. [What is Cloud Computing](#1-what-is-cloud-computing)
2. [AWS Prerequisites](#2-aws-prerequisites)
3. [AWS Introduction](#3-aws-introduction)
4. [EC2](#4-ec2)
5. [EC2 Demo](#5-ec2-demo)
6. [EBS](#6-ebs)
7. [EBS Demo](#7-ebs-demo)
8. [ELB](#8-elb)
9. [ELB Demo](#9-elb-demo)
10. [CloudWatch](#10-cloudwatch)
11. [CloudWatch Demo](#11-cloudwatch-demo)
12. [RDS](#12-rds)
13. [RDS Demo](#13-rds-demo)

---

## 1. What is Cloud Computing

_Lecture 51_

- **Cloud computing** is renting computing resources (servers, storage, databases, networking) over the internet, **on demand**, and paying only for what you use.
- Instead of buying and maintaining your own hardware, a provider like AWS runs the data centers and you create resources in minutes.

**Main benefits:**

| Benefit       | Meaning                                             |
| ------------- | --------------------------------------------------- |
| On demand     | Create and delete resources whenever you need them  |
| Pay as you go | Pay only for what you use, no upfront hardware cost |
| Scalable      | Add or remove capacity as demand changes            |
| Global        | Deploy close to users anywhere in the world         |

**Service models:**

| Model                                  | You manage     | Provider manages                        | AWS example            |
| -------------------------------------- | -------------- | --------------------------------------- | ---------------------- |
| **IaaS** (Infrastructure as a Service) | OS, apps, data | Hardware, network, virtualization       | EC2                    |
| **PaaS** (Platform as a Service)       | Apps, data     | Everything underneath, including the OS | Elastic Beanstalk, RDS |
| **SaaS** (Software as a Service)       | Just use it    | Everything                              | Gmail, Zoom            |

> **Note:** General summary added later (no lecture notes taken). Check it against the lecture.

---

## 2. AWS Prerequisites

_Lecture 52_

### Secure the account first

- The **root account** (the email you signed up with) has full access to everything, including billing. Use it only for account-level tasks.
- Turn on **MFA** (multi-factor authentication) for the root account.
- For daily work, create an **IAM user** and log in with that instead.

### 1. Create an IAM user

```
IAM → Users → Create user → add the user to a group
```

- Create a group (for example `admins`) with a policy like `AdministratorAccess`, then add the user to it.
- Giving permissions to **groups** rather than individual users is the best practice. Anyone added to the group gets its permissions.
- Note the **sign-in URL** for IAM users (shown on the IAM dashboard). IAM users log in there, not on the root login page.

### 2. Give IAM users access to billing (from the root account)

```
Account → IAM user and role access to Billing information → Edit → Activate IAM Access
```

- By default, even an IAM user with admin permissions **can't see billing**. Only the root account can turn this on.

### 3. Set up a billing alarm (CloudWatch)

```
CloudWatch → Alarms → Create alarm → Select metric → Billing → Total Estimated Charge
→ Create new topic (your email) → Create alarm
```

- The alarm emails you when your estimated charges go over the amount you set.
- **Billing metrics only exist in `us-east-1` (N. Virginia).** Switch the console to that region, or the Billing metric won't appear.
- You may need to turn on **Receive CloudWatch billing alerts** first: Billing and Cost Management → Billing preferences.
- Creating a new topic creates an **SNS** (Simple Notification Service) topic. AWS sends a confirmation email, and you must **click the link to confirm** or you won't get alerts.

### 4. Create a budget

```
Billing and Cost Management → Budgets → Create a budget
```

- Budgets is the easier, newer way to track spending. A **zero-spend budget** or a small monthly budget (for example $5) warns you before costs add up.
- Use both: the budget for planned spending, the CloudWatch alarm as a backup.

### 5. Check your charges

```
Billing and Cost Management → Home → scroll to the bottom → Charges by service
```

- Shows the cost of each service, so you can spot anything you forgot to stop.

### Cost-saving habits

- **Stop or terminate** EC2 instances when you finish a lab.
- Stay within the **Free Tier** (for example `t2.micro` / `t3.micro` instances) where possible.
- Check **all regions** for leftover resources. Resources only show in the region where you created them.

---

## 3. AWS Introduction

_Lecture 53_

### AWS global infrastructure

| Term                                        | What it is                                                                                                                                                                   |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Region**                                  | A geographic area where AWS has a presence, in many countries. Each region is independent, for example `us-east-1` (N. Virginia).                                            |
| **Availability Zone (AZ)**                  | One or more separate **data centers** inside a region. Each region has multiple AZs, for example `us-east-1a`, `us-east-1b`.                                                 |
| **Local Zone**                              | AWS data centers that place compute, storage, database and other services **closer to large population** centers, where there's no full region. Example: Dallas and Houston. |
| **Point of Presence (PoP) / Edge location** | Locations that **cache** content close to users. Used by AWS's **CDN** (content delivery network), **CloudFront**.                                                           |

```
Region (us-east-1)
├── Availability Zone us-east-1a  →  1+ data centers
├── Availability Zone us-east-1b  →  1+ data centers
└── Availability Zone us-east-1c  →  1+ data centers
```

- AZs are isolated from each other (separate power and networking), so running across **multiple AZs** keeps an app up if one data center fails.
- Most resources, like EC2 instances, belong to **one region and one AZ**.

> **My choice:** I use `us-east-1`. There's no AWS region in Texas, and `us-east-1` gets new services first and matches the course.

---

## 4. EC2

_Lecture 54_

### What is EC2?

- **EC2** stands for **Elastic Compute Cloud**.
- EC2 provides a web service API for **provisioning, managing and deprovisioning virtual machines** in the cloud. These virtual machines are called **EC2 instances**.
- "Elastic" means you can scale up or down as needed.

### Key components

| Component                      | What it is                                                                                                                                                               |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **AMI** (Amazon Machine Image) | Provides the information required to launch an instance: the OS and software template (for example Amazon Linux, Ubuntu, CentOS).                                        |
| **Instance type**              | Determines the **hardware** used for your instance: CPU, memory, network (for example `t2.micro` = 1 vCPU, 1 GB RAM).                                                    |
| **EBS** (Elastic Block Store)  | The instance's **virtual hard disk**. Flexible, cost-effective, easy-to-use storage for your instance.                                                                   |
| **Tags**                       | Simple labels made of a **key** and an optional **value** (for example `Name = web01`, `Project = vprofile`). Make it easier to manage, search for and filter resources. |
| **Security Group**             | A **virtual firewall** that controls traffic for one or more instances.                                                                                                  |
| **Key pair**                   | Used to log in securely. EC2 uses **public-key cryptography** to encrypt and decrypt login information.                                                                  |

### Key pairs

- AWS keeps the **public key** on the instance. You download and keep the **private key** (a `.pem` file).
- You can download the private key **only once**, when you create it. Store it safely.
- Before using it on Mac or Linux, restrict its permissions, or SSH will refuse it:

```
chmod 400 my-key.pem
ssh -i my-key.pem ec2-user@<public-ip>
```

- The username depends on the AMI: `ec2-user` (Amazon Linux, CentOS Stream 9), `ubuntu` (Ubuntu), `centos` (CentOS 7).

### Security groups

- A security group acts as a **virtual firewall** that controls the traffic for one or more instances.
- You add **rules** to each security group to **allow** traffic to or from its instances. Rules only allow, there are no deny rules.
- Security groups are **stateful**: if traffic is allowed in, the response is automatically allowed back out, and vice versa.

**Two types of rules:**

| Rule         | Direction                                         | Default                             |
| ------------ | ------------------------------------------------- | ----------------------------------- |
| **Inbound**  | Traffic coming **from outside into** the instance | Nothing allowed until you add rules |
| **Outbound** | Traffic going **from the instance to** outside    | All traffic allowed                 |

**Common inbound rules:**

| Type  | Port | Source                 | Why                                            |
| ----- | ---- | ---------------------- | ---------------------------------------------- |
| SSH   | 22   | My IP                  | Log in to the instance (only from your own IP) |
| HTTP  | 80   | Anywhere (`0.0.0.0/0`) | Public website                                 |
| HTTPS | 443  | Anywhere (`0.0.0.0/0`) | Secure website                                 |

- Never open SSH (22) to `0.0.0.0/0` (the whole internet). Use **My IP**.
- This is where the ports from the networking section come in.

### Best practice: create in this order

1. **Key pair**
2. **Security group**
3. **Launch the instance**, selecting the key pair and security group you created

Creating them first lets you reuse them and keeps their names meaningful, instead of auto-generated ones like `launch-wizard-1`.

### Launching an EC2 instance

```
Choose an AMI → Choose instance type → Configure instance → Add storage
→ Add tags → Configure security group → Review → Launch
```

> **Note:** The current EC2 console shows all these steps on **one "Launch instance" page** instead of separate screens, but the settings are the same.

### Instance states

| State      | Meaning                          | Billed for compute?           |
| ---------- | -------------------------------- | ----------------------------- |
| Running    | Instance is on                   | Yes                           |
| Stopped    | Instance is off, disk (EBS) kept | No (EBS storage still billed) |
| Terminated | Instance deleted                 | No                            |

- **Stop** to pause and keep your data. **Terminate** to delete everything permanently.

---

## 5. EC2 Demo

_Lecture 55_

### Order of steps

```
1. EC2 → Key pairs → Create key pair
2. EC2 → Security Groups → Create security group
3. EC2 → Instances → Launch instances
```

Create the key pair and security group **first**, then pick them when launching (see section 4, best practice).

### 1. Create a key pair

```
EC2 → Network & Security → Key pairs → Create key pair
```

| Setting            | Choose                                                                |
| ------------------ | --------------------------------------------------------------------- |
| Name               | Something meaningful, e.g. `healthapp-dev-nvirg` (project-env-region) |
| Key pair type      | RSA                                                                   |
| Private key format | **.pem** (Mac/Linux, OpenSSH). `.ppk` is only for PuTTY on Windows.   |

- The `.pem` file downloads **once**. Move it somewhere safe right away and lock it down:

```
mv ~/Downloads/healthapp-dev-nvirg.pem ~/.ssh/
chmod 400 ~/.ssh/healthapp-dev-nvirg.pem
```

### 2. Create a security group

```
EC2 → Network & Security → Security Groups → Create security group
```

| Setting | Value                   |
| ------- | ----------------------- |
| Name    | e.g. `healthapp-web-sg` |
| VPC     | Default VPC             |

**Inbound rules:**

| Type | Port | Source                      | Why                     |
| ---- | ---- | --------------------------- | ----------------------- |
| SSH  | 22   | **My IP**                   | Log in from my Mac only |
| HTTP | 80   | Anywhere-IPv4 (`0.0.0.0/0`) | View the website        |

Outbound: leave the default (all traffic allowed).

### 3. Launch the instance

```
EC2 → Instances → Launch instances
```

| Setting                | Choose                                                                                                         |
| ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| Name and tags          | e.g. `Name = healthapp-web01`, `Project = healthapp`                                                           |
| AMI                    | **CentOS Stream 9 (x86_64)** by Amazon Web Services (Marketplace), or Amazon Linux 2023                        |
| Architecture           | **64-bit (x86)**                                                                                               |
| Instance type          | `t2.micro` or `t3.micro` (Free Tier)                                                                           |
| Key pair               | The one from step 1                                                                                            |
| Network settings       | **Select existing security group** → the one from step 2                                                       |
| Storage                | Default 10 GiB gp3 is fine. **Delete on termination = Yes** (Configure storage → Advanced → expand the volume) |
| Termination protection | Leave **Disabled** for labs (Advanced details)                                                                 |
| User data (optional)   | A script that runs on first boot, e.g. to install `httpd` (Advanced details)                                   |

> **AMI tip:** CentOS 7 (used in the course) is end of life, with no updates and offline repos. CentOS Stream 9 uses the same commands as my Vagrant VMs. Check that the Marketplace listing's software charge is **$0.00/hr**.

### 4. Connect with SSH (Mac)

```
ssh -i ~/.ssh/healthapp-dev-nvirg.pem ec2-user@<public-ip>
```

- Username is **`ec2-user`** for CentOS Stream 9 and Amazon Linux (the course's CentOS 7 used `centos`).
- Get the **Public IPv4 address** from the instance's Details tab. It **changes every time you stop and start** the instance.
- First connection asks `Are you sure you want to continue connecting?` → type `yes`.
- Mac has SSH built in, so no PuTTY needed (the course uses PuTTY on Windows).

Then update the system:

```
sudo dnf update -y
```

### 5. Install a web server and test

```
sudo dnf install httpd -y
sudo systemctl enable --now httpd
curl -I localhost
```

Open in the browser: **`http://<public-ip>`**, with **http**, not https. Apache serves port 80 only; `https://` uses port 443, which needs a certificate and isn't set up.

### 6. Clean up after the lab

1. **Terminate** the instance: Instance state → Terminate.
2. Check **EC2 → Elastic Block Store → Volumes** for volumes marked **available** and delete them.
3. Unused security groups and key pairs cost nothing, but delete them if you won't reuse them.

### Troubleshooting (issues I hit)

| Error                                                                    | Cause                                                         | Fix                                                                                       |
| ------------------------------------------------------------------------ | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `Identity file ... not accessible: No such file or directory`            | Wrong path to the `.pem`, so SSH connected with no key        | Use the full path, e.g. `~/.ssh/key.pem`. Find it with `find ~ -name "*.pem" 2>/dev/null` |
| `UNPROTECTED PRIVATE KEY FILE! Permissions 0644 ... too open`            | Key readable by others, so SSH ignores it                     | `chmod 400 key.pem`                                                                       |
| `Permission denied (publickey, ...)`                                     | Wrong username, wrong key, or the key was ignored (see above) | Use `ec2-user`, check the key pair name on the instance's Details tab                     |
| `Connection timed out`                                                   | Security group doesn't allow port 22 from my IP               | Inbound rule: SSH, 22, **My IP** (re-select if my IP changed)                             |
| Browser can't open the site                                              | Used `https://`, or no HTTP rule, or httpd not running        | Use `http://`, add HTTP 80 rule, check `systemctl status httpd`                           |
| `WARNING: connection is not using a post-quantum key exchange algorithm` | Server's SSH is older than my Mac's                           | Harmless, ignore                                                                          |

**Lost the key?** A key pair can't be changed on an existing instance. For a lab, terminate it and launch a new instance with a new key pair.

### Why `chmod 400`

| Value                  | Owner        | Group | Others | `ls -l`      |
| ---------------------- | ------------ | ----- | ------ | ------------ |
| 644 (download default) | read + write | read  | read   | `-rw-r--r--` |
| 400 (required)         | read         | none  | none   | `-r--------` |

The `.pem` is the **private key**: whoever has it can log in. SSH refuses keys that other users could read. (Read = 4, write = 2, execute = 1, added up per group.)

---

## 6. EBS

_Lecture 56_

### What is EBS?

- **EBS** stands for **Elastic Block Store**: **block-based storage**, the virtual hard disk for EC2.
- Used to run the EC2 **operating system** (the root volume) and to store data: databases, files, etc.
- Each volume is placed in a **specific Availability Zone** and **automatically replicated within that AZ** to protect against hardware failure.
- A volume can only attach to an instance **in the same AZ**.
- A **snapshot** is a **backup of a volume**. Snapshots are stored in S3, are incremental (only changes since the last snapshot are saved), and can be used to create new volumes, even in another AZ or region.

### EBS volume types

| Type                         | API name     | Disk | Best for                                             |
| ---------------------------- | ------------ | ---- | ---------------------------------------------------- |
| **General Purpose SSD**      | `gp3`, `gp2` | SSD  | **Most workloads** (default; root volumes, dev/test) |
| **Provisioned IOPS SSD**     | `io2`, `io1` | SSD  | **Large databases**, high-performance I/O            |
| **Throughput Optimized HDD** | `st1`        | HDD  | **Big data & data warehouses**, log processing       |
| **Cold HDD**                 | `sc1`        | HDD  | **File servers**, rarely accessed data (cheapest)    |
| **Magnetic**                 | `standard`   | HDD  | **Backups & archives** (previous generation)         |

- **IOPS** = input/output operations per second, i.e. how many reads/writes the disk can handle.
- Use `gp3` unless you have a specific reason. It's cheaper than `gp2` with the same or better performance.
- HDD types (`st1`, `sc1`) can't be used as a root (boot) volume.

---

## 7. EBS Demo

_Lecture 57_

### Useful commands

| Command    | What it does                                           |
| ---------- | ------------------------------------------------------ |
| `fdisk -l` | List all attached disks and their partitions           |
| `lsblk`    | Show disks and partitions as a tree, with mount points |
| `lsblk -f` | Same, plus filesystem type and UUID                    |
| `df -h`    | Show **mounted** filesystems and their size and usage  |
| `blkid`    | Show the UUID and filesystem type of each partition    |

`fdisk -l` / `lsblk` show every disk, mounted or not. `df -h` shows only what's mounted.

### Lab: add a new disk to an instance

#### 1. Create and attach the volume (console)

```
EC2 → Elastic Block Store → Volumes → Create volume
```

- **Availability Zone must match the instance's AZ** (check the instance's Details tab, e.g. `us-east-1a`).
- Type `gp3`, size e.g. 5 GiB, add a `Name` tag.

```
Select the volume → Actions → Attach volume → select the instance → Attach
```

The volume's state changes from **available** to **in-use**.

#### 2. Find the new disk (instance)

```
lsblk
fdisk -l
```

- The root disk is `xvda` (or `nvme0n1`) and holds `/`, `/boot`, `/boot/efi`. **Don't touch it.**
- The new disk is usually `xvdf` (or `nvme1n1` on newer instance types, even if you chose `/dev/sdf` when attaching), with no partitions or mount points.

> ⚠️ **Always confirm the device name before partitioning or formatting.** Running `fdisk` or `mkfs` on the root disk (`xvda`) wipes the OS.

#### 3. Partition the disk

```
fdisk /dev/xvdf
```

Inside fdisk:

| Key      | Meaning                                                                              |
| -------- | ------------------------------------------------------------------------------------ |
| `n`      | New partition                                                                        |
| `p`      | **Primary** partition (when asked for the partition type)                            |
| Enter ×3 | Accept the defaults: partition number 1, first and last sector (uses the whole disk) |
| `p`      | Print the partition table to check it (at the main prompt)                           |
| `w`      | **Write** the changes and quit                                                       |

This creates the partition `/dev/xvdf1`.

#### 4. Format the partition

```
mkfs.ext4 /dev/xvdf1
```

Creates an **ext4** filesystem on the partition so it can store files.

#### 5. Mount it (temporary)

```
mkdir -p /opt/images
mount /dev/xvdf1 /opt/images
df -h
```

- The mount point folder must exist first (`mkdir -p`).
- `df -h` should show `/dev/xvdf1` **Mounted on** `/opt/images`.
- This mount is **temporary**. It's gone after a reboot.

To unmount:

```
umount /opt/images
```

The command is `umount` (no "n").

#### 6. Mount it permanently (`/etc/fstab`)

```
vi /etc/fstab
```

Add a line with **6 fields**:

```
<device>       <mount point>   <fs type>   <options>   <dump>   <pass>
/dev/xvdf1     /opt/images     ext4        defaults    0        0
```

Safer version, using the UUID (device names can change between reboots) and `nofail` (the instance still boots if the volume is missing):

```
blkid /dev/xvdf1
UUID=<uuid-from-blkid>   /opt/images   ext4   defaults,nofail   0   0
```

Then test **before rebooting**:

```
umount /opt/images
systemctl daemon-reload
mount -a
df -h /opt/images
```

`mount -a` mounts everything in fstab. If it prints no errors and `df -h` shows the volume, the line is correct.

> ⚠️ A broken `/etc/fstab` line can stop the instance from booting. Always test with `mount -a` first.

#### 7. Clean up

On the instance:

```
umount /opt/images
vi /etc/fstab        # remove the /opt/images line
```

In the console:

```
Volumes → select the volume → Actions → Detach volume
Volumes → select the volume → Actions → Delete volume
```

- **Unmount and remove the fstab line first**, then detach. Detaching a mounted volume can corrupt data, and leaving the fstab line can break the next boot.
- Wait for the state to show **available** before deleting.
- Detached volumes still cost money until deleted.

### Troubleshooting (issues I hit)

| Error                                                                         | Cause                                                                  | Fix                                               |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------- |
| `mount: /opt/images: unknown filesystem type 'defaults'`                      | fstab line missing the **fs type** field (only 5 fields)               | Add the type: `... /opt/images ext4 defaults 0 0` |
| `wrong fs type, bad option, bad superblock on /dev/xvda1`                     | Wrong device. `xvda1` is part of the **root disk**, not the new volume | Find the new disk with `lsblk -f` (e.g. `xvdf1`)  |
| `(hint) your fstab has been modified, but systemd still uses the old version` | systemd cached the old fstab                                           | `systemctl daemon-reload`                         |
| Volume not shown in the attach list                                           | Volume and instance are in different AZs                               | Create the volume in the instance's AZ            |

### Lesson learned: broken fstab → instance stuck at 1/2 status checks

**What happened:** I rebooted with a bad line in `/etc/fstab` (`/dev/xvda1 /opt/images ext4 defaults 0 0`). After that, the instance showed **1/2 checks passed**, even after rebooting or stopping and starting it, and SSH didn't work.

**Why (most likely cause):**

1. At boot, Linux mounts everything listed in `/etc/fstab`.
2. The `/opt/images` mount failed, because `xvda1` isn't an ext4 partition (it's part of the root disk).
3. The line had no `nofail`, so systemd treated the mount as required and **stopped the boot in emergency mode**.
4. SSH never started, so the **instance status check** failed.

| Check                 | Result    | Meaning                             |
| --------------------- | --------- | ----------------------------------- |
| System status check   | ✅ Passed | AWS hardware and network are fine   |
| Instance status check | ❌ Failed | The OS inside didn't finish booting |

Rebooting or stopping and starting doesn't help: every boot reads the same broken fstab.

**Confirm it:**

```
EC2 → select the instance → Actions → Monitor and troubleshoot → Get system log
```

Look near the end for `Failed to mount /opt/images`, `Dependency failed for Local File Systems` or `You are in emergency mode`.

**Fix option 1 (lab): replace the instance**

Terminate it, launch a new one, redo the EBS steps with the correct fstab line, and test with `mount -a` before rebooting. Delete any leftover volumes.

**Fix option 2 (keep the instance): rescue the root volume**

1. **Stop** the broken instance.
2. **Detach its root volume.** Note the device name first (instance's Storage tab, e.g. `/dev/xvda` or `/dev/sda1`).
3. **Launch a helper instance in the same AZ** and attach the broken root volume to it as `/dev/sdf`.
4. On the helper, mount it and fix the file:

```
lsblk -f                          # find the large xfs partition on the attached disk
mkdir /rescue
mount -o nouuid /dev/xvdf4 /rescue   # use the partition lsblk shows; nouuid avoids an XFS UUID clash
vi /rescue/etc/fstab              # delete or comment out the bad line
umount /rescue
```

5. Detach the volume from the helper, **reattach it to the original instance with the exact device name from step 2**, and start it.
6. Terminate the helper instance.

**How to prevent it:**

- ✅ Run **`mount -a` before every reboot** after editing `/etc/fstab`.
- ✅ Add **`nofail`** to extra disks (`defaults,nofail`), so a missing or broken volume doesn't block boot.
- ✅ Use the **UUID** from `blkid` instead of device names like `/dev/xvdf1`.
- ✅ Double-check the device with `lsblk -f`: never use the root disk (`xvda` / `nvme0n1`) for a data mount.

---

## 8. ELB

_Lecture 58_

### Why load balancers?

- Applications often run on a **cluster of servers** (several instances running the same app).
- A cluster needs a single **endpoint** for users to connect to. That endpoint is usually a **load balancer**.
- The load balancer **distributes incoming traffic across the backend servers**, so no single server is overloaded, and if one fails, traffic goes to the others.

```
                         ┌──▶  web01 (us-east-1a)
Users ──▶ Load Balancer ─┼──▶  web02 (us-east-1b)
          (one endpoint) └──▶  web03 (us-east-1c)
```

### Load balancer ports

| Port                         | Where                | Meaning                                       | Example                    |
| ---------------------------- | -------------------- | --------------------------------------------- | -------------------------- |
| **Frontend port** (listener) | On the load balancer | The port it listens on for **user requests**  | 80 (HTTP), 443 (HTTPS)     |
| **Backend port**             | On the servers       | The port the **service on the OS** listens on | 80 (Apache), 8080 (Tomcat) |

They don't have to match. For example, users connect to the load balancer on **80**, and it forwards to Tomcat on **8080**.

### Elastic Load Balancing (ELB)

- **Elastic Load Balancing** distributes incoming application or network traffic across multiple **targets**, such as **EC2 instances, containers and IP addresses**, in **multiple Availability Zones**.
- Spreading targets across AZs keeps the app available if one AZ fails.
- AWS manages it: it scales automatically and you don't maintain the load balancer servers.

### The 4 types of load balancers

> **Note:** ELB supports **four** types. Gateway Load Balancer is the newest, and Classic Load Balancer is the old (previous-generation) one.

| Type                                | OSI layer       | Routes based on                                      | Protocols        | Best for                                                          |
| ----------------------------------- | --------------- | ---------------------------------------------------- | ---------------- | ----------------------------------------------------------------- |
| **Application Load Balancer (ALB)** | 7 (Application) | Content of the request: URL path, host name, headers | HTTP, HTTPS      | Websites, web apps, microservices                                 |
| **Network Load Balancer (NLB)**     | 4 (Transport)   | IP address and port                                  | TCP, UDP, TLS    | Very high performance, millions of requests per second, static IP |
| **Gateway Load Balancer (GWLB)**    | 3 (Network)     | IP packets                                           | IP               | Third-party virtual appliances (firewalls, intrusion detection)   |
| **Classic Load Balancer (CLB)**     | 4 and 7         | Application or network level information             | HTTP, HTTPS, TCP | Simple load balancing across EC2 instances (legacy)               |

#### Classic Load Balancer

- Routes traffic based on either **application- or network-level information**.
- Ideal for **simple load balancing** of traffic across multiple EC2 instances.
- **Previous generation.** AWS recommends ALB or NLB for new setups, but it's simple, so courses often start with it.

#### Application Load Balancer

- Routes traffic based on **advanced application-level information**, including the **content of the request**.
- Examples of routing rules:
  - **Path-based:** `/api/*` → API servers, `/images/*` → image servers
  - **Host-based:** `shop.example.com` → shop servers, `blog.example.com` → blog servers
- Sends traffic to **target groups** (groups of instances or containers).

#### Network Load Balancer

- Works at **layer 4 (Transport)** of the OSI model, so it looks only at IPs and ports, not the request content.
- Can handle **millions of requests per second** with very low latency.
- Provides a **static IP** per AZ (you can also assign an Elastic IP). ALB and CLB only give you a DNS name, and their IPs can change.

#### Gateway Load Balancer

- Sends traffic through **virtual appliances** such as firewalls or intrusion detection systems before it reaches the app.
- Not common in beginner labs.

### Key concepts

| Term             | Meaning                                                                                                                                    |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Listener**     | The frontend protocol and port the load balancer listens on (e.g. HTTP:80)                                                                 |
| **Target group** | The group of backend targets (instances, IPs, containers) and their port (ALB / NLB)                                                       |
| **Health check** | The load balancer regularly tests each target (e.g. requests `/` on port 80). Unhealthy targets stop receiving traffic until they recover. |
| **DNS name**     | The address users use, e.g. `my-alb-123456.us-east-1.elb.amazonaws.com`                                                                    |

### Security groups with a load balancer

- The **load balancer's security group** allows users in: HTTP 80 / HTTPS 443 from `0.0.0.0/0`.
- The **instances' security group** should allow the backend port **only from the load balancer's security group**, not from the whole internet. That way users must go through the load balancer.

### Cost

Load balancers are **billed by the hour** while they exist, even with no traffic. **Delete them after the lab** (and the target groups), and terminate the instances behind them.

### Connection to the networking section

| Load balancer | OSI layer (section 06) | Why                               |
| ------------- | ---------------------- | --------------------------------- |
| ALB           | 7                      | Reads HTTP content (paths, hosts) |
| NLB           | 4                      | Uses TCP/UDP ports only           |
| GWLB          | 3                      | Handles IP packets                |

---

## 9. ELB Demo

_Lecture 59_

### Overview of the lab

```
1. Set up one web server instance (httpd + website), enabled at boot
2. Create an AMI (image) from it
3. Launch more instances from the AMI (in different AZs)
4. Create a target group and register the instances
5. Create the load balancer (listener → target group)
6. Test with the load balancer's DNS name
7. Clean up
```

### 1. Prepare the instance: services must survive a reboot

Before creating an image, make sure the services start automatically at boot:

```
sudo systemctl enable httpd
```

- Creating an image **reboots the instance by default** (it's stopped and powered off briefly so the disk snapshot is consistent).
- New instances launched from the AMI also **start from a cold boot**.
- If `httpd` isn't **enabled**, it won't start after the reboot, and the new instances will come up **without the website running**.
- `systemctl start` = start it now. `systemctl enable` = start it at every boot. You need **enable** for an AMI.

### 2. Create an image (AMI)

```
EC2 → Instances → select the instance → Actions → Image and templates → Create image
```

- Give it a name, e.g. `healthapp-web-ami`.
- **No reboot** option: unchecked (default) means AWS reboots the instance for a clean image. Leave it unchecked.
- Wait until the AMI's status is **Available** (EC2 → Images → AMIs).
- An AMI is stored as one or more **EBS snapshots** (EC2 → Elastic Block Store → Snapshots).

### 3. Launch instances from the AMI

Either:

```
EC2 → Images → AMIs → select the image → Launch instance from AMI
```

or:

```
EC2 → Instances → Launch instances → Application and OS Images → My AMIs
```

- Use the same key pair and security group as the original.
- Put instances in **different AZs** (Network settings → Subnet) so the load balancer can survive an AZ failure.
- Each new instance is an exact copy: same OS, `httpd`, website files.

### 4. Create a target group

```
EC2 → Load Balancing → Target groups → Create target group
```

A target group is **required for Application and Network Load Balancers** (not for the Classic Load Balancer, which registers instances directly).

| Setting           | Value                                                |
| ----------------- | ---------------------------------------------------- |
| Target type       | Instances                                            |
| Name              | e.g. `healthapp-web-tg`                              |
| Protocol / Port   | HTTP / 80 (the **backend port** where httpd listens) |
| Health check path | `/` (or a page that exists, e.g. `/index.html`)      |

Then **register the instances** (select them → Include as pending below → Create target group).

### 5. Create the load balancer

```
EC2 → Load Balancing → Load Balancers → Create load balancer → Application Load Balancer
```

| Setting         | Value                                                                   |
| --------------- | ----------------------------------------------------------------------- |
| Name            | e.g. `healthapp-web-alb`                                                |
| Scheme          | Internet-facing                                                         |
| Network mapping | Default VPC, select **at least 2 AZs** (the ones your instances are in) |
| Security group  | A **load balancer SG** allowing HTTP 80 from `0.0.0.0/0`                |
| Listener        | HTTP : 80 → forward to the target group from step 4                     |

**Security groups:** in the **instances'** security group, allow HTTP 80 **from the load balancer's security group** (choose it as the Source). Users then reach the instances only through the load balancer.

### 6. Test it

- Wait for the load balancer state to show **Active**, and the targets to show **healthy** (Target groups → Targets tab).
- Copy the load balancer's **DNS name** and open it with **http**:

```
http://healthapp-web-alb-123456789.us-east-1.elb.amazonaws.com
```

#### Round robin

- The load balancer sends requests to the backend servers **one at a time, in turn**:
  - 1st request → server 1
  - 2nd request → server 2
  - 3rd request → server 1
  - 4th request → server 2, and so on
- This is called **round robin**. It's the ALB's default routing algorithm.
- To **see** it: give each instance a different page, then refresh the DNS name and watch it alternate:

```
echo "<h1>Served by $(hostname)</h1>" | sudo tee /var/www/html/index.html
```

### 7. Clean up (in this order)

1. **Delete the load balancer**: Load Balancers → select → Actions → Delete. ⚠️ Load balancers are **billed by the hour**, even with no traffic, if not covered by the Free Tier.
2. **Delete the target group**: Target groups → select → Actions → Delete.
3. **Terminate the instances.**
4. **Deregister the AMI**: AMIs → select → Actions → Deregister AMI.
5. **Delete its snapshot**: Elastic Block Store → Snapshots → select → Actions → Delete snapshot.

Deregistering an AMI **doesn't delete its snapshot**. The snapshot keeps costing storage until you delete it separately.

### Troubleshooting

| Symptom                                    | Likely cause                                          | Fix                                                                            |
| ------------------------------------------ | ----------------------------------------------------- | ------------------------------------------------------------------------------ |
| Targets **unhealthy**                      | httpd not running, or health check path doesn't exist | `systemctl status httpd`; check the path returns 200 with `curl -I localhost/` |
| Targets unhealthy, httpd running           | Instance SG doesn't allow port 80 from the LB's SG    | Add inbound HTTP 80, Source = LB security group                                |
| `503 Service Temporarily Unavailable`      | No healthy targets in the target group                | Fix the health check issue above                                               |
| DNS name doesn't load                      | Using `https://`, or LB still provisioning            | Use `http://`, wait for **Active**                                             |
| New instances from the AMI have no website | `httpd` wasn't **enabled** before creating the image  | `systemctl enable httpd`, recreate the AMI                                     |

---

## 10. CloudWatch

_Lecture 60_

### What is CloudWatch?

**Amazon CloudWatch** monitors the **performance of your AWS environment** using standard infrastructure metrics.

### Main components

| Component   | What it does                                                                                                |
| ----------- | ----------------------------------------------------------------------------------------------------------- |
| **Metrics** | AWS CloudWatch allows you to **record metrics** for services (e.g. EC2 CPU utilization)                     |
| **Events**  | AWS Events delivers a **near real-time stream of system events** that describe **changes in AWS resources** |
| **Logs**    | Amazon CloudWatch Logs lets you **monitor, store and access your log files** from AWS sources               |

> **Note:** **CloudWatch Events** is now called **Amazon EventBridge**. It's the same service, so you'll see both names.

---

## 11. CloudWatch Demo

_Lecture 61_

### 1. Enable detailed monitoring

```
EC2 → Instances → select the instance → Actions → Monitor and troubleshoot
→ Manage detailed monitoring → Enable → Confirm
```

- **Basic monitoring** (default) sends metrics every **5 minutes**, free.
- **Detailed monitoring** sends metrics every **1 minute**, so graphs update faster during the demo. It's **paid**, so disable it after the lab.

### 2. Generate some load

SSH into the instance, then install `stress` (it's in the EPEL repository):

```
sudo dnf install epel-release -y
sudo dnf install stress -y
```

- **EPEL** (Extra Packages for Enterprise Linux) is an extra repository with packages that aren't in the default CentOS repos.

Run `stress` to push the CPU up:

```
stress -c 1 -t 300
```

- `-c 1` = load 1 CPU core, `-t 300` = run for 300 seconds (5 minutes), then stop.
- Run `stress` with no options to see all its options. Press **Ctrl+C** to stop early.
- Check the load inside the instance with `top` (press `q` to quit).

### 3. Check the metrics

```
CloudWatch → Metrics → All metrics → EC2 → Per-Instance Metrics
```

- Find your instance ID and select **CPUUtilization** to graph it.
- You can also see the graphs on the instance itself: EC2 → select the instance → **Monitoring** tab.
- With detailed monitoring, the CPU spike shows up within a few minutes.

### 4. Set an alarm

```
CloudWatch → Alarms → All alarms → Create alarm → Select metric
→ EC2 → Per-Instance Metrics → select the instance's CPUUtilization → Select metric
```

Then configure:

| Setting            | Example                                                            |
| ------------------ | ------------------------------------------------------------------ |
| Statistic / Period | Average, 1 minute                                                  |
| Condition          | Greater than **60** (%)                                            |
| Notification       | Send to an SNS topic (your email). Confirm the subscription email. |
| Alarm name         | e.g. `healthapp-web01-high-cpu`                                    |

- Run `stress` again: when CPU stays above the threshold, the alarm changes from **OK** to **ALARM** and emails you.
- When the load stops, it goes back to **OK**.

### 5. Clean up

- **Disable detailed monitoring**: Actions → Monitor and troubleshoot → Manage detailed monitoring → uncheck Enable.
- **Delete the alarm** if you don't need it: CloudWatch → Alarms → select → Actions → Delete.
- **Stop or terminate** the instance.

---

## 12. RDS

_Lecture 62_

### What is RDS?

**Amazon RDS** (Relational Database Service) is a **managed, distributed relational database service**. AWS runs the database servers for you.

### Key features

| Feature                                     | Meaning                                                                                                        |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **High availability: Multi-AZ deployments** | RDS keeps a standby copy of the database in another AZ. If the main one fails, it switches over automatically. |
| **Effortless scaling**                      | Increase storage or move to a bigger instance size without rebuilding the database.                            |
| **Read replicas for performance**           | Read-only copies of the database. Apps send read queries to them, which takes load off the main database.      |

### How it fits into an application

```
Users ──▶ Load Balancer ──▶ EC2 instances (app) ──▶ Amazon RDS (database)
                                                     private network (VPC)
```

- The **EC2 instances** run the application. If it needs a database, use **Amazon RDS**.
- Users access the **load balancer**, which sends requests to the EC2 instances. When an instance needs to **read or write data**, it connects to RDS.
- RDS is usually kept in a **private network** inside the **VPC** (Virtual Private Cloud). It can be placed in a public network, but private is the norm, so only the app servers can reach it.
- **AWS handles the maintenance and management** of the database (patching, backups, failover), so you don't need to worry much about the database itself.

---

## 13. RDS Demo

_Lecture 63_

RDS is **Platform as a Service (PaaS)**: you select a database engine, fill out the settings, and AWS gives you an **endpoint** to connect to. No servers to install or manage.

### 1. Create the database

```
Aurora and RDS → Databases → Create database → Full configuration
```

| Setting                    | Choose                                                  |
| -------------------------- | ------------------------------------------------------- |
| Engine                     | MySQL (or MariaDB)                                      |
| Template                   | **Free tier**                                           |
| DB instance identifier     | e.g. `healthapp-db`                                     |
| Master username / password | e.g. `admin` and a password you'll remember             |
| Instance class             | `db.t3.micro` / `db.t4g.micro` (Free Tier)              |
| Connectivity               | Same **VPC** as the EC2 instance, **Public access: No** |

Creation takes a few minutes. Wait for the status **Available**.

### 2. Install the MySQL client on the EC2 instance

```
ssh -i ~/.ssh/<key>.pem ec2-user@<public-ip>
sudo dnf install mariadb -y
```

- `mariadb` is only the **client** (`mysql` command). The database itself runs on RDS.
- The course uses `yum` on CentOS 7. On CentOS Stream 9, `yum` and `dnf` both work.

### 3. Allow the instance to reach the database

```
Databases → select the DB → Connectivity & security → click the VPC security group link
→ Inbound rules → Edit inbound rules
```

Add a rule:

| Type         | Port | Source                                                                         |
| ------------ | ---- | ------------------------------------------------------------------------------ |
| MySQL/Aurora | 3306 | The **EC2 instance's security group** (or its **private IP**, as `x.x.x.x/32`) |

- One of the two is enough. The **security group** is better: it keeps working if the IP changes or you add more instances.
- Use the **private** IP, not the public one: EC2 and RDS talk inside the VPC.

### 4. Connect and test

Copy the **Endpoint** from Connectivity & security, then:

```
mysql -h <endpoint> -u admin -p
```

```
show databases;
```

- `-p` prompts for the password.
- `show databases;` lists the databases, which confirms the connection works. Type `exit` to leave.

### 5. Clean up

```
Databases → select the DB → Actions → Delete
```

- For a lab, **uncheck "Create final snapshot"** and **"Retain automated backups"**, then confirm. Otherwise the snapshot and backups keep costing storage.
- Remove the 3306 inbound rule if you're keeping the security group, and stop or terminate the EC2 instance.

### Troubleshooting

| Symptom                          | Likely cause                                            | Fix                                              |
| -------------------------------- | ------------------------------------------------------- | ------------------------------------------------ |
| `mysql` hangs, then times out    | RDS security group doesn't allow 3306 from the instance | Add the inbound rule in step 3                   |
| `Access denied for user 'admin'` | Wrong username or password                              | Use the master username and password from step 1 |
| `Unknown MySQL server host`      | Endpoint copied wrong, or DB still being created        | Copy the endpoint again, wait for **Available**  |
| `mysql: command not found`       | Client not installed                                    | `sudo dnf install mariadb -y`                    |
