Amazon GuardDuty

- Intelligent Threat detection service that detects malicious activity in your AWS accounts
- Uses AI, Machine Learning, anomaly detection, malicious file discovery...
- Examples: compromised AWS credentials, data exfiltration, crypto-mining activity...
- One click to enable (30 days trial), no need to install software
- When enabled, GuardDuty, it starts analyzing foundational data sources:
  - CloudTrail Management Events – unusual API calls, unauthorized deployments...
  - VPC Flow Logs – anomalous traffic, unusual IP addresses...
  - Route 53 DNS Query Logs – compromised EC2 instances sending encoded data within DNS queries
- Extended Threat Protection – detects multi-stage attacks that spans multiple data sources and AWS resources (automatically enabled when you enable GuardDuty)
- Can protect against compromised instances (malware, crypto-mining, suspicious network behavior, compromised AWS credentials...)

Amazon GuardDuty – Findings Types

- EC2 Finding Types
  - UnauthorizedAccess:EC2/SSHBruteForce, CryptoCurrency:EC2/BitcoinTool.B!DNS
- IAM Finding Types
  - Stealth:IAMUser/CloudTrailLoggingDisabled, Policy:IAMUser/RootCredentialUsage
- Kubernetes Audit Logs Finding Types
  - CredentialAccess:Kubernetes/MaliciousIPCaller
- Malware Protection Finding Types
  - Execution:EC2/SuspiciousFile, Execution:ECS/SuspiciousFile
- RDS Protection Finding Types
  - CredentialAccess:RDS/AnomalousBehavior.SuccessfulLogin
- S3 Finding Types
  - Policy:S3/AccountBlockPublicAccessDisabled, PenTest:S3/KaliLinux

  Amazon GuardDuty – Findings Automated Response

- Findings are potential security issue for malicious events happening in your AWS account
- Automate response to security issues revealed by GuardDuty Findings using EventBridge
- Send alerts to SNS (email, Lambda, Slack, Chime, ...)

Diagram:
- GuardDuty → (finding) → EventBridge
- EventBridge → (trigger) → SQS, SNS, Lambda
- SNS → (invoke) → HTTP (e.g. Slack)
