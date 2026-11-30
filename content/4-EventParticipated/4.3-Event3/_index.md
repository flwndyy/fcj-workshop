---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “FCAJ Meetup”

### Event Objectives

- Hear engineers and tech leads from industry share real-world experience with Cloud and AI Agents
- Learn how to build and run AI Agents in production on AWS, from voice AI to security and cost control
- Connect with speakers, the community, and fellow students

### Speakers

- **Kiệt Trần** - Revve AI
- **Long Huỳnh** - Styl Solution
- **Thịnh Nguyễn** - Styl Solution
- **Xuân An** - Leader, AWS Student Builder Group HCMUTE
- **Khoa Kiều** - Tech Lead, ACB
- **Nghi Danh** - AWS Community Builder

### Key Content

The meetup ran from 09:00 to 12:00 on October 24, 2026 on the 26th floor of Bitexco Financial Tower, with five sessions.

#### Session 1: Hear, Think, Speak - Building a Vietnamese voice-AI contact center on AWS

- Voice AI architecture, with the main challenge of cutting latency to about 1.8 seconds so the conversation feels smooth.
- Live demo: the AI placed a real phone call and ran a preliminary interview for a Cloud Engineer position in Vietnamese, and it sounded natural.

#### Session 2: AWS Resource Access Manager

- Sharing resources safely across accounts in an AWS Organization.
- Benefits: lower cost and centralized network management.
- Combining IAM policies with SCPs so that no one can exceed their permission ceiling.

#### Session 3: AWS Pentest with AWS Continuum / Security Agent

- A set of solutions to assess infrastructure security early: reviewing Terraform code and attaching to GitLab/GitHub pull requests to catch issues.
- A Security Agent that acts as a real user to run automated pentests in SIT/UAT environments before the real deployment.

#### Session 4: Amazon Bedrock AgentCore

- Two platforms for taking Agents to production.
- **Agent Runtime:** runs MicroVMs on EC2 Spot for low cost.
- **Memory:** split into synchronous short-term memory and asynchronous long-term memory, so the Agent understands the user's context in depth.

#### Session 5: Kiro Crew

- How to run an AI Agent 24/7 to help review code and check systems, followed by a lively technical Q&A:
  - **Artifacts:** Kiro Crew can scrape real job data and build statistical charts right inside the chat.
  - **Context window management:** Auto Compact triggers when context reaches 70-90%, and Break down context shows the token usage of each component.
  - **Memory and guardrails:** clean up old memory to avoid growing costs, and set up a security layer so the AI cannot delete infrastructure or leak server secrets and credentials.

### Lessons Learned

- Reducing latency is the key to making a voice AI feel natural.
- Permissions need a ceiling: combine IAM policies with SCPs so access never goes beyond what is allowed.
- Security should be checked early, from code review to automated pentest before deployment.
- Putting an Agent into production means managing runtime cost, memory, and context size, not only the model.
- An AI Agent needs guardrails so it cannot delete infrastructure or expose credentials.

### Event Experience

Sitting in the room and listening to tech leads and engineers from industry showed me how wide and interesting real-world knowledge is. Every time I attend an event like this, I feel I should be more confident in connecting with people, more proactive in reaching out, and put in more effort to learn, so that my journey to the cloud becomes more exciting and motivating. Many thanks to the speakers and the organizers for creating a great tech playground and a place to share with the community and students.

#### Photos from the event

![Figure 4.3.1. Group photo of the FCAJ Meetup attendees](/images/4-EventParticipated/4.3-Event3/event3-group-photo.jpg)

![Figure 4.3.2. Taking a photo with friends at the FCAJ Meetup](/images/4-EventParticipated/4.3-Event3/event3-selfie.jpg)
