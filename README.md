# AWS-backup-plan-for-EC2-and-RDS-PROJECT2
Project2- AWS backup implementation for EC2 and RDS

# AWS-backup-plan-for-EC2-and-RDS-PROJECT2
**Student: Shweta Maheshkar (Shwetaa2003) | EC2 Public IP: 98.93.222.212**

### 1. Objective
To protect EC2 and RDS resources using AWS Backup with automated daily backups and on-demand recovery points.

### 2. AWS Services Used
 **EC2**: Project2-webserver (Apache hosted)
 **RDS**: MySQL database-1 (Available)
 **AWS Backup**: Vault project2vault-shweta, Plan project2-plan-shweta
 **IAM**: AWSBackupDefaultServiceRole

## 3. Steps Performed
1. Launched EC2 and hosted sample webpage with test data
2. Created RDS MySQL instance
3. Created Backup Vault and Backup Plan (Daily 5 AM UTC, 7-day retention)
4. Assigned EC2 & RDS via Resource Assignment
5. Ran On-Demand Backup Job
6. Verified Recovery Points (Completed)

## 4. Backup Plan Details
 Plan Name: project2-plan-shweta
 Vault: project2vault-shweta
 Frequency: Daily
 Lifecycle: Delete after 7 days
 Recovery Point: ami-09a395f9e23813ad2 (Completed)

## 5. Screenshots
All 8 required screenshots are available in `/screenshots project2` folder:
1. EC2 Running
2. Apache Webpage (98.93.222.212)
3. RDS Database (database-1)
4. Backup Vault
5. Backup Plan
6. Resource Assignment
7. Backup Jobs
8. Recovery Points

## 6. Challenges Faced
- New AWS console moved Recovery Points under Vaults
- Initially protected resources showed only 1, fixed by re-assigning

## 7. Conclusion
Successfully implemented AWS Backup strategy. EC2 and RDS are now protected with automated daily backups and verified recovery points, ensuring business continuity.
