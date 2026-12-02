# AWS Server Monitoring – CloudWatch Alarm & IAM Setup

Course-end project for the **AWS Cloud Technical Essentials** module (Simplilearn Cloud Architect Masters Program).

**Scenario:** Heaven Classics runs a Windows server on EC2. The monitoring team needs to watch CPU performance, get alerted by email, and give an employee administrator access.

## What I built

| Task | Description | Status |
|---|---|---|
| 1 | Launch an EC2 instance (`HeavenClassics-Server`, t3.micro, Windows Server) and observe the CPU utilization graph in CloudWatch | Completed |
| 2 | CloudWatch alarm `HC-Low-CPU-Alarm`: CPUUtilization < 3% for 3 consecutive 5-minute periods, notifying `HCMonitor@HeavenClassics.com` via SNS topic `HC-CPU-Alerts` | Completed |
| 3 | IAM group `Administrator-Group` with `AdministratorAccess` | Group created; policy attach denied by the lab sandbox |
| 4 | IAM user `heaven-admin-john` added to the group | User created; console password and group membership denied by the lab sandbox |

> **Note:** Tasks 3 and 4 were partly blocked by an organization-level service control policy in the training sandbox (explicit deny on `iam:AttachGroupPolicy`, `iam:AttachUserPolicy`, `iam:CreateLoginProfile`, `iam:AddUserToGroup`). The error screenshots are included.

## Alarm configuration

- Namespace / metric: `AWS/EC2` → `CPUUtilization`
- Statistic: Average, period 5 minutes
- Condition: Lower than 3, datapoints to alarm 3 out of 3
- Action: In alarm → SNS topic `HC-CPU-Alerts` → email subscription

## Repository contents

- `AWS_Server_Monitoring_Writeup.docx` – full write-up of the project
- `AWS_Server_Monitoring_Screenshots.pdf` – annotated console screenshots
- `AWS_Server_Monitoring_Source_Code.txt` – AWS CLI equivalent of the console steps

## Skills practised

Amazon EC2 · Amazon CloudWatch metrics & alarms · Amazon SNS · AWS IAM (groups, users, policies) · reading and troubleshooting access-denied errors

## Author

Faheem – [GitHub](https://github.com/5him)
