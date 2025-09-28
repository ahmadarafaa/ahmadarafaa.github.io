---
layout: post
title: "EFK Stack on Kubernetes: Finally, Logging That Doesn't Make Me Want to Cry"
date: 2025-09-28 10:30:00 +0000
categories: [devops, kubernetes, logging]
tags: [kubernetes, efk, fluentd, elasticsearch, kibana, logging, monitoring]
excerpt: "After wrestling with scattered logs across dozens of pods, I built an EFK stack that actually makes sense. Here's how I tamed the chaos."
---

Let me tell you about the day I almost quit DevOps. I was staring at a production issue at 3 AM, desperately trying to trace a bug across 15 different microservices running in Kubernetes. Each service was logging to its own little corner of nowhere, and I was basically playing detective with a blindfold on.

Sound familiar? If you've ever tried to debug a distributed system without proper log aggregation, you know the pain.

<!--more-->

## The Problem That Nearly Broke Me

Picture this: You've got a beautiful Kubernetes cluster running dozens of pods. Everything looks perfect from the outside. But then something breaks, and you need to find out what happened.

So you start the kubectl logs dance:

```bash
$ kubectl logs pod-1 -n production
# Nothing useful here...

$ kubectl logs pod-2 -n production
# Still looking...

$ kubectl logs pod-3 -n production
# This is getting ridiculous...
```

And that's when you realize you have logs scattered across:
- 20+ microservices
- Multiple namespaces (prod, staging, dev)
- Different log formats for each service
- No way to correlate events across services

I needed something better. Something that would collect all my logs in one place, make them searchable, and actually help me solve problems instead of creating new ones.

## Enter the EFK Stack (My Sanity Saver)

After some research and a lot of trial and error, I settled on the EFK stack:
- **Elasticsearch** for storing and indexing logs
- **Fluentd** for collecting and processing logs
- **Kibana** for visualizing and searching through everything

But here's the thing—most EFK tutorials out there are either too simple (hello world apps) or too complex (enterprise setups with 47 different components). I needed something that worked for real-world scenarios but didn't require a PhD in distributed systems.

So I built my own EFK solution, and honestly? It's been a game-changer.

## What Makes This EFK Stack Different

### It Actually Handles Real-World Scenarios

Most EFK setups assume you have one application in one namespace. Reality is messier:
- Multiple namespaces with different logging needs
- Some logs need special parsing (like alert patterns)
- Different retention policies for different log types
- Security requirements that actually make sense

My solution handles all of this with different configuration options:

```yaml
# Want logs from just one namespace?
fluentd-single-namespace-alert-config

# Need cluster-wide collection (minus system noise)?
fluentd-all-except-system-config

# Running a multi-tenant setup?
fluentd-multi-namespace-centralized-alert-config
```

### Fluentd DaemonSet That Just Works

Instead of fighting with sidecar containers or complex routing, I went with a DaemonSet approach. Here's why it's brilliant:

1. **One Fluentd pod per node** - efficient resource usage
2. **Automatic log discovery** - it finds new pods without configuration
3. **Built-in Kubernetes metadata** - every log gets pod/namespace context
4. **Handles node failures gracefully** - no single point of failure

### Smart Log Pattern Detection

This is where it gets interesting. My setup can automatically detect and parse custom log patterns. For example, if your application logs alerts like this:

```
ALERT user=john,action=login,status=failed,reason=invalid_password
```

Fluentd will automatically extract:
- User: john
- Action: login
- Status: failed
- Reason: invalid_password

And route these to a special `alert-logs` index for security monitoring. No manual parsing, no custom code—it just works.

## The Setup That Actually Works

### Step 1: Get Elasticsearch Running

I start with a simple Docker Compose setup for development:

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.13.4
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=true
      - ELASTIC_PASSWORD=changeme
    ports:
      - "9200:9200"
```

For production, you'd want a proper cluster, but this gets you started.

### Step 2: Configure Fluentd for Your Needs

This is where the magic happens. Instead of one giant configuration file, I created multiple ConfigMaps for different scenarios:

```bash
# For a single namespace with alert processing
kubectl apply -f fluentd-single-namespace-alert-config.yaml

# For cluster-wide collection (excluding system namespaces)
kubectl apply -f fluentd-all-except-system-config.yaml
```

Each configuration handles:
- Log collection from `/var/log/containers/`
- Kubernetes metadata enrichment
- Custom pattern parsing
- Intelligent routing to Elasticsearch indices

### Step 3: Deploy the DaemonSet

The DaemonSet ensures Fluentd runs on every node:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: logging
spec:
  template:
    spec:
      containers:
      - name: fluentd
        image: fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: config
          mountPath: /fluentd/etc/fluent.conf
          subPath: fluent.conf
```

## What I Learned (The Hard Way)

### Namespace Filtering is Your Friend

Don't collect logs from `kube-system` unless you enjoy drowning in noise. I learned this after my Elasticsearch cluster got overwhelmed with control plane logs that I never actually needed.

### Index Strategy Matters

I started with one giant index for everything. Bad idea. Now I use:
- `app-logs-{namespace}` for regular application logs
- `alert-logs-centralized` for security events
- `system-logs` for infrastructure components

This makes searching faster and retention policies much cleaner.

### Pattern Detection is Powerful

The ability to automatically parse structured log formats has saved me countless hours. Instead of manually extracting fields in Kibana, Fluentd does it at collection time.

## The Results

After implementing this EFK stack:

1. **Debugging time cut by 70%** - I can find issues across services in minutes, not hours
2. **Better incident response** - alerts are automatically parsed and routed
3. **Easier compliance** - audit logs are properly structured and searchable
4. **Happy developers** - they can actually find their application logs

## What's Next?

I'm working on adding:
- Prometheus metrics for monitoring Fluentd itself
- Automated index lifecycle management
- Multi-cluster log aggregation
- A proper Helm chart for easier deployment

The code is all open source on my GitHub, with multiple deployment examples and documentation that actually explains why things work the way they do.

## The Bottom Line

Setting up logging in Kubernetes doesn't have to be a nightmare. With the right approach, you can have comprehensive log collection that actually helps you solve problems instead of creating new ones.

If you're tired of the kubectl logs dance and want logging that just works, give this EFK setup a try. Your future self (and your on-call schedule) will thank you.

*Want to see the full implementation? Check out the [EFK Stack repository](https://github.com/ahmadarafaa/efk-stack) with all configurations, deployment examples, and detailed documentation.*