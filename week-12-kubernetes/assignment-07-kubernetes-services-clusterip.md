# Assignment 7 — Kubernetes Services (ClusterIP)

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will create and test a Kubernetes ClusterIP Service. You will connect it to a healthy NGINX Deployment, access it using DNS and its ClusterIP, break and restore its selector, and observe how readiness affects Service routing.

---

# Task 0 — Prepare the Lab Environment

## Goal

Confirm your learning-cluster context and remove previous lab resources where applicable before starting this assignment.

No screenshot or written notes are required for this pre-check.

---

# Task 1 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the ClusterIP Service lab.

### Evidence

#### Screenshot 1 — Terminal showing that you are working inside `~/k8s-labs/services/clusterip`

![alt text](screenshots/ASSIGNMENT-07-SS1.png)

---

### Notes

**1. Why is it not reliable to communicate with an application using a Pod IP address?**

Pod IP addresses are temporary. Whenever a Pod is replaced, through a crash, a restart, an update or scaling, the new Pod gets a different IP. Any application using an old Pod IP would suddenly be talking to nothing, or to the wrong Pod. With several Pods, a single IP would also send all traffic to just one of them.

**2. What Kubernetes resource provides a stable internal address for a group of Pods?**

A Service. A ClusterIP Service gives a group of Pods one stable virtual IP and DNS name (for example nginx-svc), and routes traffic to whichever matching Pods are ready.

---

# Task 2 — Create a Healthy NGINX Deployment

## Goal

Create an NGINX Deployment with labels, readiness probes, and liveness probes that can act as the backend for a Service.

### Evidence

#### Screenshot 2 — Completed `00-nginx-deploy.yaml` manifest

![alt text](screenshots/ASSIGNMENT-07-SS2.png)

---

#### Screenshot 3 — Output showing successful rollout and two ready NGINX Pods

![alt text](screenshots/ASSIGNMENT-07-SS3.png)

---

### Notes

**1. Which label will the Service use to find these Pods?**

app: nginx. The Pod template applies it to every Pod, and the Service’s selector uses it to find them.

**2. Why is readiness important before connecting Pods to a Service?**

A Service only sends traffic to Pods that are Ready. The readiness probe confirms NGINX can actually serve requests before the Pod is added to the Service’s backends, so users never get routed to a Pod that is still starting up or not working.

**3. What port does the NGINX container listen on?**

Port 80 (containerPort: 80).

---

# Task 3 — Create a ClusterIP Service

## Goal

Create a stable internal Service that routes traffic to the NGINX Pods.

### Evidence

#### Screenshot 4 — Completed `01-nginx-svc-clusterip.yaml` manifest

![alt text](screenshots/ASSIGNMENT-07-SS4.png)

---

#### Screenshot 5 — Output showing the ClusterIP Service, endpoints, or EndpointSlices

![alt text](screenshots/ASSIGNMENT-07-SS5.png)

---

### Notes

**1. What is the purpose of a ClusterIP Service?**

A ClusterIP Service gives a group of Pods one stable internal IP address and DNS name (here nginx-svc at 10.96.68.240), reachable only from inside the cluster. Other Pods use that address instead of individual Pod IPs, which change whenever Pods are replaced. The Service automatically spreads requests across all the matching Pods that are ready. ClusterIP is the default Service type, used for communication between services inside the cluster.

**2. What is the difference between `port` and `targetPort`?**

port is the port the Service listens on: what clients connect to, as in http://nginx-svc:80. targetPort is the port on the backend Pods where the traffic is forwarded: the port the container actually listens on. In this lab both are 80, because NGINX listens on port 80. They can be different, though. For example, a Service could accept traffic on port 80 and forward it to an app listening on port 8080.

**3. Why must the Service selector match the Pod labels?**

The selector is the only way a Service finds its Pods. Kubernetes includes a Pod as a backend only if its labels match the selector (app: nginx). If they don’t match, the Service has no endpoints, and requests to it fail even though the Pods are healthy. I saw this when I changed the selector to app: does-not-match: the EndpointSlice became empty, and the request from tester was refused.

**4. What information do EndpointSlices contain?**

EndpointSlices list the actual backend Pods behind a Service. For each one, they show its IP address, the port and protocol to send traffic to, and its conditions, especially ready, which says whether it should receive traffic. They also reference the Pod and the node it runs on. In this lab, the slice for nginx-svc showed the two NGINX Pod IPs (10.244.0.9 and 10.244.0.10) with port 80 and ready: true.

---

# Task 4 — Access the Service from Inside the Cluster

## Goal

Create a client Pod and access the NGINX Service using DNS and its ClusterIP.

### Evidence

#### Screenshot 6 — Output showing the `tester` Pod running

![alt text](screenshots/ASSIGNMENT-07-SS6.png)

---

#### Screenshot 7 — Successful Service request using DNS name and ClusterIP

![alt text](screenshots/ASSIGNMENT-07-SS7.png)

---

#### Screenshot 8 — Successful DNS lookup for the Service

![alt text](screenshots/ASSIGNMENT-07-SS8.png)

---

### Notes

**1. Why should an application use `nginx-svc` instead of a Pod IP address?**

nginx-svc is a stable name that always points to the Service, whatever happens to the Pods behind it. Pod IPs change whenever Pods are replaced, scaled or updated, so a hard-coded Pod IP would eventually break. Using the Service name also load-balances requests across all the ready NGINX Pods, instead of sending everything to one.

**2. What does the DNS name `nginx-svc.default.svc.cluster.local` represent?**

It’s the Service’s fully qualified DNS name inside the cluster: the Service nginx-svc, in the default namespace, of type svc (Service), in the cluster domain cluster.local. CoreDNS resolves it to the Service’s ClusterIP. From within the same namespace, the short name nginx-svc resolves to the same address.

**3. Why can the client access the Service even if the backend Pod IPs change?**

The client only ever talks to the Service’s stable ClusterIP or DNS name, never to the Pods directly. Kubernetes keeps the Service’s EndpointSlices updated with the IPs of whichever matching Pods are ready. When Pods are replaced, their new IPs are added automatically, and traffic is routed to them without the client changing anything.

---

# Task 5 — Break and Restore the Label-Selector Contract

## Goal

Break the Service selector, observe that usable endpoints disappear, and then restore the correct selector.

### Evidence

#### Screenshot 9 — `02-nginx-svc-selector-broken.yaml` showing the incorrect selector

![alt text](screenshots/ASSIGNMENT-07-SS9.png)

---

#### Screenshot 10 — Empty endpoints or EndpointSlice output after applying the broken selector

![alt text](screenshots/ASSIGNMENT-07-SS10.png)

---

#### Screenshot 11 — Failed request output from the `tester` Pod

![alt text](screenshots/ASSIGNMENT-07-SS11.png)

---

#### Screenshot 12 — Restored endpoints and successful Service request

![alt text](screenshots/ASSIGNMENT-07-SS12.png)

---

### Notes

**1. Why did the Service endpoints become empty?**

A Service selects its backend Pods using its label selector. I changed the selector to app: does-not-match, but the NGINX Pods are labelled app: nginx, so no Pod matched. Kubernetes removed all addresses from the Service’s EndpointSlice, even though the Pods themselves were still running and Ready.

**2. What caused the request from the client Pod to fail?**

The DNS name nginx-svc still resolved to the Service’s ClusterIP, because the Service itself still existed. But with no matching endpoints, there was no backend Pod to forward the traffic to, so the connection was refused.

**3. How did you restore connectivity to the NGINX Pods?**

I reapplied the original manifest, 01-nginx-svc-clusterip.yaml, which sets the selector back to app: nginx. Kubernetes matched the NGINX Pods again, added their IPs back to the EndpointSlice with ready: true, and the request from tester returned the NGINX page again.

---

# Task 6 — Observe How Readiness Affects Service Routing

## Goal

Observe how a new Pod that fails readiness is excluded from ready Service backends while the existing healthy Pod continues serving traffic.

### Evidence

#### Screenshot 13 — Output showing the Deployment scaled to one ready Pod

![alt text](screenshots/ASSIGNMENT-07-SS13.png)

---

#### Screenshot 14 — Completed `03-readiness-broken.yaml` patch file

![alt text](screenshots/ASSIGNMENT-07-SS14.png)

---

#### Screenshot 15 — Output showing the expected incomplete rollout or NotReady Pod

![alt text](screenshots/ASSIGNMENT-07-SS15.png)

---

#### Screenshot 16 — EndpointSlice output showing the healthy Pod with `ready: true` and the new NotReady Pod with `ready: false`

![alt text](screenshots/ASSIGNMENT-07-SS16.png)

---

#### Screenshot 17 — Service EndpointSlice output showing ready backends after restoring the Deployment

![alt text](screenshots/ASSIGNMENT-07-SS17.png)

---

### Notes

**1. Why was the new NotReady Pod excluded from ready Service backends?**

The patch pointed its readiness probe at /does-not-exist, which returns HTTP 404, so the new Pod never passed readiness and stayed 0/1. Kubernetes still listed its IP in the Service’s EndpointSlice, because its app: nginx label matches the selector, but marked it ready: false. The Service only routes traffic to endpoints marked ready: true, so it was left out.

**2. What is the relationship between readiness probes and Service routing?**

The readiness probe decides whether a Pod is Ready, and that decision is copied into the Service’s EndpointSlice as ready: true or ready: false. The Service sends traffic only to ready endpoints. So the selector decides which Pods belong to a Service, and readiness decides which of those Pods actually receive traffic at any moment.

**3. Why does this behavior protect users from unhealthy application instances?**

A Pod that’s starting up, overloaded or misconfigured fails its readiness check, so the Service stops sending it requests until it recovers. Users are served only by healthy Pods, as I saw when requests to nginx-svc kept succeeding through the old Pod while the new one was NotReady. Without this, some requests would land on the broken Pod and fail.

---

# Task 7 — Share Your ClusterIP Service Learning on LinkedIn

## Goal

Share what you learned about ClusterIP Services, Kubernetes DNS, selectors, and readiness-aware Service routing.

### Evidence

#### Screenshot 18 — Published LinkedIn post

https://www.linkedin.com/feed/update/urn:li:activity:7526088891800567809/

#### Linkedin post link

https://www.linkedin.com/feed/update/urn:li:activity:7526088891800567809/

---

# Submission Instructions

- Add all required screenshots numbered 1–18.
- Ensure your full name is visible in required screenshots.
- Use clear, readable screenshots showing the relevant manifest or output.
- Include the completed NGINX Deployment and ClusterIP Service manifests in your repository.
- Answer all Notes questions for Tasks 1–6 in your own words.
- Include evidence of the intentional failures and successful recovery.
- Do not expose tokens, passwords, kubeconfig files, account IDs, or other sensitive information.

---

# Completion Checklist

- [x] Learning-cluster context confirmed and previous lab resources removed where applicable
- [x] ClusterIP lab directory created (Screenshot 1)
- [x] Healthy NGINX Deployment manifest completed (Screenshot 2)
- [x] Successful rollout and two ready NGINX Pods verified (Screenshot 3)
- [x] ClusterIP Service manifest completed (Screenshot 4)
- [x] Service and backend endpoints or EndpointSlices verified (Screenshot 5)
- [x] Client Pod created and running (Screenshot 6)
- [x] Service accessed using DNS name and ClusterIP (Screenshot 7)
- [x] Service DNS resolution verified (Screenshot 8)
- [x] Broken selector manifest created (Screenshot 9)
- [x] Empty endpoints observed (Screenshot 10)
- [x] Failed Service request captured (Screenshot 11)
- [x] Original selector restored and connectivity verified (Screenshot 12)
- [x] Deployment scaled to one ready Pod (Screenshot 13)
- [x] Broken readiness patch created (Screenshot 14)
- [x] Incomplete rollout or NotReady Pod observed (Screenshot 15)
- [x] Readiness effect on Service backends verified (Screenshot 16)
- [x] Deployment restored and ready Service backends verified (Screenshot 17)
- [x] LinkedIn post published (Screenshot 18)
- [x] Notes for Tasks 1–6 completed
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
