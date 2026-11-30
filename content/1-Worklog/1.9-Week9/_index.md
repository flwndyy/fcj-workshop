---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Understand caching at the data layer (ElastiCache) and at the edge (CloudFront).
* Practice both services.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn ElastiCache: Redis/Memcached and caching strategies | 11/09/2026 | 11/09/2026 | <https://000061.awsfcaj.com/> |
| 3 | - **Practice:** ElastiCache lab - create a cache cluster and connect from EC2 | 11/10/2026 | 11/10/2026 | <https://000061.awsfcaj.com/> |
| 4 | - Learn CloudFront: distributions, origins, and cache behaviors | 11/11/2026 | 11/11/2026 | <https://000094.awsfcaj.com/> |
| 5 | - **Practice:** CloudFront lab - serve content from S3 | 11/12/2026 | 11/12/2026 | <https://000094.awsfcaj.com/> |
| 6 | - Review and take notes | 11/13/2026 | 11/13/2026 |  |

### Detailed Content:

#### Caching with Amazon ElastiCache and CloudFront

* **What was done?**
  + Learned ElastiCache for Redis and caching strategies.
  + Installed and configured the AWS CLI (`aws configure`) on the computer.
  + Created an ElastiCache subnet group from the console and with the AWS CLI.
  + Created the `my-cluster` Redis cache cluster with the AWS CLI and checked its status in the console.
  + Configured the security group for Redis (port 6379).
  + Used `describe-cache-clusters` to view the node and endpoint information of the cluster.
  + Used Boto3 (Python) to create replication groups in cluster mode disabled and cluster mode enabled.
  + Learned CloudFront: distributions, origins, and edge locations.

**Creating the ElastiCache subnet group**

![Figure 9.1. The elasticache-subnet subnet group was created successfully in the console](/images/1-Worklog/1.9-Week9/elasticache-subnet-group-console.png)

![Figure 9.2. Errors when creating a cache subnet group with the AWS CLI](/images/1-Worklog/1.9-Week9/cli-subnet-group-errors.png)

![Figure 9.3. The mysubnetgroup cache subnet group was created successfully with the AWS CLI](/images/1-Worklog/1.9-Week9/cli-subnet-group-created.png)

**Creating the Redis cache cluster**

![Figure 9.4. Creating the my-cluster cache cluster with the AWS CLI](/images/1-Worklog/1.9-Week9/cli-create-cache-cluster.png)

![Figure 9.5. The list of Redis OSS caches in ElastiCache](/images/1-Worklog/1.9-Week9/redis-caches-list.png)

**Configuring the security group for Redis**

![Figure 9.6. Adding an inbound rule for port 6379 to the security group](/images/1-Worklog/1.9-Week9/security-group-redis-6379.png)

**Viewing the cluster information**

![Figure 9.7. Using describe-cache-clusters to view the node and endpoint information](/images/1-Worklog/1.9-Week9/cli-describe-cache-clusters.png)

**Creating replication groups with Boto3**

![Figure 9.8. Creating a replication group in cluster mode disabled with Python](/images/1-Worklog/1.9-Week9/python-cluster-mode-disabled.png)

![Figure 9.9. Creating a replication group in cluster mode enabled with Python](/images/1-Worklog/1.9-Week9/python-cluster-mode-enabled.png)

![Figure 9.10. Running the UserAndUserGroups.py script](/images/1-Worklog/1.9-Week9/python-user-groups.png)

* **Challenges encountered & solutions:**
  + *(Write the difficulties and how they were solved here.)*

---

### Week 9 Achievements:

* Understood caching at the data layer and caching strategies.
* Installed and configured the AWS CLI on the computer.
* Created an ElastiCache subnet group and a Redis cache cluster from the console and with the AWS CLI.
* Configured the security group for Redis (port 6379) and viewed the cluster endpoint.
* Used Boto3 to create replication groups in cluster mode disabled and enabled.
* Understood CloudFront: distributions, origins, and edge locations.
