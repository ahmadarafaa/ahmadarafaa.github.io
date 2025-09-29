---
layout: post
title: "EFK Stack on Kubernetes: Implementing Effective Log Management"
date: 2025-09-28 10:30:00 +0000
categories: [devops, kubernetes, logging]
tags: [kubernetes, efk, fluentd, elasticsearch, kibana, logging, monitoring]
excerpt: "Implementing EFK stack for Kubernetes centralized logging with intelligent pattern detection, multi-namespace support, and reduced resource consumption compared to traditional ELK setups."
---

Managing logs across distributed Kubernetes environments presents unique challenges, especially when dealing with multiple microservices across different namespaces. While ELK stack (Elasticsearch, Logstash, Kibana) has been a proven solution for log management, it requires maintaining both Filebeat DaemonSets for log shipping and Logstash deployments for processing before forwarding to Elasticsearch. After working with ELK stack in Kubernetes clusters, I migrated to the EFK approach, which simplifies the architecture by using Fluentd to both collect and process logs, sending them directly to Elasticsearch. This reduces resource consumption significantly, as Fluentd is more lightweight than Logstash while providing comparable functionality.

**TL;DR - Ready to deploy?** Skip to [Quick Installation](#quick-installation) for the streamlined setup process.

<!--more-->

## The Challenge of Distributed Logging

Consider a typical Kubernetes environment with dozens of pods across multiple services. When issues arise, troubleshooting becomes complex without centralized logging.

The traditional approach involves checking individual pod logs:

```bash
$ kubectl logs pod-1 -n production
# Nothing useful here...

$ kubectl logs pod-2 -n production
# Still looking...

$ kubectl logs pod-3 -n production
# This is getting ridiculous...
```

This approach reveals logs scattered across:
- 20+ microservices
- Multiple namespaces (production, staging, development)
- Different log formats for each service
- No correlation mechanism between services.

A centralized logging solution was essential - one that would aggregate logs, provide searchability, and facilitate effective troubleshooting.

## The EFK Stack Solution

After evaluating various logging solutions, the EFK stack emerged as the most suitable option:
- **Elasticsearch** for storing and indexing logs.
- **Fluentd** for collecting and processing logs.
- **Kibana** for visualizing and searching through everything.

Most existing EFK tutorials focus on either oversimplified scenarios or overly complex enterprise configurations. The goal was to create a solution that addresses real-world requirements while maintaining reasonable complexity.

The resulting implementation has significantly improved our logging capabilities and operational efficiency.

## Key Features of This Implementation

### Real-World Scenario Support

Typical EFK configurations assume simple single-namespace deployments. Production environments require more sophisticated handling:
- Multiple namespaces with varying logging requirements.
- Specialized log parsing for specific patterns (alerts, security events).
- Differentiated retention policies based on log type.
- Comprehensive security controls.

This implementation addresses these requirements through flexible configuration options:

- **Single namespace with alert processing**: `configs/fluentd-single-namespace-alert-config.yaml`
- **Cluster-wide collection (excluding system namespaces)**: `configs/fluentd-all-except-system-config.yaml`
- **Multi-tenant centralized setup**: `configs/fluentd-multi-namespace-centralized-alert-config.yaml`

### Efficient DaemonSet Architecture

Rather than implementing sidecar containers or complex routing mechanisms, the DaemonSet approach offers several advantages:

1. **One Fluentd pod per node** - efficient resource usage.
2. **Automatic log discovery** - it finds new pods without configuration.
3. **Built-in Kubernetes metadata** - every log gets pod/namespace context.
4. **Handles node failures gracefully** - no single point of failure.

### Intelligent Pattern Recognition

The configuration includes automatic detection and parsing of custom log patterns. For applications that generate structured alerts:

```
ALERT user=john,action=login,status=failed,reason=invalid_password
```

Fluentd will automatically extract:
- User: john.
- Action: login.
- Status: failed.
- Reason: invalid_password.

These are automatically routed to a dedicated `alerts_centralized` index for security monitoring, eliminating manual parsing requirements.

## Implementation Guide

### Step 1: Get Elasticsearch Running

The development environment begins with a straightforward Docker Compose configuration:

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

**Important**: This single-node configuration is suitable for development and testing. Production deployments should utilize an Elasticsearch cluster with multiple nodes for high availability, fault tolerance, and scalability.

### Step 2: Configure Fluentd for Your Needs

The configuration strategy employs multiple specialized ConfigMaps rather than a single monolithic file. Deploy the appropriate configuration for your environment using the corresponding YAML files in the configs directory.

Each configuration handles:
- Log collection from `/var/log/containers/`.
- Kubernetes metadata enrichment.
- Custom pattern parsing.
- Intelligent routing to Elasticsearch indices.

### Step 3: Deploy the DaemonSet

The DaemonSet ensures Fluentd runs on every node. **Important**: Use the correct Fluentd image based on your Elasticsearch version:

- **For Elasticsearch 7.x**: `fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch7-1`
- **For Elasticsearch 8.x**: `fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch8-1`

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
        # Choose the appropriate image for your Elasticsearch version
        image: fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch8-1  # For ES 8.x
        # image: fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch7-1  # For ES 7.x
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: config
          mountPath: /fluentd/etc/fluent.conf
          subPath: fluent.conf
```

## Lessons from Production Experience

### Namespace Filtering is Essential

Avoid collecting logs from `kube-system` unless specifically required. Early implementations showed that control plane logs can overwhelm the Elasticsearch cluster without providing actionable insights.

### Index Strategy Matters

Initial implementations used a single index for all logs, which proved inefficient. The current strategy employs:
- `{namespace}_{app}` for regular application logs.
- `alerts_centralized` for security events.
- `cluster-errors` for infrastructure components.

This approach improves search performance and simplifies retention policy management.

### Pattern Detection is Powerful

Automatic parsing of structured log formats significantly reduces analysis time. Field extraction occurs during collection rather than during search, improving query performance.

## Quick Installation

For those ready to deploy the EFK stack, here's the streamlined installation process:

### Prerequisites
- Kubernetes cluster (v1.16+)
- kubectl configured
- Elasticsearch cluster or instance

### Installation Steps

1. **Clone the repository:**
   ```bash
   $ git clone https://github.com/ahmadarafaa/k8s-efk-stack.git
   $ cd k8s-efk-stack
   ```

2. **Configure Elasticsearch connection:**
   Edit `fluentd-solution/configs/elasticsearch-config-and-secret.yaml` to update your Elasticsearch host and credentials:
   ```yaml
   # For single node (development/testing)
   elasticsearch-host: "192.168.1.100"

   # For production cluster (recommended), use comma-separated hosts or load balancer
   # elasticsearch-host: "node1.elastic.com,node2.elastic.com,node3.elastic.com"
   # or use a load balancer: "elastic-lb.company.com"

   elasticsearch-scheme: "https"  # Use HTTPS for production clusters
   # Update credentials - base64 encoded password
   password: Y2hhbmdlbWU=  # Change this!
   ```

   Then apply the configuration:
   ```bash
   $ kubectl apply -f fluentd-solution/configs/elasticsearch-config-and-secret.yaml
   ```

3. **Choose and configure your deployment scenario:**
   ```bash
   # For single namespace with alert processing
   $ kubectl apply -f fluentd-solution/configs/fluentd-single-namespace-alert-config.yaml

   # For cluster-wide collection (recommended for production)
   $ kubectl apply -f fluentd-solution/configs/fluentd-all-except-system-config.yaml

   # For multi-namespace with centralized alerts
   $ kubectl apply -f fluentd-solution/configs/fluentd-multi-namespace-centralized-alert-config.yaml
   ```

4. **Deploy the Fluentd DaemonSet:**

   Before deploying, edit `fluentd-solution/configs/fluentd-daemonset.yaml` to:
   - Reference your chosen ConfigMap name
   - **Use the correct Fluentd image for your Elasticsearch version:**
     - For Elasticsearch 7.x: `fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch7-1`
     - For Elasticsearch 8.x: `fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch8-1`

   Then apply:
   ```bash
   $ kubectl apply -f fluentd-solution/configs/fluentd-daemonset.yaml
   ```

5. **Verify deployment:**
   ```bash
   $ kubectl get pods -l k8s-app=fluentd-logging -n logging
   $ kubectl logs -l k8s-app=fluentd-logging -n logging
   ```

### Configuration Options

The implementation provides multiple configuration files for different scenarios:
- **Single namespace with alert processing**: `configs/fluentd-single-namespace-alert-config.yaml`
- **Cluster-wide collection (excluding system namespaces)**: `configs/fluentd-all-except-system-config.yaml`
- **Multi-tenant centralized setup**: `configs/fluentd-multi-namespace-centralized-alert-config.yaml`

For detailed configuration options, troubleshooting, and advanced setups, visit the <a href="https://github.com/ahmadarafaa/k8s-efk-stack" target="_blank">complete documentation</a>.

## Results

Implementation results demonstrate significant operational improvements:

1. **Significantly improved debugging efficiency** - cross-service issue identification reduced from hours to minutes.
2. **Enhanced incident response** - automated alert parsing and routing.
3. **Simplified compliance** - structured, searchable alert and error logs.
4. **Improved developer experience** - accessible application logs for all team members.

## Future Enhancements

Current development focuses on:
- Prometheus metrics for Fluentd monitoring.
- Automated index lifecycle management.
- Helm chart for streamlined deployment.

The complete implementation is available as open source, including deployment examples and comprehensive documentation explaining the design decisions.

## The Bottom Line

Effective logging in Kubernetes environments requires careful planning but shouldn't be overly complex. This EFK implementation provides comprehensive log collection that facilitates problem resolution rather than creating additional overhead.

For teams seeking reliable centralized logging that reduces operational burden, this configuration offers a solid foundation. The investment in proper log management pays dividends during critical incidents and day-to-day operations.

*Want to see the full implementation? Check out the <a href="https://github.com/ahmadarafaa/k8s-efk-stack" target="_blank">EFK Stack repository</a> with all configurations, deployment examples, and detailed documentation.*