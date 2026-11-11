# Assignment 6 — Kubernetes Health Probes (Liveness)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will configure and test a Kubernetes liveness probe. You will create a baseline NGINX Deployment, add an HTTP liveness probe, intentionally make it fail, observe container restarts, and restore the working configuration.

---

# Task 0 — Prepare the Lab Environment

## Goal

Confirm that you are connected to your learning cluster and remove the previous HPA and NGINX Deployment before starting this lab.

No screenshot or written notes are required for this pre-check.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the liveness-probe lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/health-probes-liveness`

![alt text](screenshots/ASSIGNMENT-06-SS1.png)

---

### Notes

**1. What problem does a liveness probe solve?**

A container can stay in the Running state even when the application inside has frozen or stopped responding, because of a deadlock, a memory problem or a bug. Kubernetes only sees that the process still exists, so without help it would leave the broken container running while users get timeouts or errors. A liveness probe regularly checks whether the application still responds. In this lab, that was an HTTP GET to / on port 80. After repeated failures, Kubernetes automatically restarts the container, so it can recover without anyone stepping in.

**2. What is the key difference between a readiness probe and a liveness probe?**

A readiness probe decides whether a Pod should receive traffic. If it fails, the Pod is marked NotReady and excluded from traffic, but it keeps running. A liveness probe decides whether a container should be restarted. If it fails repeatedly, Kubernetes kills and restarts the container. In short, readiness controls traffic, and liveness controls self-healing.

---

# Task 2 — Create a Baseline Deployment Without Probes

## Goal

Create a baseline NGINX Deployment with two replicas and no health probes.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy-baseline.yaml` manifest

![alt text](screenshots/ASSIGNMENT-06-SS2.png)

---

#### Screenshot 3 — Output showing a successful rollout and two running NGINX Pods

![alt text](screenshots/ASSIGNMENT-06-SS3.png)

---

#### Screenshot 4 — Relevant output from `kubectl describe deployment nginx-deployment`

![alt text](screenshots/ASSIGNMENT-06-SS4.png)

---

### Notes

**1. How many replicas does this Deployment maintain?**

Two. Its ReplicaSet keeps two NGINX Pods running at all times.

**2. Are any health probes configured in the baseline Deployment?**

No. There’s no readiness, liveness or startup probe, so kubectl describe deployment nginx-deployment showed no Liveness or Readiness line for the container. Kubernetes only knew whether the container process was running, not whether NGINX was actually responding.

**3. Why is a baseline useful before adding a liveness probe?**

It gives a known, working starting point to compare against. I could confirm that the image (nginx:1.21.1), the port and the Deployment worked correctly on their own first. Then any restarts or failures that appeared after adding the probe were clearly caused by the probe’s configuration, not by an existing problem with the app or the image.

---

# Task 3 — Add a Liveness Probe

## Goal

Add an HTTP liveness probe so Kubernetes can periodically check whether the NGINX container is still responsive.

### Evidence

#### Screenshot 5 — Completed `01-nginx-deploy-liveness.yaml` manifest showing the liveness probe

![alt text](screenshots/ASSIGNMENT-06-SS5.png)

---

#### Screenshot 6 — Output showing successful rollout and running Pods

![alt text](screenshots/ASSIGNMENT-06-SS6.png)

---

#### Screenshot 7 — Pod description showing liveness-probe details

![alt text](screenshots/ASSIGNMENT-06-SS7.png)

---

### Notes

**1. What path and port does the liveness probe check?**

The liveness probe checks the NGINX root path / using HTTP on port 80. This allows Kubernetes to verify whether the container is responding successfully to requests.

**2. What does `initialDelaySeconds: 10` do?**

It instructs Kubernetes to wait approximately ten seconds after the container starts before beginning liveness checks. This gives the application time to initialize before Kubernetes starts checking its health.

**3. What does `failureThreshold: 3` mean?**

It means Kubernetes must detect three consecutive failed liveness checks before treating the container as unhealthy and restarting it.

**4. Does a successful liveness probe control whether a Pod receives traffic? Explain briefly.**

No. A liveness probe does not directly determine whether a Pod receives traffic. Its main purpose is to detect unhealthy containers and trigger restarts. Readiness probes determine whether a Pod should be considered ready to receive application traffic.

---

# Task 4 — Trigger and Observe a Liveness Restart

## Goal

Intentionally make the liveness probe fail and observe Kubernetes restart the unhealthy container.

### Evidence

#### Screenshot 8 — `02-nginx-liveness-broken.yaml` showing `/does-not-exist`

![alt text](screenshots/ASSIGNMENT-06-SS8.png)

---

#### Screenshot 9 — Pod output showing an increased RESTARTS count

![alt text](screenshots/ASSIGNMENT-06-SS9.png)

---

#### Screenshot 10 — Pod description showing liveness-probe failure events or restart details

![alt text](screenshots/ASSIGNMENT-06-SS10.png)

---

#### Screenshot 11 — Output showing stable running Pods after applying the fixed configuration

![alt text](screenshots/ASSIGNMENT-06-SS11.png)

---

### Notes

**1. Why did the liveness probe fail?**

The liveness probe failed because I intentionally configured it to check /does-not-exist, an endpoint that NGINX could not serve successfully. This caused the HTTP health checks to fail repeatedly

**2. What happened after Kubernetes detected repeated liveness-probe failures?**

Kubernetes automatically restarted the affected NGINX containers after repeated liveness-probe failures. During my experiment, both Pods experienced multiple restarts, and their containers eventually entered the CrashLoopBackOff state.

**3. What does the RESTARTS column prove?**

The RESTARTS column shows how many times a container has restarted within a Pod. During my experiment, the restart counts increased from zero to four, demonstrating that Kubernetes was repeatedly restarting the containers in response to failed health checks.

**4. How did you restore the Deployment to a stable state?**

I restored the Deployment by applying the working liveness-probe manifest, which checks the correct NGINX root endpoint /. This allowed the containers to pass their health checks and return to stable operation.

---

# Task 5 — Optional: Observe a Restart Loop

## Goal

Observe why overly aggressive or incorrectly configured liveness probes can create restart loops.

Complete this section only if you attempt Task 5. Otherwise, mark it as “Not attempted.”

**Task status:** Completed / Not attempted

### Evidence

#### Optional Screenshot — Pod output showing the RESTARTS count increasing during the restart-loop observation

![alt text](screenshots/ASSIGNMENT-06-SS12.png)
![alt text](screenshots/ASSIGNMENT-06-SS13-nk.png)
No specific restart count or CrashLoopBackOff status is required.

---

### Notes — Answer Only If Attempted

**1. What is a restart loop?**

A restart loop is when Kubernetes keeps restarting a container over and over because its liveness check fails every time it starts. In this lab, the probe pointed at /does-not-exist, so every new container failed three checks and was killed about 15–20 seconds after starting. The restart count kept rising, and after a few rounds Kubernetes showed CrashLoopBackOff, waiting longer between each attempt (from about 15 seconds at first to over 80 seconds later).

**2. Why can an aggressive liveness probe be harmful?**

If a liveness probe checks too often, uses a very short timeout, or fails after too few attempts, it can mistake a briefly slow but healthy container for a broken one. Kubernetes then restarts containers that didn’t need it, interrupting requests in progress and adding startup load, which can cause even more failures. In production, this can turn a small slowdown into a full outage, as healthy Pods keep being killed

**3. Why should liveness checks be lightweight and carefully tuned?**

Liveness checks run constantly, so they should be fast and simple, ideally an endpoint that only confirms the process itself responds. They shouldn’t depend on databases or other services, because a brief outage elsewhere would then restart perfectly healthy containers. The initialDelaySeconds, periodSeconds, timeoutSeconds and failureThreshold should give the app enough time to start and to cope with occasional slow responses, so restarts only happen when a container is genuinely stuck.

---

# Task 6 — Share Your Liveness-Probe Learning on LinkedIn

## Goal

Share what you learned about Kubernetes liveness probes, container restarts, and the difference between readiness and liveness.

### Evidence

#### Screenshot 12 — Published LinkedIn post

![alt text](screenshots/linkedinpost-06.png)

#### Linkedin post URL

https://www.linkedin.com/feed/update/urn:li:activity:7526088112771514368/

---

# Submission Instructions

- Add all required screenshots numbered 1–12.
- Include the optional Task 5 screenshot only if you attempt that task.
- Ensure your full name is visible in required screenshots.
- Use clear, readable screenshots showing the relevant manifest or output.
- Include the completed baseline and liveness-probe manifests in your repository.
- Answer all Notes questions for Tasks 1–4 in your own words.
- If you attempt Task 5, complete its Notes and restore the working configuration afterward.
- Do not expose tokens, passwords, kubeconfig files, account IDs, or other sensitive information.

---

# Completion Checklist

- [x] Learning cluster confirmed and previous assignment resources removed where applicable
- [x] Liveness-probe lab directory created (Screenshot 1)
- [x] Baseline Deployment manifest completed (Screenshot 2)
- [x] Successful rollout and two baseline Pods verified (Screenshot 3)
- [x] Baseline Deployment details reviewed (Screenshot 4)
- [x] Liveness probe added successfully (Screenshot 5)
- [x] Successful liveness-probe rollout verified (Screenshot 6)
- [x] Liveness-probe details inspected (Screenshot 7)
- [x] Broken liveness configuration created (Screenshot 8)
- [x] Increased container restart count observed (Screenshot 9)
- [x] Liveness-probe failure events or restart details captured (Screenshot 10)
- [x] Working liveness configuration restored and stable Pods verified (Screenshot 11)
- [x] Optional Task 5 evidence and Notes completed, if attempted
- [x] Working configuration restored after Task 5, if attempted
- [x] LinkedIn post published (Screenshot 12)
- [x] Notes for Tasks 1–4 completed
- [x] Required manifests included
- [x] All required screenshots are clear and readable
- [x] No sensitive data exposed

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
