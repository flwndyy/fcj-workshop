---
title: "Blog 3: When CloudFront Is Not Yet Available"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# When CloudFront Is Not Yet Available: An Alternative with S3, SSM, and EC2

CloudFront is commonly used to deliver static frontends to users quickly and reliably. In practice, however, CloudFront may not be available yet: permissions may not have been granted, the account may hit a limit, DNS may not be ready, or the cost may not fit the budget.

In that situation, we can still deploy the frontend with a simpler architecture:

**GitHub Actions → Amazon S3 → AWS Systems Manager → EC2 → Nginx → Users**

The key point is that this approach does not treat EC2 as the only place where files are stored. S3 remains the artifact repository, while EC2 only downloads the version to be deployed and serves the website.

## 1. Why Do We Need an Alternative?

CloudFront offers many benefits, such as caching at edge locations, lower latency, and reduced load on the origin. However, a CloudFront rollout can be blocked by:

- No permission yet to create or update a CloudFront Distribution.
- DNS or the HTTPS certificate not yet configured.
- No agreement yet on Origin Access Control with S3.
- Cost or account limits that do not fit.
- The need for a quick deployment option for testing.

In these cases, using EC2 and Nginx is a reasonable interim option. The website can still run over HTTPS, the frontend is still deployed automatically, and a rollback is possible when needed.

## 2. How Does the Alternative Architecture Work?

![CloudFront Fallback: GitHub Actions, Amazon S3, AWS Systems Manager, EC2 with Nginx and HTTPS, and IAM role + OIDC](/images/3-BlogsPosted/cloudfront-fallback/architecture.png)

*Figure 1. Alternative frontend deployment architecture when CloudFront is not yet available.*

Each component has its own role:

- **GitHub Actions:** builds the frontend and creates the release package.
- **Amazon S3:** stores artifacts for each version.
- **IAM OIDC:** lets GitHub Actions obtain temporary permissions without storing access keys.
- **AWS Systems Manager:** sends deployment commands to EC2 without opening SSH.
- **EC2:** downloads the artifact, verifies the checksum, and extracts the new version.
- **Nginx:** serves the HTML, CSS, and JavaScript files.
- **`current` symlink:** points to the frontend version currently being served.

The S3 bucket should stay private. End users do not need direct access to it. EC2 uses an IAM Instance Profile to download artifacts from S3.

## 3. The Frontend Deployment Flow

**Step 1: GitHub Actions builds the frontend**

The workflow installs dependencies and runs the build to produce a static output directory, for example `out`.

**Step 2: Package the artifact**

The `out` directory is packaged into `frontend.tar.gz`, and a checksum file `frontend.tar.gz.sha256` is generated. The checksum confirms that the file downloaded on EC2 is complete and unchanged.

**Step 3: Upload to S3**

The artifact is stored under its own release ID:

```text
frontend/releases/<release-id>/frontend.tar.gz
frontend/releases/<release-id>/frontend.tar.gz.sha256
```

The release ID should include the commit SHA, the GitHub Run ID, and the Run Attempt, so that two deployments of the same commit do not overwrite each other.

**Step 4: Call AWS Systems Manager**

GitHub Actions uses an IAM Role through GitHub OIDC to send an SSM Run Command to the correct EC2 instance. No long-lived access key needs to be stored in GitHub, and no SSH port needs to be opened to the Internet.

**Step 5: EC2 verifies and deploys**

EC2 will:

- Download the artifact from S3.
- Download the checksum file.
- Run `sha256sum -c`.
- Extract into a new release directory.
- Grant read permission to Nginx.
- Create the `current.next` symlink.
- Switch the symlink to `current`.
- Validate the Nginx configuration.
- Reload Nginx.
- Check the home page and a JavaScript file under the `_next` directory.

## 4. Why Use a `current` Symlink?

You should not extract files directly over the directory that is serving the website. Doing so can expose users to an incomplete frontend while the deployment is in progress.

Instead, each version is placed in its own directory:

```text
releases/release-1
releases/release-2
releases/release-3
```

Nginx always serves through `current`. Once the new version is fully prepared, you only need to switch the `current` symlink to the new directory. If the new version is broken, you can switch the symlink back to the previous one.

This makes switching versions fast, explicit, and easy to roll back.

## 5. Managing EC2 with Systems Manager

AWS Systems Manager lets you manage EC2 without a public IP or an SSH key. To work reliably, the EC2 instance needs:

- SSM Agent installed and running.
- A suitable IAM Instance Profile.
- An **Online** status in Systems Manager Fleet Manager.
- Outbound HTTPS connectivity to Systems Manager.
- Permission to read artifacts from S3.

If the EC2 instance is in a private subnet, the connection to Systems Manager can go through a NAT Gateway or VPC Interface Endpoints, depending on the network architecture.

This reduces the need to open inbound port 22 and avoids sharing `.pem` files among team members.

## 6. Security with GitHub OIDC

GitHub Actions should not use long-lived access keys. Instead, configure:

- A GitHub OIDC Provider.
- A dedicated IAM Role for frontend deployment.
- A trust policy restricted to the repository.
- A trust policy restricted to the `main` branch.
- A trust policy restricted to the workflow name.
- S3 permissions limited to the release prefix.
- SSM permissions limited to the EC2 instance being deployed to.

With this model, credentials exist only while the workflow runs, which reduces the risk of leaking an access key.

## 7. Common Errors

**404 errors for CSS or JavaScript files:**

- The `_next` directory was not uploaded.
- Nginx points to the wrong directory.
- The `nginx` user lacks read permission.
- The new release was not fully extracted.

**Checksum errors:**

- The file name in the checksum does not match the actual file name.
- The archive was altered during download.
- The checksum from a different release was uploaded.

**SSM errors:**

- The EC2 instance is not Online.
- The SSM Agent has stopped.
- The IAM Instance Profile lacks permissions.
- EC2 cannot reach the Systems Manager endpoints.

**`AssumeRoleWithWebIdentity` errors:**

- The `aud` claim is incorrect.
- The repository or branch does not match.
- The workflow name does not match.
- The IAM trust policy has not been updated.

## 8. Rolling Back When a Deployment Fails

If the deployment fails **before** the symlink is switched, the running website must remain untouched.

If it fails **after** the symlink is switched, the script needs to:

- Identify the previous release.
- Switch the `current` symlink back to the previous release.
- Reload Nginx.
- Re-check the home page.
- Re-check a JavaScript or CSS asset.

Do not delete the release that the `current` symlink points to. Also, release IDs must be unique so that two deployments of the same commit do not overwrite each other.

## 9. Trade-offs Compared with CloudFront

The S3, SSM, EC2, and Nginx approach has several advantages:

- Easy to set up in the early stage.
- No CloudFront Distribution needed.
- Easy to inspect directly on EC2.
- Symlink-based rollback is straightforward.
- No need to open SSH for GitHub Actions.

It also has limits:

- EC2 must be running at all times.
- Operators must manage Nginx and HTTPS themselves.
- Load capacity depends on EC2.
- No global edge caching like CloudFront.
- You must monitor logs, resources, and performance yourself.

For these reasons, treat this as a fallback or interim option. When CloudFront becomes available, it can be added without changing the entire build and release process.

## 10. Pre-Deployment Checklist

- [ ] The S3 bucket has been created and is private.
- [ ] The IAM OIDC Role is restricted to the correct repository and branch.
- [ ] EC2 shows Online in Systems Manager.
- [ ] EC2 can read artifacts from S3.
- [ ] Nginx can read the `current` directory.
- [ ] The archive and checksum use the same file name.
- [ ] Release IDs are not duplicated.
- [ ] The workflow can check the home page.
- [ ] The workflow can check an asset under `_next`.
- [ ] Rollback has been tested in a safe environment.

## Conclusion

When CloudFront is not yet available, we can still maintain a safe frontend deployment process by combining S3, GitHub OIDC, Systems Manager, EC2, and Nginx. The most important point is to separate the responsibilities clearly:

- S3 stores artifacts.
- GitHub Actions builds and releases.
- OIDC grants temporary permissions.
- SSM controls EC2.
- EC2 deploys the release.
- Nginx serves the website.
- Symlinks and checksums protect the version switch.

## References

- [Amazon CloudFront – Use various origins with CloudFront distributions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html)
- [Amazon S3 – Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)
- [AWS Systems Manager – Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [IAM – AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html)
