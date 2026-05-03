# AWS Cloud Security Monitoring System

## Overview
This project implements a cloud security monitoring and automated response system using AWS services. It detects sensitive secret access and triggers real-time alerts and automated remediation actions.

---

## Architecture

The system uses:

- AWS CloudTrail for logging API activity
- Amazon CloudWatch for metric filtering and alarms
- Amazon EventBridge for event-driven detection
- AWS Lambda for automated response (kill-switch)
- Amazon SNS for real-time email notifications
- AWS Secrets Manager for storing sensitive credentials

---

## Workflow

1. User accesses secret (GetSecretValue)
2. CloudTrail logs the event
3. CloudWatch/EventBridge detects access
4. SNS sends alert notification
5. Lambda automatically revokes user permissions

---

## Key Features

- Real-time threat detection
- Automated incident response
- Least privilege enforcement
- Cloud-native security monitoring

---

## Screenshots

<img width="3840" height="2160" alt="Screenshot 2026-05-03 071520" src="https://github.com/user-attachments/assets/71bd1b2b-addc-4804-98c5-23099e6601a6" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 070716" src="https://github.com/user-attachments/assets/128b9eca-9546-4ca8-a13c-5dc434d7ed2a" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 064619" src="https://github.com/user-attachments/assets/ac31f984-aa7b-44b5-8637-197d470865c7" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 083755" src="https://github.com/user-attachments/assets/0c570322-ff2c-4bd1-9e18-7bedcc3613de" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 080911" src="https://github.com/user-attachments/assets/ec04961f-93d5-46ce-b58b-247051dac6a8" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 073756" src="https://github.com/user-attachments/assets/31099ffc-39dd-4148-89b8-9c275855d4a4" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 073433" src="https://github.com/user-attachments/assets/2c92a38b-964e-446d-b035-43d18c5ffa94" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 073422" src="https://github.com/user-attachments/assets/f3c72b23-dd1f-4c21-9fe5-45f6a6c61b7e" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 072358" src="https://github.com/user-attachments/assets/747abdd3-0286-44a2-9e9d-a2098405f72a" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 072317" src="https://github.com/user-attachments/assets/38480d91-17a8-4c95-8fda-2bdfe3a5686c" />
<img width="3840" height="2160" alt="Screenshot 2026-05-03 071555" src="https://github.com/user-attachments/assets/8f26dbe0-0688-4574-93d2-335fda964091" />


---

## Security Outcome

The system successfully detects unauthorized access attempts and automatically disables compromised IAM users.

---

## Tools Used

- AWS CloudTrail
- AWS CloudWatch
- AWS EventBridge
- AWS Lambda
- AWS SNS
- AWS IAM
