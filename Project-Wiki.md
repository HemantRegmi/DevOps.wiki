# Project 1
## User Management Policy

### Purpose
To ensure secure and standardized creation, access, and management of Linux users.

### Guidelines
- Only authorized administrators may create or delete users.
- Default password login is disabled; all users must use SSH key-based authentication.
- Each user must be assigned to appropriate groups (e.g., sudo for admins).
- Inactive accounts are reviewed and disabled periodically.
- `/etc/sudoers` must only include specific users with least privilege.
- All login and command execution activities are logged via `auditd`.

### Enforcement
Any deviation from the policy may result in restricted server access.

## Linux Server Hardening Checklist

| # | Task | Status |
|---|-------|--------|
| 1 | Disable root SSH login | ✅ |
| 2 | Enforce SSH key authentication only | ✅ |
| 3 | Configure UFW to allow only SSH | ✅ |
| 4 | Regularly update packages (`apt update && apt upgrade`) | ✅ |
| 5 | Enable auditd logging | ✅ |
| 6 | Set strong password policy (`/etc/login.defs`) | ⬜ |
| 7 | Disable unused services | ⬜ |
| 8 | Verify file permissions for `/etc/ssh/sshd_config` | ✅ |
| 9 | Monitor `/var/log/auth.log` for suspicious activity | ✅ |

✅ = Implemented ⬜ = Pending

# Project 2
## Diagram

A simple diagram showing automation flow:


<img width="368" height="649" alt="image" src="https://github.com/user-attachments/assets/207e0cd7-ac32-4582-9ce0-131470b027cd" />




## How the automation works

- Input Parameters: Script takes source log directory and backup directory.

- Backup Process: Script compresses all log files in the source directory into a timestamped tar.gz archive in the backup directory.

- Logging: Script writes a log entry with the date and status in backup.log.

- Automation: Crontab runs the script automatically at scheduled times (e.g., daily at 2 AM).

## Logs location

- Backup archives: /home/user/log_backups/

- Operation logs: /home/user/log_backups/backup.log

# Project 3
## Example Output
### DNS Lookup
<img width="1107" height="596" alt="Screenshot 2025-10-21 142000" src="https://github.com/user-attachments/assets/c53e99ce-4ecf-4c9b-8bed-2e624f1a1bca" />

### Port Scanning
<img width="645" height="204" alt="Screenshot 2025-10-21 142012" src="https://github.com/user-attachments/assets/8858881d-2c49-4248-b8b2-bb2963e2bf73" />

### Latency Test
<img width="783" height="223" alt="Screenshot 2025-10-21 142024" src="https://github.com/user-attachments/assets/c757e5c2-e55b-439b-81e4-e5ee6032f52d" />

### Http Status
<img width="818" height="205" alt="Screenshot 2025-10-21 142035" src="https://github.com/user-attachments/assets/dd82509e-2a1b-44bf-a516-1f871046922a" />

## Test Scenarios
### broken DNS
<img width="1243" height="296" alt="Screenshot 2025-10-27 125445" src="https://github.com/user-attachments/assets/7f1a73df-fb60-44fe-bf23-30cfe23cb980" />

### firewall block
<img width="764" height="455" alt="Screenshot 2025-10-27 130435" src="https://github.com/user-attachments/assets/797aff83-b3ae-41e3-ac71-7a496d03aee7" />

# Project 4
## Branching Strategy

Objective: Maintain a clean, organized Git workflow that minimizes conflicts and ensures code quality.

Branches:

- main/master: Production-ready code only. Always stable.

- develop: Integration branch for features before they go to main.

- feature/xxx: New features or enhancements. Named feature/feature-name.

- bugfix/xxx: Fixing bugs or issues in develop or main. Named bugfix/bug-name.

- hotfix/xxx: Urgent fixes directly on main. Named hotfix/issue-name.

Workflow:

- Developers create a branch from develop (or main for hotfixes).

- Implement changes in the feature branch.

- Submit a Pull Request (PR) to merge back into develop (or main for hotfixes).

## PR Approval Process

Purpose: Ensure code quality, maintain standards, and review changes.

### Steps to Create a PR

- Push your branch to the remote repository.

- Create a PR targeting the correct branch (develop or main).

- Add a clear description including:

- What was done – Brief summary of changes.

- Why it’s necessary – Reason for the update.

- Screenshots/logs if applicable – Visual evidence or logs to support the change.

- Assign reviewers (typically 1–2 team members).


### Review Process

Reviewers check for:

- Code quality & readability.

- Consistency with project guidelines.

- Potential bugs or logical errors.

- Feedback is provided; changes are requested if needed.

- Developer addresses feedback and pushes updates.

### Merging the PR

Once approved, the PR can be merged.

Merge rules:

- Use Squash and Merge to keep history clean (optional based on team preference).

- Ensure all tests pass and there are no unresolved comments.

## Merge Conflict Resolution

Objective: Resolve conflicts efficiently without breaking code.

Steps:

- Fetch and pull the latest changes from the target branch:
<img width="723" height="71" alt="image" src="https://github.com/user-attachments/assets/7fd6f3f6-6e0f-407b-98c6-96de1fba8ebb" />

- Identify conflict markers in files (<<<<<<, ======, >>>>>>).

- Edit files to manually resolve conflicts:

   💯 Keep the correct code for your changes.

   👍 Remove conflict markers.

- Add resolved files:
 <img width="721" height="37" alt="image" src="https://github.com/user-attachments/assets/d90d14d4-7687-454b-84e3-487301d0aa89" />


- Commit the merge:
 <img width="719" height="37" alt="image" src="https://github.com/user-attachments/assets/0e982804-6219-4e3e-a711-0e5c20584f0b" />


- Push the resolved branch and update the PR.

## Example Commands

<img width="546" height="223" alt="Screenshot 2025-10-21 143225" src="https://github.com/user-attachments/assets/126a017d-004a-498e-b44a-6a75c61322a8" />
<img width="781" height="444" alt="Screenshot 2025-10-21 143235" src="https://github.com/user-attachments/assets/de033d8e-9575-41ed-8e26-9549c86020da" />
<img width="983" height="864" alt="Screenshot 2025-10-21 143905" src="https://github.com/user-attachments/assets/e1e31116-3a6a-4729-b836-dced6aea80c7" />
<img width="993" height="702" alt="Screenshot 2025-10-21 143919" src="https://github.com/user-attachments/assets/88f09bae-f42e-401b-98dc-ee2e2d3a92ac" />

# Project 5
## Overview

Role-Based Access Control (RBAC) ensures that users have access only to the resources necessary for their role. This helps maintain security, enforce least privilege, and simplify user management.

### Key Objectives:

- Limit access based on roles.
- Enforce MFA for privileged users.
- Separate duties between Admin, Developer, and Read-Only users.


## Roles and Permissions

### Admin

- Description: Full access to all AWS resources

- Policies: AdministratorAccess / admin-policy.json

- MFA Required: Yes

### Developer

- Description: Limited creation and modification rights

- Policies: PowerUserAccess / dev-policy.json

- MFA Required: Yes

### Read-Only

- Description: View-only access to resources

- Policies: ReadOnlyAccess / read-only-policy.json

- MFA Required: No

## MFA Enforcement

Multi-Factor Authentication (MFA) adds an extra layer of security for privileged roles.

### Implementation:

- Applied to Admin and Developer roles.

- Users must authenticate using MFA to perform sensitive operations.

- Deny actions if MFA is not present.

Example IAM policy snippet for MFA enforcement:
  
  "Condition": {
    "Bool": {
        "aws:MultiFactorAuthPresent": "true"
    }
  }

# Project 6
## Web server architecture 

<img width="362" height="404" alt="image" src="https://github.com/user-attachments/assets/b49f9569-3ab9-489b-9d04-1fd1b13ca4c5" />


## Launch Walkthrough

1. Prepare user-data script (user-data.sh) with cloud-init commands.

2. Launch EC2 instance:

   - AMI: Ubuntu 22.04 LTS

   - Instance Type: t2.micro

   - Security Group: Allow 22, 80, 443

   - Paste user-data.sh into User data

   - Enable Auto-assign Public IP

3. Wait 1–2 minutes for the instance to initialize.

4. Verify Nginx:

   ssh -i your-key.pem ubuntu@"public-ip"

   sudo systemctl status nginx

   curl -I http://localhost


5. Open browser → http://"public-ip"

   You should see the static site.
## Example Output 
<img width="1919" height="1017" alt="Screenshot 2025-10-28 122147" src="https://github.com/user-attachments/assets/eea6ac52-d25d-406d-b455-23cb447cbdba" />

# Project 7
## Lifecycle Diagram
<img width="475" height="711" alt="image" src="https://github.com/user-attachments/assets/b0676f29-8234-474c-9266-14c9b33567bb" />

## Example Output
<img width="1133" height="242" alt="Screenshot 2025-11-02 204516" src="https://github.com/user-attachments/assets/2ce4a1c8-bc77-4b78-9f0a-ad6e5b992be5" />

## Cost Optimization Strategy


| Feature                   | Purpose                                   | Cost Benefit / Impact                                          |
|----------------------------|-------------------------------------------|----------------------------------------------------------------|
| **Versioning**             | Retains previous versions for recovery    | Prevents accidental data loss                                  |
| **Lifecycle Rules**        | Moves old data to Glacier                 | Glacier costs up to 80% less than S3 Standard                  |
| **Automatic Expiration**   | Deletes outdated logs                    | Frees up unused storage                                        |
| **Compression (tar.gz)**   | Reduces file size before upload           | Cuts storage & transfer cost                                   |
| **IAM Role Access**        | Avoids static credentials                 | Increases security & reduces admin cost                        |

# Project8
## VPC Design Diagram
<img width="538" height="490" alt="image" src="https://github.com/user-attachments/assets/73b2bb40-2baf-4629-834c-6aad16454afd" />
  

          

## Routing Table Explanation

| Route Table | Associated Subnets | Destination | Target | Purpose |
|--------------|-------------------|--------------|---------|----------|
| Public Route Table | Public Subnet 1 & 2 | 0.0.0.0/0 | Internet Gateway (IGW) | Allows public subnets to reach the internet directly |
|  |  | 10.0.0.0/16 | Local | Internal VPC communication |
| Private Route Table | Private Subnet 1 & 2 | 0.0.0.0/0 | NAT Gateway | Allows private subnets to reach internet for updates |
|  |  | 10.0.0.0/16 | Local | Internal communication only |

# Project 9
## Jenkins setup steps
Step-by-step instructions to install and configure Jenkins:

1. Install Jenkins

- On Ubuntu/Debian:

    sudo apt update

    sudo apt install openjdk-11-jdk -y

    wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -

    sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > 

    /etc/apt/sources.list.d/jenkins.list'

    sudo apt update

    sudo apt install jenkins -y



- On Windows: Download Jenkins MSI from [Jenkins official site](https://www.jenkins.io/download/)
 and run installer.

2. Start Jenkins

   sudo systemctl start jenkins
   sudo systemctl enable jenkins


- Access Jenkins at: http://<server-ip>:8080

3. Unlock Jenkins

- Retrieve initial admin password:

  sudo cat /var/lib/jenkins/secrets/initialAdminPassword


- Enter password in Jenkins setup wizard.

4. Install Recommended Plugins

- During setup, choose Install suggested plugins.

5. Create Admin User

- Complete the wizard by creating your first admin user.

## Plugins Used

| Plugin Name       | Version | Purpose                                               |
|------------------|---------|------------------------------------------------------|
| Git Plugin        | Latest  | Integrates Git SCM with Jenkins jobs                |
| Pipeline Plugin   | Latest  | Enables creation of Jenkins pipelines               |
| NodeJS Plugin     | Latest  | Allows Jenkins to run Node.js scripts and npm commands |
| Docker Plugin     | Latest  | For building and deploying Docker containers       |
| Slack Notification| Latest  | Sends build notifications to Slack                 |

## Job Descriptions

### Job: Build-and-Test-Repo

- Purpose: Automates building and testing the repository code.

- Trigger:

  - Git push to main branch

  - Scheduled nightly builds

- Steps:

1. Checkout code from Git repository.

2. Run npm install to install dependencies.

3. Run npm test to execute unit tests.

4. Archive build artifacts.

- Helper Scripts Used:

  - scripts/helper-script1.sh → Cleans previous builds

  - scripts/helper-script2.sh → Deploys artifacts to staging

### Job: Deploy-Repo

- Purpose: Deploys the latest tested build to the staging/production environment.

- Trigger: Manual or pipeline from Build-and-Test-Repo.

- Steps:

1. Pull artifacts from Build-and-Test-Repo.

2. Run deployment script.

3. Send Slack notification on success/failure.