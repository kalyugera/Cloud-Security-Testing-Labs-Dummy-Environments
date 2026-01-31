# Cloud Security Testing Labs & Dummy Environments
## AWS, Azure, and GCP Practice Environments

---

## 🎯 Purpose
These are intentionally vulnerable cloud environments designed for:
- Learning cloud security concepts
- Practicing penetration testing
- Understanding cloud misconfigurations
- Training security professionals
- CTF (Capture The Flag) challenges

⚠️ **IMPORTANT:** Only test on these authorized environments. Never test on production systems without explicit permission.

---

## AWS Security Testing Labs

### 1. **CloudGoat by Rhino Security Labs**
- **Type:** Vulnerable by Design AWS Environment
- **URL:** https://github.com/RhinoSecurityLabs/cloudgoat
- **Description:** Deliberately insecure AWS infrastructure deployment tool
- **Features:**
  - Multiple scenarios (IAM privilege escalation, Lambda privilege escalation, EC2 SSRF)
  - Terraform-based deployments
  - Scenarios: ~15+ different attack scenarios
  - Self-hosted in your own AWS account
- **Cost:** Uses your AWS account (minimal costs, can use free tier)
- **Scenarios Include:**
  - IAM privilege escalation
  - S3 bucket exploitation
  - Lambda function vulnerabilities
  - EC2 SSRF attacks
  - RDS snapshot exposure
  - CodeBuild secrets extraction

### 2. **Damn Vulnerable Cloud Application (DVCA)**
- **Type:** Intentionally vulnerable serverless application
- **URL:** https://github.com/m6a-UdS/dvca
- **Description:** AWS serverless application with multiple vulnerabilities
- **Features:**
  - Lambda functions, API Gateway, DynamoDB
  - Multiple vulnerability types
  - Real-world scenario simulation
- **Focus Areas:**
  - Serverless security
  - API security
  - NoSQL injection
  - IAM misconfigurations

### 3. **Flaws.cloud**
- **Type:** Online CTF-style AWS security challenges
- **URL:** http://flaws.cloud/ and http://flaws2.cloud/
- **Description:** Interactive AWS security challenges hosted by Summit Route
- **Features:**
  - Free, hosted environment (no AWS account needed)
  - Progressive difficulty levels
  - Teaches AWS-specific vulnerabilities
- **Learning Topics:**
  - S3 bucket misconfigurations
  - AWS credentials exposure
  - IAM policy issues
  - EC2 metadata service exploitation
  - Snapshot/AMI security

### 4. **AWSGoat by INE**
- **Type:** Vulnerable AWS infrastructure
- **URL:** https://github.com/ine-labs/AWSGoat
- **Description:** Multi-module vulnerable AWS environment
- **Features:**
  - Modular vulnerable applications
  - CI/CD pipeline vulnerabilities
  - Web application + infrastructure vulnerabilities
- **Modules:**
  - Blog application with XSS, SQLi
  - S3 misconfigurations
  - Lambda security issues
  - IAM privilege escalation

### 5. **AWS Workshop - Security**
- **Type:** Official AWS hands-on labs
- **URL:** https://workshops.aws/categories/Security
- **Description:** AWS-provided security workshops
- **Features:**
  - Free, guided tutorials
  - Uses AWS Event Engine or your account
  - Various security topics
- **Topics:**
  - GuardDuty threat detection
  - AWS WAF implementation
  - Security automation
  - Incident response

### 6. **Sadcloud**
- **Type:** Terraform templates for vulnerable AWS resources
- **URL:** https://github.com/nccgroup/sadcloud
- **Description:** Creates insecure AWS infrastructure for testing
- **Features:**
  - Quick deployment via Terraform
  - Multiple misconfiguration types
  - Scanner testing (ScoutSuite, Prowler)

### 7. **AWS Well-Architected Labs - Security**
- **Type:** Official AWS educational labs
- **URL:** https://wellarchitectedlabs.com/security/
- **Description:** Best practices and security implementation labs
- **Free:** Yes, uses AWS Free Tier

---

## Azure Security Testing Labs

### 1. **AzureGoat by INE**
- **Type:** Vulnerable Azure infrastructure
- **URL:** https://github.com/ine-labs/AzureGoat
- **Description:** Intentionally vulnerable Azure environment
- **Features:**
  - Multiple modules with different vulnerabilities
  - Azure-specific misconfigurations
  - Web app + infrastructure vulnerabilities
- **Vulnerabilities:**
  - Azure Storage misconfigurations
  - Azure AD issues
  - Key Vault exposure
  - SQL Database vulnerabilities
  - Function App security issues

### 2. **PurpleCloud by DataDog Security Labs**
- **Type:** Azure AD + Azure attack simulation
- **URL:** https://github.com/DataDog/stratus-red-team (supports Azure)
- **Description:** Attack simulation framework for Azure
- **Features:**
  - Adversary emulation
  - Azure AD attack techniques
  - Detection engineering practice

### 3. **Azure Security Lab**
- **Type:** Community-driven vulnerable Azure lab
- **URL:** https://github.com/azurecitadel/azure-security-lab
- **Description:** Hands-on Azure security scenarios
- **Features:**
  - ARM templates for deployment
  - Security Center integration
  - Vulnerability scenarios

### 4. **Microsoft Security Training - Azure**
- **Type:** Official Microsoft Learn paths
- **URL:** https://learn.microsoft.com/en-us/training/browse/?terms=security&products=azure
- **Description:** Guided learning paths with sandboxes
- **Features:**
  - Free Azure sandbox environments
  - No Azure subscription needed
  - Hands-on modules
- **Topics:**
  - Azure Security Center/Defender
  - Azure Sentinel
  - Identity protection
  - Network security

### 5. **Azure Vulnerable Lab by Christophe Tafani-Dereeper**
- **Type:** Misconfigured Azure environment
- **URL:** Search GitHub for "azure vulnerable lab"
- **Description:** Deploy vulnerable Azure resources
- **Focus:**
  - Storage account misconfigurations
  - Azure AD privilege escalation
  - Key Vault security

### 6. **HackTheBox - Cloud Challenges**
- **Type:** Online CTF platform (includes Azure)
- **URL:** https://www.hackthebox.com/
- **Description:** Some challenges involve Azure environments
- **Note:** Requires subscription for full access

---

## GCP Security Testing Labs

### 1. **GCPGoat by INE**
- **Type:** Vulnerable GCP infrastructure
- **URL:** https://github.com/ine-labs/GCPGoat
- **Description:** Intentionally insecure GCP environment
- **Features:**
  - Multiple vulnerable modules
  - GCP-specific misconfigurations
  - Service account exploitation
- **Vulnerabilities:**
  - Cloud Storage misconfigurations
  - Cloud Functions security issues
  - IAM privilege escalation
  - GKE (Kubernetes) vulnerabilities
  - Firestore security rules

### 2. **Thunder CTF**
- **Type:** GCP-focused CTF challenges
- **URL:** https://thunder-ctf.cloud/
- **Description:** Capture-the-flag style GCP security challenges
- **Features:**
  - Hosted GCP challenges
  - Progressive difficulty
  - Real GCP security scenarios
- **Challenge Types:**
  - Cloud Storage enumeration
  - Service account exploitation
  - GKE security
  - Cloud Functions vulnerabilities

### 3. **Kubernetes Goat** (works on GKE)
- **Type:** Vulnerable Kubernetes cluster
- **URL:** https://github.com/madhuakula/kubernetes-goat
- **Description:** Can be deployed on GKE for practice
- **Features:**
  - 25+ scenarios
  - Container security
  - Kubernetes security
  - Can use GKE as backend

### 4. **Google Cloud Skills Boost - Security**
- **Type:** Official Google Cloud training
- **URL:** https://www.cloudskillsboost.google/catalog?keywords=security
- **Description:** Guided labs with temporary GCP environments
- **Features:**
  - Free and paid labs
  - Temporary GCP projects provided
  - No personal GCP account needed
- **Topics:**
  - Security Command Center
  - Cloud Armor
  - VPC Security
  - IAM best practices

### 5. **Damn Vulnerable GCP Application**
- **Type:** Community vulnerable GCP app
- **URL:** Search GitHub for GCP vulnerable applications
- **Description:** Various community projects for GCP security testing
- **Note:** Less mature than AWS/Azure options but growing

---

## Multi-Cloud / General Cloud Security Labs

### 1. **TryHackMe - Cloud Security Rooms**
- **URL:** https://tryhackme.com/
- **Type:** Interactive learning platform
- **Cloud Rooms:**
  - AWS-specific rooms
  - Azure Active Directory
  - General cloud security concepts
- **Cost:** Free tier + Premium subscription

### 2. **PentesterLab - Cloud Badges**
- **URL:** https://pentesterlab.com/
- **Type:** Hands-on exercises
- **Features:**
  - AWS-specific exercises
  - Cloud storage vulnerabilities
  - IAM security
- **Cost:** Subscription required

### 3. **SANS Cloud Security Training Labs**
- **URL:** https://www.sans.org/cyber-security-courses/
- **Type:** Professional training
- **Courses:** SEC488, SEC510 (cloud security)
- **Cost:** Paid courses with included labs

### 4. **A Cloud Guru / Pluralsight**
- **URL:** https://acloudguru.com/
- **Type:** Video training + hands-on labs
- **Features:**
  - Temporary cloud environments provided
  - Guided security labs
  - All three major clouds covered
- **Cost:** Subscription required

### 5. **Stratus Red Team**
- **URL:** https://github.com/DataDog/stratus-red-team
- **Type:** Adversary emulation tool
- **Clouds:** AWS, Azure, GCP, Kubernetes
- **Features:**
  - Attack technique simulation
  - Detection engineering
  - Self-hosted

---

## Tools for Testing Cloud Security

### 1. **ScoutSuite**
- **URL:** https://github.com/nccgroup/ScoutSuite
- **Purpose:** Multi-cloud security auditing
- **Clouds:** AWS, Azure, GCP, Oracle, Alibaba

### 2. **Prowler**
- **URL:** https://github.com/prowler-cloud/prowler
- **Purpose:** AWS, Azure, GCP security assessments
- **Features:** CIS benchmarks, compliance checks

### 3. **CloudSploit**
- **URL:** https://github.com/aquasecurity/cloudsploit
- **Purpose:** Cloud security scanning
- **Clouds:** AWS, Azure, GCP, Oracle

### 4. **Pacu**
- **URL:** https://github.com/RhinoSecurityLabs/pacu
- **Purpose:** AWS exploitation framework
- **Use:** Post-compromise enumeration and exploitation

### 5. **CloudFox**
- **URL:** https://github.com/BishopFox/cloudfox
- **Purpose:** AWS situational awareness
- **Use:** Enumeration and attack path mapping

---

## 🎓 Recommended Learning Path

### Beginner:
1. Start with **Flaws.cloud** (AWS) - no account needed
2. Try **Microsoft Learn** free sandbox (Azure)
3. Use **Google Cloud Skills Boost** (GCP)

### Intermediate:
1. Deploy **CloudGoat** in your AWS account
2. Deploy **AzureGoat** in your Azure subscription
3. Try **Thunder CTF** for GCP
4. Use **TryHackMe** cloud rooms

### Advanced:
1. Full **CloudGoat** scenarios
2. Build custom vulnerable environments
3. Use **Stratus Red Team** for attack simulation
4. Practice with **Pacu** framework
5. Contribute to open-source cloud security projects

---

## 💰 Cost Management Tips

1. **Use Free Tiers:**
   - AWS Free Tier: 12 months free for new accounts
   - Azure Free Account: $200 credit + free services
   - GCP Free Tier: $300 credit + always-free tier

2. **Set Billing Alerts:**
   - Configure budget alerts in all cloud consoles
   - Set spending limits

3. **Clean Up Resources:**
   - Always destroy lab resources after practice
   - Use Terraform destroy or CloudFormation delete
   - Check for orphaned resources (EBS volumes, snapshots)

4. **Use Spot/Preemptible Instances:**
   - For EC2, use spot instances (up to 90% cheaper)
   - For GCP, use preemptible VMs

5. **Automate Shutdown:**
   - Schedule instances to stop during non-use hours
   - Use AWS Instance Scheduler or Azure Automation

---

## ⚖️ Legal & Ethical Considerations

### ✅ DO:
- Test only in environments you own or have explicit permission
- Use dedicated testing accounts (never production)
- Follow cloud provider acceptable use policies
- Learn for defensive security purposes
- Report vulnerabilities responsibly

### ❌ DON'T:
- Test on systems you don't own
- Attack real company infrastructure
- Use techniques learned for malicious purposes
- Violate terms of service
- Ignore billing/spending limits

---

## 📚 Additional Resources

### Documentation:
- AWS Security Documentation: https://docs.aws.amazon.com/security/
- Azure Security Documentation: https://docs.microsoft.com/azure/security/
- GCP Security Best Practices: https://cloud.google.com/security/best-practices

### Communities:
- Reddit: r/cloudsecurity, r/aws, r/AZURE, r/googlecloud
- Discord: Cloud Security Alliance servers
- Twitter: Follow #cloudsecurity hashtag

### Certifications to Consider:
- AWS Certified Security - Specialty
- Azure Security Engineer Associate
- Google Professional Cloud Security Engineer
- (ISC)² CCSP (Certified Cloud Security Professional)

---

## 🔄 Keeping Updated

Cloud security labs are constantly evolving. Check these regularly:
- GitHub trending for new "cloud goat" or "vulnerable cloud" projects
- Conference talks (DEF CON, Black Hat, RSA)
- Cloud provider security blogs
- Security researcher Twitter/blogs

---

**Last Updated:** January 2025
**Maintained for:** Educational and defensive security purposes only
