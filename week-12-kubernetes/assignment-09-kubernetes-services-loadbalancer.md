# Assignment 09 — Kubernetes Services: LoadBalancer on AKS

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

Deploy a healthy NGINX application to Azure Kubernetes Service (AKS), expose it publicly using a LoadBalancer Service, observe readiness behavior, and scale the application behind the same public endpoint.

---

# Task 1 — Create or Connect to an AKS Cluster

## Goal

Create a small AKS cluster for this lab, or connect to an existing approved AKS lab cluster.

### Evidence

#### Screenshot 1 — Output of `kubectl get nodes` showing ready AKS node(s)

![alt text](screenshots/ASSIGNMENT-09-SS1.png)

### Notes

**1. Why does this lab use a cloud-capable Kubernetes environment such as AKS for the LoadBalancer Service?**

A Service of type LoadBalancer doesn’t create a load balancer by itself. It asks the cloud provider to create one. AKS includes Azure’s cloud-provider integration, so when the Service is created, Azure automatically provisions a real load balancer and a public IP address that anyone on the internet can reach. Local clusters such as Docker Desktop or kind have no cloud provider behind them, so they can’t provision a real public endpoint. In my earlier NodePort lab, for example, my laptop couldn’t even reach the local node directly

**2. What Azure resources can Kubernetes provision when a LoadBalancer Service is created?**

AKS configures an Azure Load Balancer for the Service, including a frontend IP configuration, load-balancing rules for the Service’s port (80), and health probes that check the backend nodes. It also creates a public IP address resource and attaches it to the load balancer’s frontend, and it updates the network security group rules so internet traffic on that port can reach the nodes. These resources are created in the cluster’s managed node resource group (MC_rg-pamela-aks-lb5_aks-pamela-lb_canadaeast).

**3. Why is it important to delete unused AKS resources after the lab?**

AKS resources are billed while they exist, mainly the node VM, the load balancer and the public IP, even when nothing is using them. Leaving them running wastes money, and in a shared subscription it adds cost to someone else’s bill. Keeping everything for the lab in one Resource Group means a single az group delete removes the cluster, its node resource group, the load balancer and the public IP together, so nothing keeps charging afterwards.

---

# Task 2 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the LoadBalancer Service manifests.

### Evidence

#### Screenshot 2 — Terminal showing the output of `pwd` confirming that you are working inside `~/k8s-labs/services/loadbalancer`

![alt text](screenshots/ASSIGNMENT-09-SS2.png)

### Notes

**1. Why is it useful to keep Kubernetes manifests organized in dedicated directories?**

Keeping each lab’s manifests in its own directory, such as ~/k8s-labs/services/loadbalancer, keeps related files together and separate from other labs, so they’re easy to find, review and reuse. It reduces the risk of accidentally applying the wrong file to the cluster, which matters even more on a real cloud cluster like AKS, where mistakes can affect public resources and cost money. An organized folder also works well with Git for tracking changes, and lets a whole set of manifests be applied at once with kubectl apply -f

**2. What are the names of the main Deployment and LoadBalancer Service YAML files you will create in this assignment?**

00-nginx-deploy.yaml: the NGINX Deployment, with readiness and liveness probes
01-nginx-svc-loadbalancer.yaml: the LoadBalancer Service that exposes NGINX through a public IP

---

# Task 3 — Deploy a Healthy NGINX Application

## Goal

Create a healthy NGINX Deployment with readiness and liveness probes.

### Evidence

#### Screenshot 3 — Completed `00-nginx-deploy.yaml` manifest

![alt text](screenshots/ASSIGNMENT-09-SS3.png)

---

#### Screenshot 4 — Output showing successful rollout and two ready NGINX Pods

![alt text](screenshots/ASSIGNMENT-09-SS4.png)

### Notes

**1. Why must Pods be ready before they should receive public traffic?**

A Pod can be Running while NGINX is still starting up or can’t yet serve requests. If the load balancer sent public traffic to it then, real users would get errors or timeouts. Waiting for readiness means internet users are only ever sent to Pods that have proven they can respond.

**2. What is the role of the readiness probe in this Deployment?**

Every 5 seconds, it sends an HTTP GET to / on port 80. When it succeeds, the Pod is marked Ready, added to the Service’s ready endpoints, and starts receiving traffic from the load balancer. If it fails three times in a row, the Pod is marked NotReady and removed from routing until it recovers. During a rolling update, it also stops new Pods replacing old ones until they’re ready.

**3. What is the role of the liveness probe in this Deployment?**

Every 10 seconds (after an initial 10-second delay), it checks / on port 80 to confirm NGINX is still responding. If it fails three times in a row, Kubernetes restarts the container automatically, so a frozen or stuck NGINX process recovers without anyone stepping in.

---

# Task 4 — Create and Test the LoadBalancer Service

## Goal

Create a public LoadBalancer Service and verify that the NGINX application is reachable from the internet.

### Evidence

#### Screenshot 5 — Completed `01-nginx-svc-loadbalancer.yaml` manifest

![alt text](screenshots/ASSIGNMENT-09-SS5.png)

---

#### Screenshot 6 — Output showing the Service with an assigned EXTERNAL-IP

![alt text](screenshots/ASSIGNMENT-09-SS6.png)

---

#### Screenshot 7 — Successful curl output from the public IP

![alt text](screenshots/ASSIGNMENT-09-SS7.png)

### Notes

**1. What does `type: LoadBalancer` instruct AKS to do?**

To ask Azure for an Azure Load Balancer with a public IP, a rule for port 80, and health probes. The Service also gets a ClusterIP (10.0.213.13) and a NodePort (32299), which the load balancer uses to reach the node.

**2. What public IP was assigned to your Service?**

20.104.154.223.

**3. How does the public request eventually reach the NGINX Pods?**

A request to http://20.104.154.223 reaches the Azure Load Balancer, which forwards it to the AKS node on NodePort 32299. Kubernetes then routes it to one of the ready Pods in the Service’s EndpointSlice, on port 80, and NGINX responds. curl returned HTTP/1.1 200 OK with the NGINX welcome page.

**4. Why should you wait for EXTERNAL-IP before testing the Service?**

While it shows <pending>, Azure is still creating the load balancer and public IP, so there’s nothing to send requests to yet. Testing too early gives a failure that doesn’t reflect the Service’s real behaviour.

---

# Task 5 — Observe How Readiness Protects Public Traffic

## Goal

Intentionally break readiness and observe how Kubernetes excludes unready Pods from ready Service backends while existing healthy Pods continue serving public traffic.

### Evidence

#### Screenshot 8 — Completed `02-readiness-broken.yaml` patch file

![alt text](screenshots/ASSIGNMENT-09-SS8.png)

---

#### Screenshot 9 — Output showing the expected incomplete rollout or readiness failure

![alt text](screenshots/ASSIGNMENT-09-SS9.png)

---

#### Screenshot 10 — EndpointSlice output showing ready healthy backends and the effect of the readiness failure

![alt text](screenshots/ASSIGNMENT-09-SS10.png)

---

#### Screenshot 11 — Successful public curl response after recovery

![alt text](screenshots/ASSIGNMENT-09-SS11.png)

### Notes

**1. Why did the rollout not complete?**

The patch pointed the readiness probe at /does-not-exist, which returns 404, so the new Pod (nginx-deployment-d797d7bb9-ldm4z) never became Ready. With maxUnavailable: 0, Kubernetes couldn’t remove either healthy Pod, so the rollout stayed at “1 out of 2 new replicas” and timed out after 60 seconds.

**2. Why can the public endpoint still work while new Pods fail readiness?**

The EndpointSlice marked the two original Pods (...zcd28 and ...f9p25) ready: true, and the new Pod (...ldm4z) ready: false. The Service only routes to ready endpoints, so all public traffic went to the healthy Pods, and curl to 20.104.154.223 still returned 200 OK.

**3. What would happen if Kubernetes routed traffic to Pods before they were ready?**

Some public requests would land on Pods that can’t respond, so users would get errors or timeouts, even though healthy Pods were available.

**4. How did you restore the Deployment successfully?**

which set the readiness path back to /. The rollout completed, there were two Ready Pods, and the public IP returned 200 OK.

---

# Task 6 — Scale the Deployment Behind the Load Balancer

## Goal

Scale the NGINX Deployment and confirm that more ready Pods become available behind the same public endpoint.

### Evidence

#### Screenshot 12 — Two ready NGINX Pods verified initially; four ready Pods verified after scaling

![alt text](screenshots/ASSIGNMENT-09-SS12.png)

---

#### Screenshot 13 — Successful public curl response after scaling

![alt text](screenshots/ASSIGNMENT-09-SS13.png)

### Notes

**1. What changed after scaling the Deployment from two to four replicas?**

The ReplicaSet created two more Pods. Once they passed readiness, the Service’s EndpointSlice listed four ready: true endpoints instead of two, so traffic was spread across four Pods.

**2. Did the public IP change after scaling? Explain why or why not.**

The IP belongs to the Service and its Azure Load Balancer, not to any Pod, so scaling only changes the backends behind it.

**3. Why does scaling behind a LoadBalancer Service not require users to change the URL or IP they use?**

They always connect to the Service’s stable public IP, and Kubernetes updates the endpoints behind it automatically. However many Pods are added or removed, the address stays the same.

---

# Task 7 — Share Your LoadBalancer Lab on LinkedIn

## Goal

Share what you learned about exposing an NGINX application publicly through a LoadBalancer Service on AKS.

### Evidence

#### Screenshot 14 — Published LinkedIn post about your LoadBalancer lab on AKS

![alt text](screenshots/linkedinpost-09.png)

#### LinkedIn post link

https://www.linkedin.com/feed/update/urn:li:activity:7528971408375259136/

---

# Submission Instructions

- Include the completed YAML files:
  - `00-nginx-deploy.yaml`
  - `01-nginx-svc-loadbalancer.yaml`
  - `02-readiness-broken.yaml`
- Add all required screenshots, numbered 1–14, under their corresponding Evidence sections.
- Use clear, readable screenshots showing the relevant commands, configuration, and outputs.
- Ensure your full name is visible in the required screenshots.
- Complete the Notes for Tasks 1–6 in your own words.
- Capture all required evidence before cleaning up Azure resources.
- Plan or complete Azure cleanup according to your lab ownership and reuse arrangements.
- Do not expose passwords, tokens, private keys, cluster credentials, kubeconfig contents, subscription IDs, account IDs, or infrastructure details you are not permitted to share.

---

# Completion Checklist

- [x] Created or connected to an approved AKS lab cluster
- [x] Confirmed ready AKS node(s) (Screenshot 1)
- [x] Created and entered the LoadBalancer lab directory (Screenshot 2)
- [x] Created the NGINX Deployment manifest (Screenshot 3)
- [x] Verified successful rollout and two ready NGINX Pods initially (Screenshot 4)
- [x] Created the LoadBalancer Service manifest (Screenshot 5)
- [x] Verified the assigned external IP (Screenshot 6)
- [x] Verified successful public access using curl (Screenshot 7)
- [x] Created the broken readiness patch (Screenshot 8)
- [x] Observed the expected incomplete rollout or readiness failure (Screenshot 9)
- [x] Inspected EndpointSlices during the readiness failure (Screenshot 10)
- [x] Restored the healthy Deployment and verified public access (Screenshot 11)
- [x] Scaled the Deployment to four ready Pods and verified updated Service backends (Screenshot 12)
- [x] Verified public access after scaling (Screenshot 13)
- [x] Completed the Notes for Tasks 1–6
- [x] Published the LinkedIn post (Screenshot 14)
- [x] Included all required YAML files and screenshots
- [x] Planned or completed Azure cleanup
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
