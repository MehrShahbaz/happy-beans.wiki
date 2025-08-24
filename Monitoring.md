# AWS Monitoring, Logging & Alerting Setup Guide
# 🚦 Why Monitoring & Logging is Needed

Our app is running on an **EC2 instance (a virtual server in AWS)**.

- **Without monitoring:**
    - You won’t know if the server is **slow, running out of memory, or crashing** until users complain.
    - If something breaks, you’re stuck guessing.
- **With monitoring & logging:**
    - You **see problems early** (like high CPU, low disk space).
    - You **get notified (email/SMS)** before users complain.
    - You have **logs (history of events)** so you can **debug WHY** something broke.

👉 Monitoring = **health of the system**.
👉 Logging = **history/details of what happened**.
👉 Alerts = **early warning system**.

## 1. Overview

This guide documents the steps for setting up **monitoring, logging, and alerting** in AWS. It is meant for beginners and can be reused by anyone setting up basic observability on AWS EC2 instances.

We will use the following tools/services:

* **Amazon CloudWatch** → Metrics, alarms, and logs
* **Amazon SNS (Simple Notification Service)** → Notifications (email, Slack, SMS, etc.)
* **Prometheus & Grafana (optional, open-source)** → For extended monitoring & dashboards

Visual Checklist / Playbook

Here’s the **flow diagram** of what you need to do for full monitoring + logging setup:

```
               ┌─────────────────────┐
               │   EC2 Instance(s)   │
               └─────────┬───────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
 ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐
 │ CloudWatch  │  │ CloudWatch   │  │ CloudWatch Alarms│
 │  Metrics    │  │   Logs       │  │  (CPU, Disk, Net)│
 └─────┬───────┘  └──────┬───────┘  └──────────┬──────┘
       │                 │                     │
       ▼                 ▼                     ▼
  Enable detailed   Create Log Group     Create SNS Topic
   monitoring       & retention policy   (Email/Slack Alerts)
       │                 │                     │
       └───────────────►└───────────────►─────┘
                         Alerts & Logs Flow
                         when issues occur
```

This ensures:

* **CloudWatch Metrics** → Resource monitoring (CPU, RAM, Disk, Network, Status).
* **CloudWatch Logs** → Application/system logs for debugging.
* **CloudWatch Alarms + SNS** → Notifications when something goes wrong.

---

## 2. Prerequisites

Before starting, ensure you have:

* An **AWS account** with permissions to use CloudWatch, SNS, and EC2.
* At least one **running EC2 instance** (Linux preferred for Prometheus setup).
* IAM permissions to create log groups, CloudWatch alarms, and SNS topics.

---

## 3. Monitoring with CloudWatch

### 3.1 Enable CloudWatch Agent / Detailed Monitoring

1. Go to **EC2 → Instances**.
2. Select your instance → Click **Monitoring tab**.
3. If available, choose **Manage detailed monitoring** → enable.

   * This allows **1-minute metrics** instead of the default 5 minutes.
   * Some features may incur additional costs (AWS will show warnings).

---

### 3.2 View Metrics

1. Go to **CloudWatch → Metrics**.
2. Look for your instance under **EC2 → Per-Instance Metrics**.
3. Common metrics available:

   * **CPUUtilization**
   * **DiskReadOps / DiskWriteOps**
   * **NetworkIn / NetworkOut**

---

## 4. Logging with CloudWatch

### 4.1 Check for Existing Logs

1. Navigate to **CloudWatch → Logs → Log groups**.
2. Search for your EC2 instance or related service (e.g., ALB, Lambda).
3. If none exist → logging is not yet enabled.

### 4.2 Create a Log Group

1. In **CloudWatch Logs**, click **Create log group**.
2. Give it a name (e.g., `/ec2/app-logs`).
3. Set retention policy → e.g., **1 week**.
4. (Optional) Add **tags** for filtering.

---

## 5. Open-Source Logging & Monitoring (Optional)

If CloudWatch logging is restricted or not enabled, you can use **Prometheus** & **Grafana**.

### 5.1 Install Prometheus on EC2

1. SSH into your EC2 instance.
2. Download Prometheus:

   ```bash
   wget https://github.com/prometheus/prometheus/releases/latest/download/prometheus-*.linux-amd64.tar.gz
   tar xvfz prometheus-*.tar.gz
   cd prometheus-*
   ```
3. Edit `prometheus.yml` to point to your local log file or metrics endpoint.

### 5.2 Access Prometheus

* By default, Prometheus runs on **port 9090**.
* Open the browser:

  * `http://<EC2-Public-IP>:9090`
* If blocked, update **EC2 Security Group**:

  * Add inbound rule: **Custom TCP → Port 9090 → Source: My IP**

### 5.3 (Optional) Install Grafana

Grafana can be used to build dashboards and visualize Prometheus data.

---

## 6. Creating Alarms in CloudWatch

### 6.1 Create CPU Utilization Alarm

1. Go to **CloudWatch → Alarms → Create alarm**.
2. Select metric → **EC2 → Per-Instance Metrics → CPUUtilization**.
3. Set condition:

   * Threshold type: **Static**
   * When CPU > **70%** for 5 minutes.
4. Next → choose **SNS topic** for notifications.
5. Name your alarm → e.g., `HighCPU-InstanceID`.
6. Create alarm.

### 6.2 Other Possible Alarms

* **Status Check Failed (System/Instance)**
* **Disk space usage (requires CloudWatch agent)**
* **Error counts in application logs**

---

## 7. Notifications with SNS

### 7.1 Create an SNS Topic

1. Go to **SNS → Topics → Create topic**.
2. Choose **Standard**.
3. Name: `happy-beans-alert`.
4. Add optional tags.
5. Create topic.

### 7.2 Subscribe to SNS Topic

1. Inside your new topic → click **Create subscription**.
2. Protocol: **Email**.
3. Endpoint: enter your email.
4. Check your inbox → confirm subscription.

### 7.3 Connect SNS to CloudWatch Alarms

* When creating/editing an alarm → choose **Send notification to** → select your SNS topic.
* Now you’ll get an email when the alarm is triggered.

---

## 8. Summary of What Was Done

* Explored **CloudWatch metrics** for EC2.
* Enabled **detailed monitoring**.
* Created a **CloudWatch log group** with 1-week retention.
* Discussed **Prometheus setup** for local log monitoring.
* Created an **SNS topic (`happy-beans-alert`)** and email subscription.
* Created a **CloudWatch alarm for CPU > 70%** tied to SNS.

---

## 9. Next Steps (To Do)

* Install and configure **Prometheus** on EC2.
* Optionally install **Grafana** for dashboards.
* Confirm SNS subscription in email. Create one for slack
* Test by artificially increasing CPU load and verify alarm email is received.
* Extend alarms to logs (e.g., error count thresholds).
* Document **troubleshooting steps** (e.g., if logs aren’t appearing in CloudWatch).

---

## 10. Learning Resources

* [[AWS CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/index.html)](https://docs.aws.amazon.com/cloudwatch/index.html)
* [[AWS SNS Documentation](https://docs.aws.amazon.com/sns/)](https://docs.aws.amazon.com/sns/)
* YouTube Tutorials:

  * “AWS CloudWatch Basics”
  * “Prometheus & Grafana Setup on AWS”
* Recommended learning path: **AWS basics → Docker basics → DevOps basics**

---



# Step-by-Step Setup Guide (Full Monitoring & Logging)

Here’s a **practical ordered checklist** you can run through:

---


### **Step – Set Up CloudWatch Log Groups**

* Navigate: **CloudWatch → Logs → Log groups → Create log group**
* Name: `/ec2/app-logs`
* Retention: 1 week (adjust if needed).

👉 This is where **system & application logs** will be stored.

---

### **Step – Install CloudWatch Agent on EC2 (for logs & custom metrics)**

SSH into your EC2:

```bash
sudo yum install -y amazon-cloudwatch-agent   # (Amazon Linux)  
# OR  
sudo apt-get install -y amazon-cloudwatch-agent  # (Ubuntu/Debian)
```

Configure agent:

```bash
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

* Select: EC2
* Metrics: CPU, Disk, Memory, Network
* Logs: point to `/var/log/syslog`, `/var/log/messages`, or your app logs.
* Save config & start service:

```bash
sudo systemctl start amazon-cloudwatch-agent
sudo systemctl enable amazon-cloudwatch-agent
```

---

### **Step – Create Alarms in CloudWatch**

Go to **CloudWatch → Alarms → Create Alarm**

Create alarms for:

* **CPU Utilization** → Alarm if >70% for 5 min.
* **Memory Usage** → Needs CloudWatch agent installed.
* **Disk Space % used** → Needs CloudWatch agent.
* **Status Checks** → Alarm if “failed” system/instance check.
* **Network In/Out** → Alarm if very high or zero (depending on app).

---

### **Step – Create SNS Topic for Alerts**

* Go to **SNS → Topics → Create Topic**
* Type: Standard
* Name: `ec2-monitoring-alerts`
* Create Subscription → Protocol: Email → Enter your email
* Confirm subscription from email.

Now all alarms can notify you instantly.

---

### **Step – Test Alerts**

* Stress test EC2:

```bash
sudo apt-get install stress -y
stress --cpu 2 --timeout 300
```

* Wait for CloudWatch alarm → should trigger SNS email.

---

### **Step – (Optional) Add Prometheus + Grafana for Deep Observability**

* Install **Prometheus** → collects metrics.
* Install **Grafana** → dashboards + visualizations.
* Open Grafana → `http://<EC2_IP>:3000`
* Create custom dashboards → e.g., CPU, app latency, request counts.

---

After this setup:

* You’ll get **metrics** in CloudWatch.
* You’ll have **logs stored centrally**.
* You’ll get **alerts via email**.
* You can debug easily when something breaks.

---