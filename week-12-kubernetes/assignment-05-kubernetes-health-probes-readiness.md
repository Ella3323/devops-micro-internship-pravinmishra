# Assignment 5 — Kubernetes Health Probes (Readiness)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will configure and test a Kubernetes readiness probe. You will create a baseline NGINX Deployment, add an HTTP readiness probe, intentionally break it, observe a stalled rollout, and restore the working configuration.

You will also demonstrate how readiness probes protect rolling updates.

---

# Task 0 — Prepare the Lab Environment

## Goal

Confirm that you are connected to your learning cluster and remove the previous assignment’s HPA and NGINX Deployment before starting this lab.

No screenshot or written notes are required for this pre-check.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the readiness-probe lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/health-probes-readiness`

![alt text](screenshots/ASSIGNMENT-05-SS1.png)

---

### Notes

**1. What is the purpose of a readiness probe?**

A readiness probe is a regular health check that tells Kubernetes whether a container is ready to receive traffic. Kubernetes runs it repeatedly, for example by sending an HTTP request. While it succeeds, the Pod is marked Ready. While it fails, the Pod is marked NotReady and isn’t treated as available, so it doesn’t count towards a rollout’s progress and later won’t receive traffic from a Service.

**2. Why is a Pod being Running not always enough to confirm it can serve traffic?**

Running only means the container’s process has started. The application inside may still be loading configuration, warming caches, running migrations, or waiting for a database, so requests sent to it could fail or time out. Readiness confirms the application itself can respond, not just that the process exists.

---

# Task 2 — Create a Baseline Deployment Without Probes

## Goal

Create a baseline NGINX Deployment with two replicas and no readiness probe.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy-baseline.yaml` manifest

![alt text](screenshots/ASSIGNMENT-05-SS2.png)

---

#### Screenshot 3 — Output showing a successful rollout and two running NGINX Pods

![alt text](screenshots/ASSIGNMENT-05-SS3.png)

---

#### Screenshot 4 — Relevant output from `kubectl describe deployment nginx-deployment`

![alt text](screenshots/ASSIGNMENT-05-SS4.png)

---

### Notes

**1. How many replicas does this Deployment maintain?**

Two (replicas: 2). Its ReplicaSet keeps two NGINX Pods running at all times.

**2. What does `maxUnavailable: 0` mean during a rolling update?**

No existing Pod may be taken out of service until its replacement is ready. Combined with maxSurge: 1, Kubernetes starts one extra new Pod first, waits for it to become available, and only then removes an old Pod, so the number of available Pods never drops below two during an update.

**3. Is a readiness probe configured in this baseline Deployment?**

No. The container has no readinessProbe, so Kubernetes treats each Pod as ready as soon as its container starts running, without checking whether NGINX can actually serve requests. kubectl describe deployment shows no Readiness line for the container

---

# Task 3 — Add a Readiness Probe

## Goal

Add an HTTP readiness probe so Kubernetes checks whether each NGINX container is ready to accept requests.

### Evidence

#### Screenshot 5 — Completed `01-nginx-deploy-readiness.yaml` manifest showing the readiness probe

![alt text](screenshots/ASSIGNMENT-05-SS5.png)

---

#### Screenshot 6 — Output of the successful rollout and ready Pods

![alt text](screenshots/ASSIGNMENT-05-SS6.png)

---

#### Screenshot 7 — Pod description showing readiness conditions and readiness probe details

![alt text](screenshots/ASSIGNMENT-05-SS7.png)

---

### Notes

**1. What path and port does the readiness probe check?**

It sends an HTTP GET request to the path / (the NGINX home page) on port 80 inside the container.

**2. What does `initialDelaySeconds: 2` do?**

It makes Kubernetes wait 2 seconds after the container starts before running the first readiness check, giving NGINX a moment to start up.

**3. What does `periodSeconds: 5` do?**

It makes Kubernetes repeat the readiness check every 5 seconds for as long as the container runs, so it notices quickly if the Pod stops being able to serve requests.

**4. What must happen before Kubernetes considers this Pod ready?**

After the initial 2-second delay, the HTTP GET to / on port 80 must succeed, returning a successful status code (such as 200) within the 1-second timeout. Because successThreshold is 1, one successful check is enough for the Pod to be marked Ready.

---

# Task 4 — Break and Restore Readiness

## Goal

Intentionally fail the readiness probe, observe the NotReady behavior, and then restore the working probe configuration.

### Evidence

#### Screenshot 8 — `02-nginx-readiness-broken.yaml` showing `/does-not-exist`

![alt text](screenshots/ASSIGNMENT-05-SS8.png)

---

#### Screenshot 9 — Output showing the rollout timeout or incomplete rollout

![alt text](screenshots/ASSIGNMENT-05-SS9.png)

---

#### Screenshot 10 — Pod details showing `Ready: False` or readiness-probe failure events

![alt text](screenshots/ASSIGNMENT-05-SS10.png)

---

#### Screenshot 11 — Output showing successful rollout and ready Pods after the fix

![alt text](screenshots/ASSIGNMENT-05-SS11.png)

---

### Notes

**1. Why did the readiness probe fail?**

I changed the probe’s path from / to /does-not-exist. That page doesn’t exist in NGINX, so every probe request returned HTTP 404 Not Found. Kubernetes treats only status codes from 200 to 399 as success, so each check failed

**2. What happened to the Pod readiness status?**

The new Pod’s container started and stayed Running, but it showed 0/1 Ready. kubectl describe pod showed Ready: False and ContainersReady: False, with Readiness probe failed: HTTP probe failed with statuscode: 404 warnings in the Events.

**3. Why did the rollout fail to complete?**

The new Pod’s container started and stayed Running, but it showed 0/1 Ready. kubectl describe pod showed Ready: False and ContainersReady: False, with Readiness probe failed: HTTP probe failed with statuscode: 404 warnings in the Events.

**4. How did you restore the Deployment successfully?**

I created 03-nginx-readiness-fixed.yaml from the working manifest, which has the readiness path /, and applied it. The Pod template was valid again, so new Pods passed the probe, the rollout completed successfully, and the Deployment returned to two Ready Pods.

---

# Task 5 — See How Readiness Protects Rolling Updates

## Goal

Observe how readiness prevents a bad new Pod from replacing healthy Pods during a rolling update.

### Evidence

#### Screenshot 12 — Successful update command and rollout status

![alt text](screenshots/ASSIGNMENT-05-SS12.png)

---

#### Screenshot 13 — ReplicaSets and Pods after the successful rolling update

![alt text](screenshots/ASSIGNMENT-05-SS13.png)

---

#### Screenshot 14 — Completed `04-readiness-broken-patch.yaml`

![alt text](screenshots/ASSIGNMENT-05-SS14.png)

---

#### Screenshot 15 — Output showing the expected stalled rollout or timeout

![alt text](screenshots/ASSIGNMENT-05-SS15.png)

---

#### Screenshot 16 — Deployment or Pod output showing the effect of the broken readiness probe

![alt text](screenshots/ASSIGNMENT-05-SS16.png)

---

#### Screenshot 17 — Successful rollout status after restoring the fixed configuration

![alt text](screenshots/ASSIGNMENT-05-SS17.png)

---

### Notes

**1. What happened during the successful rolling update?**

When I changed the image to nginx:1.23.1, the Deployment created one new Pod at a time (maxSurge: 1). Each new Pod had to pass its readiness probe on / before Kubernetes removed an old Pod. This repeated until both Pods ran the new version, and two ready Pods were available throughout.

**2. Why did Kubernetes create a new ReplicaSet?**

Changing the image changed the Pod template. A Deployment creates a separate ReplicaSet for each distinct template, identified by the pod-template-hash, so it can scale the new one up and the old one down gradually. The old ReplicaSet is kept at 0 replicas as revision history, which makes rollbacks possible.

**3. Why were the new Pods unable to replace the existing healthy Pods after readiness was broken?**

The patch set the probe path to /does-not-exist, which returns HTTP 404, so the new nginx:1.25.5 Pod never passed its readiness probe and stayed NotReady. A rolling update only removes an old Pod once a new one is available, so the rollout stalled and the healthy Pods were never replaced.

**4. How does `maxUnavailable: 0` protect availability during this rollout?**

It forbids Kubernetes from taking any existing Pod out of service until a replacement is ready. Because the new Pod never became ready, Kubernetes kept both healthy Pods running, so there were always two available Pods and the faulty release never caused downtime.

---

# Task 6 — Share Your Readiness-Probe Learning on LinkedIn

## Goal

Share what you learned about Kubernetes readiness probes and how they protect rolling updates.

### Evidence

#### Screenshot 18 — Published LinkedIn post

![alt text](screenshots/linkedinpost-05.png)

#### Linkedin post link

https://www.linkedin.com/feed/update/urn:li:activity:7524322172375515136/

---

# Submission Instructions

- Add all required screenshots numbered 1–18.
- Ensure your full name is visible in required screenshots.
- Use clear, readable screenshots showing the relevant manifest or output.
- Include the completed baseline and readiness-probe manifests in your repository.
- Answer all Notes questions for Tasks 1–5 in your own words.
- Include evidence of the intentional readiness failure and successful recovery.
- Do not expose tokens, passwords, kubeconfig files, account IDs, or other sensitive information.

---

# Completion Checklist

- [x] Learning cluster confirmed and previous assignment resources removed where applicable
- [x] Readiness-probe lab directory created (Screenshot 1)
- [x] Baseline Deployment created successfully (Screenshot 2)
- [x] Two baseline Pods running and successful rollout verified (Screenshot 3)
- [x] Baseline Deployment details reviewed (Screenshot 4)
- [x] Readiness probe added successfully (Screenshot 5)
- [x] Successful readiness rollout verified (Screenshot 6)
- [x] Pod readiness conditions and probe details inspected (Screenshot 7)
- [x] Broken readiness configuration created (Screenshot 8)
- [x] Stalled rollout or timeout observed (Screenshot 9)
- [x] NotReady status or readiness-probe failure events captured (Screenshot 10)
- [x] Working readiness configuration restored (Screenshot 11)
- [x] Successful image update completed (Screenshot 12)
- [x] ReplicaSets and Pods inspected after the update (Screenshot 13)
- [x] Broken-readiness patch created (Screenshot 14)
- [x] Stalled rollout observed after the patch (Screenshot 15)
- [x] Effect of broken readiness captured (Screenshot 16)
- [x] Final recovery completed (Screenshot 17)
- [x] LinkedIn post published (Screenshot 18)
- [x] Notes for Tasks 1–5 completed
- [x] Required manifests included
- [x] All screenshots are clear and readable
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
