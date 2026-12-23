# 07 – Cloud Computing with AWS

## Contents

1. [What is Cloud Computing](#1-what-is-cloud-computing)
2. [AWS Prerequisites](#2-aws-prerequisites)
3. [AWS Introduction](#3-aws-introduction)
4. [EC2](#4-ec2)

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

- The username depends on the AMI: `ec2-user` (Amazon Linux), `ubuntu` (Ubuntu), `centos` (CentOS).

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
