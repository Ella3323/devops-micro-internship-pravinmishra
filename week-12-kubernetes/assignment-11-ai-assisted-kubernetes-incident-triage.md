# Assignment 11 — AI-Assisted Kubernetes Incident Triage

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Configure a read-only Bash triage script for your Book Review App, connect it to Claude Code through `/k8s-triage`, simulate one controlled failure, recover the application manually, and verify recovery.

**Workflow: Gather → Analyze → Human Act → Verify**

---

## Submission Details

**Full Name:** Add your full name here.

**Kubernetes Platform:** Add your platform here.

**Selected Workload:** Add the Deployment name here.

**Namespace:** Add the namespace here.

**GitHub Repository URL:** Add your project repository URL here.

**Simulated Incident:** Invalid image or broken readiness probe.

**Baseline Status:** HEALTHY or explained WARN.

**Recovery Status:** HEALTHY or explained WARN, with no FAIL.

---

# Task 1 — Discover the Application and Capture a Healthy Baseline

## Goal

Identify the actual application configuration and prove that the selected workload is healthy before incident simulation.

### Evidence

#### Screenshot 1 — Healthy Pods and ready Service backends

![alt text](screenshots/ASSIGNMENT-11-SS1.png)

---

#### Screenshot 2 — Workspace directory structure

![alt text](screenshots/ASSIGNMENT-11-SS2.png)

### Notes

**1. What proves the selected Pods are ready, not merely running?**

The READY column showed 1/1 for both backend Pods, meaning each container passed its readiness probe (an HTTP GET to / on port 3001). STATUS: Running only means the container process started. 1/1 means Kubernetes has confirmed the application can actually serve requests.

**2. What proves the Service has ready backends?**

The EndpointSlice for backend-service listed both backend Pod IPs with ready: true on port 3001. The Service only routes traffic to endpoints marked ready, so this shows it had working backends to send requests to.

**3. Why must the original image be recorded before incident simulation?**

Recovery means restoring the exact known-good configuration. Recording pamela506/book-review-backend:v1 before breaking anything gave me a precise rollback target, instead of guessing which tag used to work.

---

# Task 2 — Configure CLAUDE.md

## Goal

Define the project configuration, incident workflow, and safety boundary for Claude Code.

### Evidence

#### Screenshot 3 — CLAUDE.md showing application configuration, workflow, safety rules, and output rules

![alt text](screenshots/ASSIGNMENT-11-SS3.png)

### Notes

**1. Why does Claude need project-specific cluster rules?**

Without them, Claude doesn’t know which cluster, namespace, workload or labels belong to this lab, and could look at, or suggest changes to, the wrong resources. CLAUDE.md records the context (eks-lb-lab), the namespace (book-review), the selector (app=backend) and the Service, so its analysis stays scoped to my application.

**2. Why must a human execute recovery commands?**

Recovery changes a live system and can have side effects that the evidence doesn’t show, such as dropping traffic, restarting dependent services or applying the wrong fix. A human reviews the suggestion, checks it against the evidence, and takes responsibility for the change. Claude advises; the engineer acts.

**3. Which rule prevents an unsupported diagnosis?**

The evidence-based conclusions rule in CLAUDE.md: every cause Claude states must be supported by evidence in the triage report. When the report doesn’t support a cause, Claude must say so rather than guess. In my recovery run, for example, Claude noted the report didn’t show the Deployment’s image, so it gave a read-only command to confirm it instead of assuming.

---

# Task 3 — Plan the Read-Only Triage Workflow

## Goal

Ask Claude Code to explain the five health checks before running the supplied script.

### Evidence

#### Screenshot 4 — Claude Code showing the five-check read-only plan

![alt text](screenshots/ASSIGNMENT-11-SS4.png)

### Notes

**1. Which part represents the Gather phase?**

The five read-only checks (Pod status, readiness, restarts, recent events and Service backends) run by the Bash script. They collect facts from the cluster without changing anything.

**2. How did you verify that Claude did not change anything?**

Claude’s tool activity showed “Listed 1 directory, ran 4 shell commands”, and all four were read-only kubectl get commands. It stated that it made no changes and created or edited no files. The workspace still held only the same files, and the backend Pods, image (pamela506/book-review-backend:v1) and ready endpoints were unchanged.s

**3. Why is planning before coding useful for incident triage?**

It confirms which signals will be checked, and that every check is read-only, before anything runs against a cluster. During an incident, a clear plan avoids missed checks and accidental changes.

---

# Task 4 — Configure and Validate the Bash Script

## Goal

Configure the supplied triage script for the selected workload and validate its syntax.

### Evidence

#### Screenshot 5 — Script configuration variables and checks array

![alt text](screenshots/ASSIGNMENT-11-SS5.png)

---

#### Screenshot 6 — Functions for status, readiness, restarts, events, and Service backends

![alt text](screenshots/ASSIGNMENT-11-SS6.png)

---

#### Screenshot 7 — Preflight, summary, and exit-code logic

![alt text](screenshots/ASSIGNMENT-11-SS7.png)

---

#### Screenshot 8 — Successful syntax validation and executable permission

![alt text](screenshots/ASSIGNMENT-11-SS8.png)

### Notes

**1. Why must the script fail when no Pods match the configured selector?**

Zero matching Pods means either the selector is wrong or the workload is gone. If the script reported success, every check would pass on an empty list and hide a real outage. Failing makes the problem visible.

**2. How does the readiness check detect a running but unready Pod?**

It reads the READY column from kubectl get pods (for example 1/1 or 0/1) and compares the number of ready containers with the number of desired containers (script line 109). If they differ, or the ready count is 0, the Pod is reported as a FAIL, even when its STATUS shows Running.

**3. Why are Service backends checked separately from Pod health?**

Healthy Pods don’t guarantee working traffic. If the Service selector doesn’t match the Pod labels, or no Pod is marked ready, the EndpointSlice has no ready addresses and users get errors. Checking the backends confirms traffic can actually reach the Pods.

**4. What do exit codes 0, 1, and 2 represent?**

0 means HEALTHY: every check passed. 1 means WARN: no failures, but something needs attention, such as past restarts or warning events. 2 means FAIL: at least one check failed, such as no ready Pods, a failed image pull or no ready Service backends. The exit code lets other tools act on the result automatically.

---

# Task 5 — Run the Healthy Baseline Report

## Goal

Run the script on the healthy application and confirm that it contains no failed checks.

### Evidence

#### Screenshot 9 — Baseline report showing your full name and all checks

![alt text](screenshots/ASSIGNMENT-11-SS9.png)

---

#### Screenshot 10 — Captured exit code and final summary

![alt text](screenshots/ASSIGNMENT-11-SS10.png)

### Notes

**1. What is the baseline status?**

HEALTHY: 6 PASS (the preflight plus the five checks), 0 WARN and 0 FAIL, with a captured exit code of 0.

**2. Which evidence proves the Service has a ready backend?**

The Service-backends check listed EndpointSlice backend-service-jsv5l on port 3001, with backend-6bd5bf5bbc-46nbp (192.168.10.26) and backend-6bd5bf5bbc-kg57h (192.168.5.13), both ready=true. It reported [PASS] Service 'backend-service' has ready backend(s)

**3. What is the difference between a warning and a failure?**

A warning is a condition worth reviewing that doesn’t stop the service, such as a restart that has since recovered or an old warning event. A failure means the workload isn’t serving correctly right now, such as Pods not ready, an image that can’t be pulled, or a Service with no ready backends.

---

# Task 6 — Configure and Run the Claude Code Skill

## Goal

Connect the Bash script to a manually invoked Claude Code evidence-analysis workflow.

### Evidence

#### Screenshot 11 — SKILL.md showing frontmatter and safety rules

![alt text](screenshots/ASSIGNMENT-11-SS11.png)

---

#### Screenshot 12 — Baseline `/k8s-triage` analysis

![alt text](screenshots/ASSIGNMENT-11-SS12.png)

### Notes

**1. What does Bash do in this workflow?**

It gathers the evidence: it runs the read-only kubectl checks, produces the report, and returns an exit code. Its output is deterministic and repeatable.

**2. What does Claude do in this workflow?**

It analyzes the report: it explains what each result means, identifies the most likely cause from the evidence, and suggests a manual recovery command for me to review. It doesn’t execute anything

**3. Why are instructions alone insufficient to guarantee read-only access?**

Instructions guide behaviour but don’t enforce it: a misread instruction or a mistake could still lead to a write command. Real enforcement comes from permissions, such as a read-only RBAC role for the kubeconfig, or tool restrictions that block write commands. Instructions plus human review reduce risk; only access controls guarantee it.

---

# Task 7 — Simulate One Controlled Incident

## Goal

Create one controlled failure, save its evidence, and let Claude analyze it without executing recovery.

### Evidence

#### Screenshot 13 — Failed or unready Pod evidence and current Service backends

![alt text](screenshots/ASSIGNMENT-11-SS13.png)

---

#### Screenshot 14 — Failed `/k8s-triage` analysis with evidence and a suggested manual recovery command

![alt text](screenshots/ASSIGNMENT-11-SS14.png)

---

#### Screenshot 15 — Saved `incident-failure-report.txt`

![alt text](screenshots/ASSIGNMENT-11-SS15.png)

### Notes

**1. Which failure did you choose?**

An invalid image. In a regular terminal, I changed the backend container’s image to a tag that doesn’t exist: kubectl set image deployment/backend backend=pamela506/book-review-backend:does-not-exist -n book-review.

**2. Which checks failed, and what evidence proved it?**

The report showed FAIL with exit code 2 (3 PASS, 1 WARN, 2 FAIL). The Pod status check failed because the new Pod backend-7667d8b889-xdmnq was in ImagePullBackOff. The readiness check failed because the same Pod was 0/1, and its EndpointSlice entry was ready=false. The events check raised a WARN, showing Failed to pull image "pamela506/book-review-backend:does-not-exist" … not found, followed by ErrImagePull and ImagePullBackOff.

**3. Did Claude execute recovery? Why is that important?**

No. Claude worked in manual mode, and I approved only the read-only triage script. It suggested kubectl set image deployment/backend backend=pamela506/book-review-backend:v1 -n book-review as text and stated “I haven’t run it”. This matters because a cluster change can have effects the report doesn’t show, so the engineer must review it, decide, and take responsibility.

**4. Why might the Service retain ready backends during the incident?**

After the rollout completed, both backend Pods were 1/1 Running with 0 restarts, the failed Pod backend-7667d8b889-xdmnq was gone, the Deployment image was pamela506/book-review-backend:v1, and the EndpointSlice listed both Pods with ready=true. The second triage report showed 0 FAIL (5 PASS, 1 WARN, exit code 1), and the only warning was the historical image-pull events.

---

# Task 8 — Recover Manually and Verify

## Goal

Restore the healthy configuration yourself and verify recovery using a second triage report.

### Evidence

#### Screenshot 16 — Recovered Pods and ready Service backends

![alt text](screenshots/ASSIGNMENT-11-SS16.png)

---

#### Screenshot 17 — Recovered `/k8s-triage` analysis

![alt text](screenshots/ASSIGNMENT-11-SS17.png)

---

#### Screenshot 18 — Reports directory showing failure and recovery reports

![alt text](screenshots/ASSIGNMENT-11-SS18.png)

---

#### Screenshot 19 — `incident-summary.md` with all required sections

![alt text](screenshots/ASSIGNMENT-11-SS19.png)

### Notes

**1. What manual recovery action did you execute?**

kubectl set image deployment/backend backend=pamela506/book-review-backend:v1 -n book-review, then kubectl rollout status deployment/backend until the rollout completed.

**2. What proves the workload recovered?**

Both backend Pods showed 1/1 Running with the v1 image, the EndpointSlice listed both with ready: true, and the second triage report ended HEALTHY with exit code 0.

**3. Why is the second triage run necessary?**

A completed rollout shows the change was applied, but not that every health signal is good. The second run checks all five signals again with the same method as the baseline, giving evidence-based proof of recovery.

**4. Why should AI not automatically restart every failing production workload?**

A restart can hide the root cause, interrupt users, or make things worse: restarting Pods with a bad image or broken config just repeats the failure. Some failures need a rollback, a config fix or escalation instead. A human weighs the impact and chooses the right action.

### Remaining WARN Results

Explain any WARN results remaining after recovery, or write “None.”

Add your explanation here.

---

# Task 9 — Publish Your Kubernetes Incident-Triage Workflow on LinkedIn

## Goal

Share the incident-triage workflow you completed and explain the role of human control.

### Evidence

#### Screenshot 20 — Published LinkedIn post about your Kubernetes incident-triage workflow

![alt text](screenshots/linkedinpost-11.png)

### LinkedIn Post URL

https://www.linkedin.com/feed/update/urn:li:activity:7528975074314334208/

---

# Required Project Files

Include these files in your project repository:

- `CLAUDE.md`
- `lab-config.md`
- `scripts/k8s-triage.sh`
- `.claude/skills/k8s-triage/SKILL.md`
- `reports/incident-failure-report.txt`
- `reports/recovery-report.txt`
- `incident-summary.md`

Your `incident-summary.md` must contain:

1. Reported Symptom
2. Evidence Collected
3. Most Likely Cause
4. Human-Approved Recovery Action
5. Verification
6. Safety Decision
7. Agentic Loop Mapping

---

# Final Summary

## Evidence and Cause

Summarize the evidence and the supported cause of the incident.

The failure report (reports/incident-failure-report.txt) showed FAIL with exit code 2: the new backend Pod backend-7667d8b889-xdmnq was in ImagePullBackOff and 0/1 Ready, and the namespace events showed Failed to pull image "pamela506/book-review-backend:does-not-exist" … not found. The two older backend Pods stayed ready and kept serving. The supported cause was an image tag that does not exist on Docker Hub, so the new Pod could never start.

## Manual Recovery

Describe the command or configuration change you performed.

In a regular terminal, I restored the original image recorded in lab-config.md with kubectl set image deployment/backend backend=pamela506/book-review-backend:v1 -n book-review, and waited for kubectl rollout status deployment/backend -n book-review --timeout=180s to report success.

## Verification

Explain how the recovery report and Kubernetes outputs confirmed recovery.

kubectl get pods showed both backend Pods 1/1 Running with the failed Pod removed; the EndpointSlice listed both as ready: true; and the Deployment image was :v1. A second /k8s-triage run, saved as reports/recovery-report.txt, showed 0 FAIL (5 PASS, 1 WARN), with the WARN explained as historical image-pull events.

## Safety Decision

Explain how you kept Claude’s role limited to evidence gathering and analysis.

Claude’s role was limited to running the read-only triage script and analyzing its report. CLAUDE.md and SKILL.md forbid cluster changes and require evidence for every conclusion. I kept Claude Code in manual mode, approved only scripts/k8s-triage.sh, and would have denied any cluster-changing request. I applied both the failure and the recovery myself in a separate terminal, on my personal lab cluster.

---

# Submission Instructions

- Include all 20 required screenshots under their corresponding Evidence sections.
- Complete all Notes questions in your own words.
- Include the required project files in your linked repository.
- Include your published LinkedIn post URL.
- Use clear, readable screenshots showing relevant commands, configuration, and outputs.
- Display your full name before taking required terminal screenshots.
- Preserve the failure report before recovery.
- Ensure the baseline and recovery reports contain no FAIL results.
- Explain any WARN results remaining after recovery.
- Review reports, logs, configuration records, and screenshots before publishing.
- Do not expose credentials, kubeconfig contents, tokens, certificates, JWT secrets, or confidential account information.

---

# Completion Checklist

- [x] Confirmed the personal lab context
- [x] Discovered and recorded application configuration
- [x] Recorded the original working image
- [x] Captured healthy Pods and ready Service backends (Screenshot 1)
- [x] Created the workspace (Screenshot 2)
- [x] Configured CLAUDE.md (Screenshot 3)
- [x] Reviewed the five-check triage plan (Screenshot 4)
- [x] Configured and reviewed the supplied script (Screenshots 5–7)
- [x] Passed Bash syntax validation and set executable permission (Screenshot 8)
- [x] Captured a baseline report with no FAIL (Screenshot 9)
- [x] Captured the correct exit code (Screenshot 10)
- [x] Configured and invoked `/k8s-triage` (Screenshots 11–12)
- [x] Simulated one controlled incident manually (Screenshot 13)
- [x] Reviewed Claude’s failed-state analysis (Screenshot 14)
- [x] Saved failure evidence before recovery (Screenshot 15)
- [x] Executed recovery manually and waited for rollout completion
- [x] Confirmed recovered Pods and ready Service backends (Screenshot 16)
- [x] Captured recovery analysis with no FAIL (Screenshot 17)
- [x] Explained any remaining warnings
- [x] Saved failure and recovery reports (Screenshot 18)
- [x] Completed the seven-section incident summary (Screenshot 19)
- [x] Answered all Notes questions
- [x] Published the LinkedIn post (Screenshot 20)
- [x] Included the LinkedIn post URL
- [x] Included all required project files
- [x] Checked that no sensitive information is exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
