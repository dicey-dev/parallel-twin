# Spark on Kubernetes + AWS Infrastructure

## DevOps / Networking / Linux Learning Roadmap

**Goal:**
Build deep operational understanding while implementing Spark workloads on Kubernetes using AWS infrastructure (EC2, ECS, EKS).

**Background Assumptions**

- Strong Linux familiarity
- Experience with bare-metal deployments
- Moderate cloud knowledge
- Running Spark workloads on Kubernetes cluster

---

# Phase 1 — Linux & Systems Foundations (Refresher)

Even with experience, cloud-native infrastructure benefits from deeper understanding of the Linux kernel and networking stack.

## Core Linux Topics

### Process & Resource Management

- cgroups (v1 vs v2)
- namespaces
- process scheduling
- ulimits
- memory management
- NUMA basics

### Filesystems & Storage

- overlayfs
- ext4 vs xfs
- mount namespaces
- block devices
- ephemeral vs persistent storage

### Networking Internals

- TCP/IP stack
- iptables vs nftables
- conntrack
- routing tables
- network namespaces
- bridges & veth pairs

### Observability Tools

- `strace`
- `lsof`
- `tcpdump`
- `ss`
- `netstat`
- `perf`
- `iostat`
- `vmstat`
- `htop`

### Hands-on Experiments

- Create network namespaces manually
- Connect namespaces using veth
- Simulate Kubernetes pod networking
- Inspect cgroups created by containers
- Trace network packets between containers

Checklist

- [ ] Understand Linux namespaces
- [ ] Understand cgroups resource limits
- [ ] Debug networking with tcpdump
- [ ] Inspect container filesystem layers
- [ ] Use strace to debug processes

---

# Phase 2 — Container Fundamentals

Kubernetes abstractions become much easier when container internals are understood.

## Core Concepts

### Containers

- OCI specification
- container runtime
- image layers
- union filesystem
- container lifecycle

### Runtimes

- containerd
- runc
- CRI interface

### Image System

- Dockerfile layering
- image caching
- registries
- security scanning

### Networking

- bridge networking
- host networking
- port mapping
- DNS inside containers

### Hands-on

- Build minimal images
- Inspect image layers
- Run containers with resource limits
- Use `ctr` instead of docker
- Analyze container namespaces

Checklist

- [ ] Understand OCI container model
- [ ] Understand container networking
- [ ] Understand container storage
- [ ] Debug container runtime issues
- [ ] Inspect container namespaces manually

---

# Phase 3 — Kubernetes Deep Dive

Since your Spark cluster runs on Kubernetes, this is the most important section.

## Kubernetes Architecture

### Control Plane

- API server
- scheduler
- controller manager
- etcd

### Worker Node

- kubelet
- kube-proxy
- container runtime

### Core Objects

- Pods
- Deployments
- StatefulSets
- Jobs
- DaemonSets
- Services
- ConfigMaps
- Secrets

### Networking

- CNI plugins
- pod networking model
- cluster DNS
- service discovery
- kube-proxy

### Storage

- Persistent Volumes
- Storage Classes
- CSI drivers

### Security

- RBAC
- service accounts
- network policies
- pod security

### Observability

- logs
- events
- metrics server
- Prometheus

---

## Spark on Kubernetes

Important Spark concepts when deployed on K8s.

### Architecture

- driver pod
- executor pods
- scheduler backend
- spark operator

### Resource Management

- executor scaling
- dynamic allocation
- pod resource limits

### Networking

- driver communication
- service discovery
- driver host configuration

### Debugging

- executor pod failures
- image pull issues
- memory OOM

### Hands-on

- Deploy Spark jobs via `spark-submit`
- Debug executor pod crashes
- Scale executors dynamically
- Inspect driver/executor logs

Checklist

- [ ] Understand pod lifecycle
- [ ] Understand service networking
- [ ] Debug failed pods
- [ ] Configure resource requests/limits
- [ ] Deploy Spark jobs on cluster

---

# Phase 4 — AWS Infrastructure

You will interact with multiple compute platforms.

## EC2

### Concepts

- AMIs
- instance types
- security groups
- EBS vs instance storage
- IAM roles

### Networking

- VPC
- subnets
- routing tables
- internet gateway
- NAT gateway

### Hands-on

- launch instances manually
- connect via SSH
- configure security groups
- analyze network flows

Checklist

- [ ] Understand EC2 networking
- [ ] Understand IAM roles
- [ ] Understand EBS storage
- [ ] Configure instance security

---

## ECS

### Concepts

- task definitions
- services
- Fargate vs EC2
- load balancing

### Networking

- awsvpc mode
- service discovery
- security groups per task

Checklist

- [ ] Deploy container service on ECS
- [ ] Debug task failures
- [ ] Inspect task networking

---

## EKS

This is where Spark runs.

### Concepts

- managed control plane
- node groups
- autoscaling
- IAM roles for service accounts

### Networking

- AWS VPC CNI
- pod IP allocation
- ENI limits

### Hands-on

- deploy cluster
- inspect node groups
- debug CNI networking
- inspect kube-proxy rules

Checklist

- [ ] Understand AWS VPC CNI
- [ ] Understand node autoscaling
- [ ] Understand IAM roles for pods
- [ ] Debug pod networking

---

# Phase 5 — Cloud Networking (Critical)

Many Spark issues come from networking.

## Core Concepts

- CIDR
- routing
- NAT
- DNS
- TLS
- load balancing

## AWS Networking

- VPC architecture
- security groups
- NACLs
- VPC peering
- private vs public subnets

## Kubernetes Networking

- pod-to-pod networking
- service networking
- ingress controllers

Hands-on

- trace network from pod → EC2 → internet
- capture packets with tcpdump
- inspect kube-proxy iptables rules

Checklist

- [ ] Understand packet flow in VPC
- [ ] Understand Kubernetes service routing
- [ ] Understand DNS resolution inside pods
- [ ] Debug network connectivity issues

---

# Phase 6 — DevOps & Infrastructure

## Infrastructure as Code

Learn one deeply.

Options:

- Terraform
- Pulumi
- CloudFormation

Checklist

- [ ] Deploy VPC using IaC
- [ ] Deploy EKS cluster
- [ ] Manage infrastructure versioning

---

## CI/CD

Concepts

- artifact pipelines
- container build pipelines
- automated deployments

Tools

- GitHub Actions
- GitLab CI
- ArgoCD

Checklist

- [ ] Build container images automatically
- [ ] Deploy Spark jobs via CI
- [ ] Rollback deployments

---

# Phase 7 — Observability

Critical for distributed systems like Spark.

## Logging

- Fluentbit
- Loki
- ELK stack

## Metrics

- Prometheus
- Grafana

## Tracing

- OpenTelemetry
- Jaeger

Checklist

- [ ] Monitor Spark executor metrics
- [ ] Collect Kubernetes metrics
- [ ] Visualize cluster resource usage

---

# Phase 8 — Performance & Scaling

Topics

- Spark executor tuning
- CPU vs memory bottlenecks
- shuffle performance
- autoscaling clusters

Hands-on

- run large Spark jobs
- measure executor scaling
- analyze network bottlenecks

Checklist

- [ ] Understand Spark shuffle
- [ ] Tune executor memory
- [ ] Identify bottlenecks

---

# Phase 9 — Production Reliability

Concepts

- failure domains
- retry strategies
- idempotency
- distributed system debugging

Checklist

- [ ] Handle executor crashes
- [ ] Implement retry strategies
- [ ] Ensure job resiliency

---

# Suggested Learning Order

Week 1–2

- Kubernetes deep dive
- container internals

Week 3–4

- AWS networking
- EKS architecture

Week 5–6

- Spark on Kubernetes internals

Week 7–8

- observability and performance tuning

---

# High-Value Experiments

These will maximize learning.

### Experiment 1

Trace a Spark executor network path.

```
executor pod
→ kubernetes service
→ VPC networking
→ EC2 instance
```

Observe packets with tcpdump.

---

### Experiment 2

Kill executor pods and observe recovery.

---

### Experiment 3

Scale Spark executors dynamically and analyze cluster behavior.

---

### Experiment 4

Break networking intentionally (security groups / network policy) and debug.

---

# Recommended Mental Model

Think in **layers**:

```
Linux kernel
↓
Containers
↓
Kubernetes
↓
AWS infrastructure
↓
Spark distributed system
```

Mastering each layer makes debugging dramatically easier.

---

# End Goal

By the end of this journey you should be comfortable debugging issues across:

- Linux kernel
- container runtime
- Kubernetes scheduler
- AWS networking
- Spark distributed execution
