# Automated-AWS-billing-alert-via-Ansible-AWS-CLI

Automated billing alert setup on AWS using **Ansible** and **AWS CLI**.
This project configures an SNS topic, subscribes your email, and sets up a CloudWatch alarm to notify you when billing exceeds a defined threshold.

---

## 🚀 Features
- ✅ Ansible automation of AWS Billing Alert
- 📬 SNS Topic creation and Email subscription
- 💰 CloudWatch Billing Alarm configuration
- 🧩 Parameterized with `vars.yml`
- 🔒 Safe: No credentials pushed

---

## 🛠️ Technologies Used
- **Ansible** (Infrastructure Automation)
- **AWS CLI** (Command-line interaction)
- **SNS** (Notification system)
- **CloudWatch** (Billing metrics)

---

## 📁 Folder Structure
```bash
ansible-aws-billing-alert/
├── billing-alert.yml       # Main Ansible Playbook
├── vars.yml                # Threshold, email, region variables
├── .gitignore              # To ignore sensitive files like .pem, credentials
├── README.md               # Project explanation

```

---

## 🧪 Sample Run

```bash
ansible-playbook billing-alert.yml
```

You can also simulate alerts by:
```bash
aws sns publish \
  --topic-arn arn:aws:sns:us-east-1:xxxxxxxxxxxx:billing-alert-topic \
  --message "⚠️ ALERT: Your AWS bill has crossed $10!" \
  --region us-east-1
```

---

## 🔐 .gitignore (Important)
```bash
*.pem
*.aws/
*.ini
*.log
```

---

## 💡 Use Cases
- DevOps cost monitoring automation
- Infrastructure-as-Code for alerting
- Part of a larger FinOps pipeline

---

## 🙌 Author
**Vinay**, aspiring Cloud & DevOps Engineer 💻☁️  
**Portfolio**: [www.vincloudops.tech]  
**Project**: #Day14 of #30Days30Projects30Learnings

## 🧠 Learnings
> “Automation doesn't just save time — it builds trust in systems.”

---
