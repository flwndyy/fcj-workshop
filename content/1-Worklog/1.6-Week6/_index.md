---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Understand S3 storage: buckets, objects, storage classes, and access control.
* Practice S3 with bucket policies and versioning.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn S3: buckets, objects, and storage classes | 10/19/2026 | 10/19/2026 | <https://000057.awsfcaj.com/> |
| 3 | - Learn bucket policies, access control, and versioning | 10/20/2026 | 10/20/2026 | <https://000057.awsfcaj.com/> |
| 4 | - **Practice:** S3 lab - create a bucket and upload objects | 10/21/2026 | 10/21/2026 | <https://000057.awsfcaj.com/> |
| 5 | - **Practice:** configure bucket policy and access from EC2 | 10/22/2026 | 10/22/2026 | <https://000057.awsfcaj.com/> |
| 6 | - Review and take notes | 10/23/2026 | 10/23/2026 |  |

### Detailed Content:

#### Amazon S3

* **What was done?**
  + Learned S3 concepts: buckets, objects, keys, and the durability model.
  + Learned bucket policies and Block Public Access.
  + Created a bucket and uploaded objects from the console and the CLI.
  + Configured a bucket policy following the lab.
  + Accessed the bucket from EC2 through the IAM role.

**Creating the S3 bucket**

![Figure 6.1. The doc-example-bucket-111-fmucfcaj bucket was created successfully](/images/1-Worklog/1.6-Week6/s3-bucket-created.png)

**Uploading an object**

![Figure 6.2. The test.html file was uploaded to the bucket successfully](/images/1-Worklog/1.6-Week6/s3-upload-succeeded.png)

**Accessing the object**

![Figure 6.3. Accessing the test.html file in the bucket from the browser](/images/1-Worklog/1.6-Week6/s3-object-access.png)

* **Challenges encountered & solutions:**
  + Could not use CloudFront because the account has not been verified, and the support case did not help.

    ![Figure 6.4. Error: the account must be verified before adding CloudFront resources](/images/1-Worklog/1.6-Week6/cloudfront-verify-error.png)

---

### Week 6 Achievements:

* Understood S3 concepts: buckets, objects, storage classes, and the durability model.
* Created a bucket, uploaded objects, and managed them from the console and the CLI.
* Configured bucket policies and blocked public access.
* Enabled versioning and understood how it protects against accidental deletion.
* Accessed S3 from an EC2 instance using the IAM role.
