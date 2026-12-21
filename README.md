<div align="center">

# Load Balancers in Simple English

### GCP and AWS types, algorithms and IP flow, step by step

[![Google Cloud](https://img.shields.io/badge/Google_Cloud-Load_Balancing-4285F4?logo=googlecloud&logoColor=white)](https://cloud.google.com/load-balancing/docs)
[![AWS](https://img.shields.io/badge/AWS-Elastic_Load_Balancing-FF9900?logo=amazonwebservices&logoColor=white)](https://docs.aws.amazon.com/elasticloadbalancing/)
[![Format](https://img.shields.io/badge/Format-PDF-red?logo=adobeacrobatreader&logoColor=white)](docs/Load_Balancers_Guide_Aslam_Chandio.pdf)
[![Level](https://img.shields.io/badge/Level-Beginner_to_Intermediate-brightgreen)](#who-is-this-for)

**[📄 Read the full guide (PDF)](docs/Load_Balancers_Guide_Aslam_Chandio.pdf)**

</div>

---

## Overview

This is an 11-page visual guide that explains **load balancers in plain language**. It covers L4 and L7 load balancers, how the GCP and AWS products map to each other, the four main balancing algorithms, and how source and destination IP addresses change as a packet moves through each type of load balancer.

It is a learning guide, not official Google Cloud or AWS documentation.

```mermaid
flowchart LR
    U[Users] --> LB[Load balancer<br/>one address]
    LB --> S1[Server 1: healthy]
    LB --> S2[Server 2: healthy]
    LB -. skipped .-> S3[Server 3: down]
    style S3 stroke:#d33,stroke-dasharray: 5 5
```

## Who is this for?

- Engineers new to cloud networking
- DevOps, SRE and platform engineers preparing for interviews or certifications
- Anyone moving between **GCP and AWS** who needs to map one cloud's terms to the other's
- Teams troubleshooting **502/503 errors, certificate warnings or routing issues** on an L7 load balancer

---

## Table of contents

| # | Chapter | What you'll learn | Page |
|---|---------|-------------------|:----:|
| 1 | **What is a load balancer?** | The bank-counter analogy and five reasons to use one | 3 |
| 2 | **The two main types: L4 and L7** | Reading the "envelope" vs. reading the "letter" | 4 |
| 3 | **GCP and AWS load balancers** | Side-by-side product mapping and three key differences | 5 |
| 4 | **How does it choose a server?** | Round robin, weighted, least connections, hashing | 6–7 |
| 5 | **How the IP addresses move** | Packet-level flow for L4 NAT, passthrough, proxy and L7 | 8–10 |
| 6 | **Inside the L7 load balancer** | Forwarding rule → target proxy → URL map → backend service, plus a troubleshooting table | 11 |

---

## Key concepts at a glance

### L4 vs. L7

| | **L4: reads the envelope** | **L7: reads the letter** |
|---|---|---|
| Looks at | IP address and port | Host, path, headers (e.g. `/shop`, `/blog`) |
| Strength | Speed | Smart routing |
| Typical use | Games, voice calls, databases | Websites and APIs |

> **Easy way to remember:** L4 is fast. L7 is smart.

### GCP ↔ AWS mapping

| What you need | GCP | AWS |
|---|---|---|
| Websites and APIs (L7) | Application Load Balancer | Application Load Balancer (ALB) |
| Very fast TCP/UDP (L4) | Passthrough Network Load Balancer | Network Load Balancer (NLB) |
| TCP through a proxy (L4) | Proxy Network Load Balancer | No separate type (NLB is closest) |
| Traffic through firewall appliances | Internal passthrough NLB | Gateway Load Balancer (GWLB) |
| Legacy | "Classic" versions | Classic Load Balancer (avoid for new projects) |

**Terminology:** GCP *backend service* ≈ AWS *target group* · GCP *URL map* ≈ AWS *listener rules*

### Load balancing algorithms

| Algorithm | How it works | Use it when | Watch out for |
|---|---|---|---|
| **Round robin** | A → B → C → A … | Servers are the same size | A busy server still gets its turn |
| **Weighted round robin** | Bigger weight = more requests | Servers are different sizes | Hand-set weights go stale |
| **Least connections** | Fewest active requests wins | Request durations vary a lot | A fast-failing server can look free |
| **Hashing** | Same client attribute → same server | Server must remember the user | One server can get too many busy users |

### How the IPs move (client `5.5.5.5` → LB `34.1.1.1` → server `10.0.0.2`)

| Type | Connections | Server sees the client IP? | Return path |
|---|:---:|:---:|---|
| **L4 NAT** | 1 | ✅ Yes | Back through the LB |
| **L4 passthrough** | 1 | ✅ Yes | Direct to client (server answers as `34.1.1.1`) |
| **L4 proxy** | 2 | ❌ No, sees Google proxy `35.191.0.10` | Back through the LB |
| **L7 application** | 2 | ❌ No, the client IP is in `X-Forwarded-For` | Back through the LB |

### Inside a GCP L7 load balancer

```mermaid
flowchart LR
    FR[Forwarding rule<br/>public IP + port] --> TP[Target proxy<br/>decrypts HTTPS]
    TP --> UM[URL map<br/>matches host + path]
    UM --> BS[Backend service<br/>health checks + algorithm]
    BS --> BE[Backends<br/>VMs or GKE pods]
```

---

## Troubleshooting quick reference

| Symptom | Check first |
|---|---|
| Site does not open at all | **Forwarding rule:** are the IP and port correct? |
| Browser shows a security warning | **Target proxy:** is the certificate valid? |
| Wrong page or 404 | **URL map:** is the path rule correct? |
| 502 or 503 error | **Backend service:** are backends healthy? Does the firewall allow health-check ranges? |

```bash
# Handy GCP commands for the checks above
gcloud compute forwarding-rules list                                 # 1. front door: IP and port
gcloud compute ssl-certificates list                                 # 2. certificate status
gcloud compute url-maps describe <URL_MAP> --global                  # 3. host and path rules
gcloud compute backend-services get-health <BACKEND_SVC> --global    # 4. backend health
gcloud compute firewall-rules list \
  --filter="sourceRanges:(35.191.0.0/16 130.211.0.0/22)"             # 5. health-check firewall rules
```

---

## Repository structure

```text
gcp-lb-github-repo/
├── README.md
└── docs/
    └── Load_Balancers_Guide_Aslam_Chandio.pdf   # full 11-page illustrated guide
```

## References

- [Google Cloud Load Balancing documentation](https://cloud.google.com/load-balancing/docs)
- [AWS Elastic Load Balancing documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
- [AWS Elastic Load Balancing features](https://aws.amazon.com/elasticloadbalancing/features/)

> IP addresses in this guide are examples only.

## Author

**Aslam Chandio**, Cloud & DevOps Engineer (GCP · AWS · Kubernetes · Terraform)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-aslam--chandio-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/aslam-chandio)

If this guide helped you, please ⭐ star the repo and share it.

---

<sub>An independent learning guide. Not an official Google Cloud or AWS document. All product names belong to their respective owners.</sub>
