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
