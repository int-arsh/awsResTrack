# AWS Resource Tracker

A fully automated AWS resource monitoring solution that tracks your AWS account's daily usage and sends comprehensive reports via email.

##  Overview

AWS Resource Tracker is an automation workflow that monitors key AWS resources in your account and delivers daily usage reports directly to your inbox. It leverages GitHub Actions for scheduling, AWS CLI for data collection, and Node.js for email formatting and delivery.

**Monitored Resources:**
- S3 Buckets
- EC2 Instances
- Lambda Functions
- IAM Users

##  Features

-  **Automated Daily Reports** - Runs automatically every day at 6 AM UTC (configurable)
-  **Email Notifications** - Beautifully formatted HTML email reports
-  **Secure** - Uses GitHub Secrets for sensitive credentials
-  **Easy Setup** - Simple configuration with GitHub Actions
-  **Detailed Insights** - Structured output for S3, EC2, Lambda, and IAM resources
-  **Rich Formatting** - Clean, readable HTML email templates

##  Sample Report

Here's an example of the daily email report you'll receive:

![Daily AWS Usage Report](assets/awsresourcetrackerimg1.png)

The report includes:
- **S3 Buckets** - All S3 buckets in your account with creation dates
- **EC2 Instances** - Instance IDs, states, and public IP addresses
- **Lambda Functions** - Function names and their runtime environments
- **IAM Users** - User names and IDs for access management

##  Project Structure

```
awsResTrack/
├── .github/
│   └── workflows/
│       └── daily_usage.yaml          # GitHub Actions workflow
├── scripts/
│   └── sendEmail.js                  # Email formatting and delivery
├── assets/
│   └── awsresourcetrackerimg1.png    # Sample email screenshot
├── resourceTracker.sh                # AWS CLI resource query script
├── package.json                      # Node.js dependencies
└── README.md                         # This file
```

##  Setup Instructions

### Prerequisites

- GitHub repository with Actions enabled
- AWS Account with CLI credentials
- Gmail account with App Password (for email sending)

### Step 1: Clone & Configure Repository

```bash
git clone <your-repo-url>
cd awsResTrack
```

### Step 2: Set Up GitHub Secrets

Navigate to your GitHub repository settings and add the following secrets:

| Secret Name | Description |
|-------------|-------------|
| `AWS_ACCESS_KEY_ID` | Your AWS access key ID |
| `AWS_SECRET_ACCESS_KEY` | Your AWS secret access key |
| `AWS_REGION` | Your default AWS region (e.g., `us-east-1`) |
| `EMAIL_USER` | Gmail address for sending reports |
| `EMAIL_PASS` | Gmail App Password (not your regular password) |
| `RECEIVERS_EMAIL` | Email address to receive reports |

**How to generate a Gmail App Password:**
1. Enable 2-Step Verification on your Google Account
2. Visit [App Passwords](https://myaccount.google.com/apppasswords)
3. Select "Mail" and "Windows Computer"
4. Copy the generated 16-character password
5. Use this password as `EMAIL_PASS` in GitHub Secrets

### Step 3: Customize the Schedule (Optional)

Edit [.github/workflows/daily_usage.yaml](.github/workflows/daily_usage.yaml):

```yaml
on:
  schedule:
    - cron: "0 6 * * *"  # Change this cron expression
  workflow_dispatch:      # Allows manual trigger
```

**Common cron patterns:**
- `0 6 * * *` - Every day at 6 AM UTC
- `0 9 * * MON` - Every Monday at 9 AM UTC
- `*/6 * * * *` - Every 6 hours
- `0 0 * * *` - Daily at midnight UTC

### Step 4: Test Manually

Trigger the workflow manually to test:
1. Go to your GitHub repository
2. Click **Actions** tab
3. Select **Daily AWS Usage Tracker** workflow
4. Click **Run workflow** → **Run workflow**

##  How It Works

```
┌─────────────────────────────────────────────────────────────┐
│ GitHub Actions Trigger (Daily or Manual)                    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ Setup AWS Credentials                                       │
│ (from GitHub Secrets)                                       │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ Execute resourceTracker.sh                                  │
│ ├─ List S3 Buckets                                          │
│ ├─ Describe EC2 Instances                                   │
│ ├─ List Lambda Functions                                    │
│ └─ List IAM Users                                           │
│ Output → resource_usage.log                                 │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ Process & Format Report (sendEmail.js)                      │
│ ├─ Parse log file                                           │
│ ├─ Generate HTML with styling                               │
│ └─ Format sections (S3, EC2, Lambda, IAM)                   │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ Send Email via Gmail SMTP                                   │
│ (Recipient: RECEIVERS_EMAIL)                                │
└─────────────────────────────────────────────────────────────┘
```

##  Script Details

### resourceTracker.sh

Bash script that queries AWS resources using the AWS CLI:

- **S3 Buckets:** `aws s3 ls`
- **EC2 Instances:** Describes instances with Instance ID, State, and Public IP
- **Lambda Functions:** Lists functions with name and runtime
- **IAM Users:** Lists users with username and user ID

Uses `set -x` for debug mode to show each command being executed.

### sendEmail.js

Node.js script that:
- Reads the log file generated by `resourceTracker.sh`
- Parses output into sections
- Generates clean HTML with styling
- Sends email via Gmail SMTP using Nodemailer

##  Security Best Practices

1. **Never commit secrets** - Always use GitHub Secrets, not hardcoded values
2. **Use App Passwords** - Don't use your main Gmail password
3. **Limit IAM permissions** - Create an IAM user with only necessary permissions:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "s3:ListAllMyBuckets",
           "ec2:DescribeInstances",
           "lambda:ListFunctions",
           "iam:ListUsers"
         ],
         "Resource": "*"
       }
     ]
   }
   ```
4. **Rotate credentials regularly** - Update AWS credentials periodically

##  Troubleshooting

### Email not being sent
- Check GitHub Secrets are configured correctly
- Verify Gmail App Password is used (not regular password)
- Check "Less secure app access" is enabled if using regular Gmail password
- Review workflow logs in GitHub Actions for error messages

### AWS resources not showing
- Verify AWS credentials have necessary permissions
- Check AWS region is correct in `AWS_REGION` secret
- Ensure AWS CLI is installed on the runner (handled by setup action)

### Workflow not triggering
- Verify cron expression is valid
- Check GitHub Actions is enabled in repository settings
- Manual trigger should work if scheduled trigger doesn't

##  Logs

- **Workflow logs:** View in GitHub Actions tab of your repository
- **AWS output:** Captured in `resource_usage.log` during workflow execution

##  Learning Resources

- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Nodemailer Documentation](https://nodemailer.com/)
- [Cron Expression Syntax](https://crontab.guru/)


