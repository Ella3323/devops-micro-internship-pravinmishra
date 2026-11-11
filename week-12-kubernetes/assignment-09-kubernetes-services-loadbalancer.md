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

Add your screenshot here.

### Notes

**1. Why does this lab use a cloud-capable Kubernetes environment such as AKS for the LoadBalancer Service?**

A Service of type LoadBalancer doesn’t create a load balancer by itself. It asks the cloud provider to create one. AKS includes Azure’s cloud-provider integration, so when the Service is created, Azure automatically provisions a real load balancer and a public IP address that anyone on the internet can reach. Local clusters such as Docker Desktop or kind have no cloud provider behind them, so they can’t provision a real public endpoint. In my earlier NodePort lab, for example, my laptop couldn’t even reach the local node directly

**2. What Azure resources can Kubernetes provision when a LoadBalancer Service is created?**

AKS configures an Azure Load Balancer for the Service, including a frontend IP configuration, load-balancing rules for the Service’s port (80), and health probes that check the backend nodes. It also creates a public IP address resource and attaches it to the load balancer’s frontend, and it updates the network security group rules so internet traffic on that port can reach the nodes. These resources are created in the cluster’s managed node resource group (MC_rg-pamela-aks-lb3_aks-pamela-lb_southafricanorth).

**3. Why is it important to delete unused AKS resources after the lab?**

AKS resources are billed while they exist, mainly the node VM, the load balancer and the public IP, even when nothing is using them. Leaving them running wastes money, and in a shared subscription it adds cost to someone else’s bill. Keeping everything for the lab in one Resource Group means a single az group delete removes the cluster, its node resource group, the load balancer and the public IP together, so nothing keeps charging afterwards.

---

# Task 2 — Set Up Your Lab Directory

## Goal

Create and enter a dedicated directory for the LoadBalancer Service manifests.

### Evidence

#### Screenshot 2 — Terminal showing the output of `pwd` confirming that you are working inside `~/k8s-labs/services/loadbalancer`

Add your screenshot here.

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

Add your screenshot here.

---

#### Screenshot 4 — Output showing successful rollout and two ready NGINX Pods

Add your screenshot here.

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

Add your screenshot here.

---

#### Screenshot 6 — Output showing the Service with an assigned EXTERNAL-IP

Add your screenshot here.

---

#### Screenshot 7 — Successful curl output from the public IP

Add your screenshot here.

### Notes

**1. What does `type: LoadBalancer` instruct AKS to do?**

Add your answer here.

**2. What public IP was assigned to your Service?**

Add your answer here.

**3. How does the public request eventually reach the NGINX Pods?**

Add your answer here.

**4. Why should you wait for EXTERNAL-IP before testing the Service?**

Add your answer here.

---

# Task 5 — Observe How Readiness Protects Public Traffic

## Goal

Intentionally break readiness and observe how Kubernetes excludes unready Pods from ready Service backends while existing healthy Pods continue serving public traffic.

### Evidence

#### Screenshot 8 — Completed `02-readiness-broken.yaml` patch file

Add your screenshot here.

---

#### Screenshot 9 — Output showing the expected incomplete rollout or readiness failure

Add your screenshot here.

---

#### Screenshot 10 — EndpointSlice output showing ready healthy backends and the effect of the readiness failure

Add your screenshot here.

---

#### Screenshot 11 — Successful public curl response after recovery

Add your screenshot here.

### Notes

**1. Why did the rollout not complete?**

Add your answer here.

**2. Why can the public endpoint still work while new Pods fail readiness?**

Add your answer here.

**3. What would happen if Kubernetes routed traffic to Pods before they were ready?**

Add your answer here.

**4. How did you restore the Deployment successfully?**

Add your answer here.

---

# Task 6 — Scale the Deployment Behind the Load Balancer

## Goal

Scale the NGINX Deployment and confirm that more ready Pods become available behind the same public endpoint.

### Evidence

#### Screenshot 12 — Two ready NGINX Pods verified initially; four ready Pods verified after scaling

Add your screenshot here.

---

#### Screenshot 13 — Successful public curl response after scaling

Add your screenshot here.

### Notes

**1. What changed after scaling the Deployment from two to four replicas?**

Add your answer here.

**2. Did the public IP change after scaling? Explain why or why not.**

Add your answer here.

**3. Why does scaling behind a LoadBalancer Service not require users to change the URL or IP they use?**

Add your answer here.

---

# Task 7 — Share Your LoadBalancer Lab on LinkedIn

## Goal

Share what you learned about exposing an NGINX application publicly through a LoadBalancer Service on AKS.

### Evidence

#### Screenshot 14 — Published LinkedIn post about your LoadBalancer lab on AKS

Add your screenshot here.

#### LinkedIn post link

Add your link here.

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

- [ ] Created or connected to an approved AKS lab cluster
- [ ] Confirmed ready AKS node(s) (Screenshot 1)
- [ ] Created and entered the LoadBalancer lab directory (Screenshot 2)
- [ ] Created the NGINX Deployment manifest (Screenshot 3)
- [ ] Verified successful rollout and two ready NGINX Pods initially (Screenshot 4)
- [ ] Created the LoadBalancer Service manifest (Screenshot 5)
- [ ] Verified the assigned external IP (Screenshot 6)
- [ ] Verified successful public access using curl (Screenshot 7)
- [ ] Created the broken readiness patch (Screenshot 8)
- [ ] Observed the expected incomplete rollout or readiness failure (Screenshot 9)
- [ ] Inspected EndpointSlices during the readiness failure (Screenshot 10)
- [ ] Restored the healthy Deployment and verified public access (Screenshot 11)
- [ ] Scaled the Deployment to four ready Pods and verified updated Service backends (Screenshot 12)
- [ ] Verified public access after scaling (Screenshot 13)
- [ ] Completed the Notes for Tasks 1–6
- [ ] Published the LinkedIn post (Screenshot 14)
- [ ] Included all required YAML files and screenshots
- [ ] Planned or completed Azure cleanup
- [ ] No sensitive data exposed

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
