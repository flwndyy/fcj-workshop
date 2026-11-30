---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Understand monitoring with metrics, logs, and alarms.
* Set up alarms for AWS resources.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn CloudWatch: metrics, logs, dashboards, and alarms | 11/02/2026 | 11/02/2026 | <https://000008.awsfcaj.com/> |
| 3 | - Learn how to publish logs and custom metrics | 11/03/2026 | 11/03/2026 | <https://000008.awsfcaj.com/> |
| 4 | - **Practice:** CloudWatch lab - create a dashboard | 11/04/2026 | 11/04/2026 | <https://000008.awsfcaj.com/> |
| 5 | - **Practice:** create alarms and notifications for EC2 and RDS | 11/05/2026 | 11/05/2026 | <https://000008.awsfcaj.com/> |
| 6 | - Review and take notes | 11/06/2026 | 11/06/2026 |  |

### Detailed Content:

#### Amazon CloudWatch

* **What was done?**
  + Learned CloudWatch metrics, logs, and alarms.
  + Deployed the lab environment with the `FCJ-CloudWatch-Workshop` CloudFormation stack (5 EC2 instances).
  + Viewed the default EC2 metrics such as CPUUtilization and EBSWriteBytes.
  + Used metric math (`SEARCH`, `SORT`) to query and compare metrics across instances.
  + Viewed the metrics sent by the CloudWatch Agent, such as `mem_used_percent`, `disk_used_percent`, and `procstat_memory_rss`.
  + Set the retention of the `/ec2/linux/var/log/messages` log group to 1 week.
  + Created the `PythonApplicationErrorAlarm` alarm and received notifications through Amazon SNS (confirmed the subscription by email).

**Deploying the lab environment with CloudFormation**

![Figure 8.1. The FCJ-CloudWatch-Workshop CloudFormation stack in CREATE_COMPLETE status](/images/1-Worklog/1.8-Week8/cloudformation-stack.png)

**Viewing EC2 metrics in CloudWatch**

![Figure 8.2. The EBSWriteBytes metric of the EC2 instances](/images/1-Worklog/1.8-Week8/ec2-metric-ebswritebytes.png)

![Figure 8.3. Graph of the CPUUtilization and EBSWriteBytes metrics](/images/1-Worklog/1.8-Week8/ec2-metrics-cpu-ebs.png)

**Querying metrics with Search and metric math**

![Figure 8.4. Using SEARCH to view the disk_used_percent and mem_used_percent metrics](/images/1-Worklog/1.8-Week8/search-disk-mem-used.png)

![Figure 8.5. Using SEARCH together with SORT to get the top 3 instances](/images/1-Worklog/1.8-Week8/math-search-sort-top3.png)

**Metrics from the CloudWatch Agent**

![Figure 8.6. The procstat_memory_rss metric sent by the CloudWatch Agent](/images/1-Worklog/1.8-Week8/cwagent-procstat-memory.png)

**Configuring log group retention**

![Figure 8.7. Updating the retention of the /ec2/linux/var/log/messages log group](/images/1-Worklog/1.8-Week8/log-group-retention.png)

**Creating an alarm and SNS notifications**

![Figure 8.8. The PythonApplicationErrorAlarm alarm was created successfully](/images/1-Worklog/1.8-Week8/python-error-alarm.png)

![Figure 8.9. The SNS subscription was confirmed](/images/1-Worklog/1.8-Week8/sns-subscription-confirmed.png)

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

### Week 8 Achievements:

* Understood CloudWatch metrics, logs, and alarms.
* Deployed the lab environment with CloudFormation and viewed the default EC2 metrics.
* Used Search and metric math to query and compare metrics across instances.
* Viewed the metrics sent by the CloudWatch Agent (memory, disk, and processes).
* Configured log group retention to control log storage cost.
* Created a log-based alarm and received notifications through Amazon SNS.
