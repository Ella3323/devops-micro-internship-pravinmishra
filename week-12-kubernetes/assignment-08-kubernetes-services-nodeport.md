# Assignment 8 — Kubernetes Services (NodePort)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Create a healthy NGINX Deployment, expose it through a NodePort Service, test access using a node IP and NodePort, and observe how the Service behaves when a backend Pod is replaced.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the NodePort Service lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/services/nodeport`

![alt text](screenshots/ASSIGNMENT-08-SS1.png)

### Notes

**1. What is the difference between ClusterIP and NodePort?**

Add your answer here.
A ClusterIP Service gets a stable virtual IP that’s reachable only from inside the cluster, so Pods can talk to each other. A NodePort Service includes everything ClusterIP provides, and also opens the same port (by default in the range 30000–32767) on every node in the cluster. Traffic arriving at any node’s IP on that port is forwarded to the Service, which makes it reachable from outside the cluster
**2. What does a NodePort Service allow users to do?**

It lets users and systems outside the cluster reach an application by connecting to <node-ip>:<node-port>, without a cloud load balancer. The Service then forwards each request to one of the matching, ready Pods. It’s useful for labs, development and on-premises clusters

---

# Task 2 — Create a Healthy NGINX Deployment

## Goal

Create a healthy NGINX Deployment that can act as the backend for the NodePort Service.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy.yaml` manifest

![alt text](screenshots/ASSIGNMENT-08-SS2.png)

---

#### Screenshot 3 — Output showing successful rollout and two ready NGINX Pods

![alt text](screenshots/ASSIGNMENT-08-SS3.png)

### Notes

**1. Which label will the NodePort Service use to find the NGINX Pods?**

app: nginx, the label applied to every Pod by the Deployment’s template and matched by the Service’s selector.

**2. Why must the Pods be ready before they can receive Service traffic?**

A Service only routes traffic to endpoints marked ready. A Pod becomes ready when its readiness probe (an HTTP GET to / on port 80) succeeds, which confirms NGINX can serve requests. Until then, the Service excludes it, so users aren’t sent to a Pod that is still starting up or not working

**3. What port does the NGINX container listen on?**

Port 80

---

# Task 3 — Create the NodePort Service

## Goal

Create a NodePort Service that exposes the NGINX application through a port on every cluster node.

### Evidence

#### Screenshot 4 — Completed `01-nginx-svc-nodeport.yaml` manifest

![alt text](screenshots/ASSIGNMENT-08-SS4.png)

---

#### Screenshot 5 — Output showing the NodePort Service and its endpoints or EndpointSlices

![alt text](screenshots/ASSIGNMENT-08-SS5.png)

### Notes

**1. What is the purpose of `type: NodePort`?**

It tells Kubernetes to expose the Service on a port on every node, in addition to giving it an internal ClusterIP. External clients can then reach the application at any node’s IP on that port.

**2. What is the difference between `port`, `targetPort`, and `nodePort`?**

port (80) is the Service’s own port, used with its ClusterIP inside the cluster. targetPort (80) is the port on the backend Pods where traffic is delivered, the port NGINX listens on. nodePort is the port opened on every node for outside access. The full path is: <node-ip>:<nodePort>, then the Service (port 80), then a ready Pod (targetPort 80).

**3. What NodePort was assigned or selected in your environment?**

Kubernetes automatically assigned NodePort 31209, shown as 80:31209/TCP in the Service’s PORT(S) column. Clients outside the cluster reach the Service at <node-ip>:31209, which forwards to the Service’s port 80, and then to port 80 on a ready NGINX Pod.

**4. Why do Service endpoints need ready Pods?**

The Service only forwards traffic to endpoints that are ready. If no matching Pod is ready, the Service has nowhere to send requests, and the NodePort can’t reach the application, even though the port is open on the node.

---

# Task 4 — Find a Node IP and Test the NodePort

## Goal

Find a reachable node IP and access the NodePort Service.

### Evidence

#### Screenshot 6 — Output of `kubectl get nodes -o wide`

![alt text](screenshots/ASSIGNMENT-08-SS6.png)

---

#### Screenshot 7 — Output showing the `tester` Pod running

![alt text](screenshots/ASSIGNMENT-08-SS8.png)

---

#### Screenshot 8 — Successful NodePort response from the laptop or the `tester` Pod

If neither route is supported by your environment, include the failed request output and ready endpoint evidence, and explain the limitation in your Notes.

![alt text](screenshots/ASSIGNMENT-08-SS8.png)

### Notes

**1. Which node IP and NodePort did you test?**

I tested the node’s INTERNAL-IP, 172.18.0.3, on NodePort 31209. From my laptop I also tried localhost:31209.

**2. Was your laptop able to reach the NodePort directly? Explain your result.**

No. curl to http://172.18.0.3:31209 timed out after 5 seconds, and curl to http://localhost:31209 failed with “Could not connect to server”. My cluster runs on Docker Desktop, where the Kubernetes node (desktop-control-plane) is itself a container on Docker’s private network (172.18.x.x) inside WSL2. Windows has no direct route to that network, and this Docker Desktop setup doesn’t forward NodePorts to localhost. The NodePort itself was working: the Service had two ready endpoints, and the same request from the tester Pod inside the cluster returned the NGINX page.

**3. Why can external NodePort access behave differently in Minikube, kind, Docker Desktop, and cloud clusters?**

A NodePort is only reachable if the client can reach the node’s IP. In Minikube, the node runs in a VM or container with its own network, so minikube service is often needed to create an access URL. In kind and some Docker Desktop setups, nodes are containers on a private Docker network that the host can’t route to directly, as I saw in this lab. In cloud clusters, nodes may have public IPs, but firewalls or security groups must allow the NodePort range, and nodes in private subnets aren’t reachable from the internet at all. So the Service can work correctly while external access still depends on the environment’s networking.

---

# Task 5 — Optional: Test the Label-Selector Contract

## Goal

Break the Service selector, observe that usable endpoints disappear, and restore the correct selector.

Complete the Evidence and Notes below only if you attempted this optional task.

### Evidence

#### Screenshot 9 — `02-nginx-svc-selector-broken.yaml` showing the incorrect selector

![alt text](screenshots/ASSIGNMENT-08-SS9.png)

---

#### Screenshot 10 — Empty endpoints or EndpointSlice output after applying the broken selector

![alt text](screenshots/ASSIGNMENT-08-SS10.png)

---

#### Screenshot 11 — Restored endpoints or EndpointSlices after applying the original Service manifest

![alt text](screenshots/ASSIGNMENT-08-SS11.png)

### Notes

**1. Why did the Service endpoints become empty?**

I changed the Service selector to app: does-not-match, but the NGINX Pods are labelled app: nginx. With no Pods matching, Kubernetes removed every address from the Service’s EndpointSlice, even though the Pods were still running and Ready.

**2. Why is NodePort only useful when matching ready Pods exist?**

A NodePort is just an entry point on the node. Traffic arriving at 172.18.0.3:31209 is forwarded to the Service, which can only send it to ready Pods that match its selector. With no matching ready Pods, the port is still open, but there’s nothing to deliver requests to, so the connection is refused, as I saw from the tester Pod.

**3. How did you restore the backend connectivity?**

I reapplied the original manifest, 01-nginx-svc-nodeport.yaml, which sets the selector back to app: nginx. The two NGINX Pod IPs returned to the EndpointSlice with ready: true, and the same request from tester to 172.18.0.3:31209 returned the NGINX page again.

---

# Task 6 — Observe Resilience During Pod Churn

## Goal

Delete one NGINX Pod and observe its replacement while the Service continues routing traffic to available Pods.

### Evidence

#### Screenshot 12 — Output of the Pod deletion command

![alt text](screenshots/ASSIGNMENT-08-SS12.png)

---

#### Screenshot 13 — Output showing the replacement Pod and two running, ready Pods

![alt text](screenshots/ASSIGNMENT-08-SS13.png)

### Notes

**1. What happened after you deleted one Pod?**

I deleted nginx-deployment-86d6b6986b-nqsfj (IP 10.244.0.6) while requests were being sent to the NodePort every two seconds. Kubernetes immediately created a replacement Pod, nginx-deployment-86d6b6986b-6x7vs, with a new IP, 10.244.0.8. It passed its readiness probe and reached 1/1 Running. The other Pod, nginx-deployment-86d6b6986b-r5qf6 (10.244.0.4), kept running throughout. The Service’s EndpointSlice then listed 10.244.0.4 and 10.244.0.8, both with ready: true, and the deleted Pod’s IP, 10.244.0.6, was gone.

Every request to 172.18.0.3:31209 kept returning HTTP/1.1 200 OK during the deletion and replacement, so there was no interruption

**2. Which Kubernetes resource created the replacement Pod?**

The ReplicaSet managed by nginx-deployment (identified by the hash 86d6b6986b, which all three Pods share). It continuously compares the desired count (replicas: 2) with the number of running Pods. When it counted only one, it created a new Pod from its template straight away to restore two.

**3. Why can the NodePort Service continue working during Pod churn?**

Clients never talk to a Pod directly. They send requests to the node’s IP and NodePort (172.18.0.3:31209), which forwards them to the Service, which routes them to whichever matching Pods are ready. When one Pod was deleted, the other ready Pod kept serving traffic. Kubernetes then updated the Service’s EndpointSlice automatically, removing the old Pod’s IP and adding the replacement’s once it passed its readiness probe. The NodePort and the Service’s ClusterIP never changed, so clients didn’t need to do anything.

---

# Task 7 — Share Your NodePort Learning on LinkedIn

## Goal

Share what you learned about NodePort Services, backend Pods, and network access in your Kubernetes environment.

### Evidence

#### Screenshot 14 — Published LinkedIn post about your NodePort Service lab

![alt text](screenshots/linkedinpost-08.png)

#### Linkedin post link

https://www.linkedin.com/feed/update/urn:li:activity:7526363120680779776/

---

# Submission Instructions

- Include the completed YAML manifests created during the lab.
- Add all required screenshots: Screenshots 1–8 and 12–14.
- Include Screenshots 9–11 only if you attempted optional Task 5.
- Complete the Notes for Tasks 1–4 and Task 6.
- Complete Task 5 Notes only if you attempted that task.
- Use clear, readable screenshots showing the relevant commands and outputs.
- Ensure your full name is visible in the required screenshots.
- If NodePort access is restricted by your environment, include the failed request output, ready endpoint evidence, and an explanation.
- Do not expose passwords, access tokens, private keys, kubeconfig contents, or account IDs.

---

# Completion Checklist

- [x] Created and entered `~/k8s-labs/services/nodeport` (Screenshot 1)
- [x] Created and applied the NGINX Deployment manifest (Screenshot 2)
- [x] Confirmed successful rollout and two ready NGINX Pods (Screenshot 3)
- [x] Created the NodePort Service manifest (Screenshot 4)
- [x] Verified the Service and its endpoints or EndpointSlices (Screenshot 5)
- [x] Recorded the assigned or selected NodePort
- [x] Identified a node IP (Screenshot 6)
- [x] Confirmed that the `tester` Pod is running (Screenshot 7)
- [x] Tested NodePort access, or documented the environment limitation with evidence (Screenshot 8)
- [x] Optional: Tested and restored the Service selector (Screenshots 9–11)
- [x] Deleted one NGINX Pod (Screenshot 12)
- [x] Confirmed the replacement Pod and two running, ready Pods (Screenshot 13)
- [x] Completed all required Notes
- [x] Published the LinkedIn post (Screenshot 14)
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
