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
