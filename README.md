# Kubernetes Deployment Guide

A comprehensive production-ready guide for deploying containerized applications on Kubernetes clusters with best practices, manifests, Helm charts, and operational guidelines.

## Overview

This repository contains battle-tested configurations and guides for deploying applications on Kubernetes at scale. Whether you're managing small microservices or enterprise-grade infrastructure, you'll find practical examples, architectural patterns, and deployment strategies tailored for real-world scenarios.

## Architecture

```
┌─────────────────────────────────────────────────┐
│         Kubernetes Cluster Architecture         │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │         Control Plane                   │   │
│  │  ┌──────────┐  ┌──────────────────┐    │   │
│  │  │ API Srv  │  │ Scheduler/Ctrl   │    │   │
│  │  └──────────┘  └──────────────────┘    │   │
│  │  ┌──────────┐  ┌──────────────────┐    │   │
│  │  │ etcd DB  │  │ Cloud Controller │    │   │
│  │  └──────────┘  └──────────────────┘    │   │
│  └─────────────────────────────────────────┘   │
│                                                 │
│  ┌──────────────┐  ┌──────────────┐           │
│  │  Worker 1    │  │  Worker 2    │           │
│  ├──────────────┤  ├──────────────┤           │
│  │ kubelet      │  │ kubelet      │           │
│  │ container    │  │ container    │           │
│  │ kube-proxy   │  │ kube-proxy   │           │
│  ├──────────────┤  ├──────────────┤           │
│  │ Pods & Svcs  │  │ Pods & Svcs  │           │
│  └──────────────┘  └──────────────┘           │
│                                                 │
│  ┌──────────────────────────────────────┐     │
│  │  Ingress Controller & Load Balancer  │     │
│  └──────────────────────────────────────┘     │
│                                                 │
└─────────────────────────────────────────────────┘
```

## Project Structure

```
kubernetes-deployment-guide/
├── README.md
├── manifests/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── persistent-volume.yaml
│   ├── ingress.yaml
│   ├── networkpolicy.yaml
│   └── rbac.yaml
├── helm/
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── templates/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── configmap.yaml
│   │   └── ingress.yaml
│   └── values-prod.yaml
├── monitoring/
│   ├── prometheus.yaml
│   ├── grafana.yaml
│   └── alerts.yaml
└── docs/
    ├── DEPLOYMENT.md
    ├── TROUBLESHOOTING.md
    └── BEST_PRACTICES.md
```

## Quick Start

### Prerequisites

- Kubernetes 1.21+
- kubectl configured to access your cluster
- Helm 3.0+ (for Helm deployments)
- Docker (for building custom images)

### Basic Deployment

```bash
# Apply Kubernetes manifests
kubectl apply -f manifests/

# Verify deployment
kubectl get deployments
kubectl get pods
kubectl get services

# Check pod logs
kubectl logs -f <pod-name>

# Port forward to access service locally
kubectl port-forward svc/<service-name> 8080:80
```

### Helm Deployment

```bash
# Install release
helm install my-release ./helm

# Upgrade release
helm upgrade my-release ./helm

# Check release status
helm status my-release

# Rollback if needed
helm rollback my-release 1
```

## Key Kubernetes Objects

### Deployments

Manage replicated applications with automatic scaling and rolling updates.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: myapp:1.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 10
```

### Services

Expose pods internally and externally.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app-service
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```

### ConfigMaps & Secrets

Manage application configuration and sensitive data.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  config.yaml: |
    debug: false
    port: 8080
---
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  db-password: cGFzc3dvcmQxMjM=  # base64 encoded
```

### Ingress

Manage external HTTP/HTTPS routing.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-service
            port:
              number: 80
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
```

## Best Practices

### Resource Management

- Always define resource requests and limits
- Use horizontal pod autoscaling (HPA) for dynamic workloads
- Implement pod disruption budgets for availability
- Monitor resource usage with Prometheus/Grafana

### Security

- Run containers as non-root users
- Use network policies to restrict traffic
- Implement role-based access control (RBAC)
- Scan images for vulnerabilities
- Use sealed secrets or external secret managers
- Enable pod security policies

### High Availability

- Deploy across multiple availability zones
- Use cluster autoscaling
- Implement health checks (liveness & readiness probes)
- Configure pod affinity rules
- Use persistent volumes for stateful data

### Deployment Strategy

- Use rolling updates (gradual replacement)
- Implement canary deployments with service mesh
- Blue-green deployments for risk mitigation
- Test in staging environment first
- Use GitOps for infrastructure as code

## Helm Chart Guide

Helm simplifies Kubernetes deployments with templating and package management.

### Chart Structure

```
helm/
├── Chart.yaml           # Chart metadata
├── values.yaml          # Default values
├── values-prod.yaml     # Production overrides
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── configmap.yaml
    ├── ingress.yaml
    └── NOTES.txt
```

### Installation

```bash
# Add repository
helm repo add myrepo https://charts.example.com
helm repo update

# Install chart
helm install my-app myrepo/app -f values-prod.yaml

# List releases
helm list

# View release details
helm get values my-app
helm get manifest my-app
```

## Monitoring & Observability

### Prometheus Setup

Monitor cluster and application metrics.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: prometheus
spec:
  type: ClusterIP
  ports:
  - port: 9090
  selector:
    app: prometheus
```

### Logging with ELK/Loki

Centralized log aggregation and analysis.

```bash
# View pod logs
kubectl logs <pod-name>

# Stream logs from multiple pods
kubectl logs -f -l app=myapp

# View previous pod logs (after crash)
kubectl logs <pod-name> --previous
```

## Troubleshooting

### Common Issues

```bash
# Pod not starting
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous

# Service connectivity issues
kubectl exec -it <pod-name> -- sh
kubectl get svc
kubectl get endpoints

# Resource constraints
kubectl top nodes
kubectl top pods
kubectl describe node <node-name>

# Network troubleshooting
kubectl run debug --image=nicolaka/netshoot -it -- /bin/bash
kubectl logs <pod-name> | grep ERROR
```

## Production Considerations

1. **Cluster Setup**: Use managed services (AKS, EKS, GKE)
2. **Storage**: Implement persistent volume management
3. **Networking**: Configure service mesh (Istio/Linkerd)
4. **RBAC**: Enforce least privilege access
5. **Backup**: Regular etcd backups and cluster snapshots
6. **Disaster Recovery**: Multi-region failover strategies
7. **Cost Optimization**: Right-sizing and spot instances

## Advanced Topics

### Custom Resource Definitions (CRDs)

Extend Kubernetes with custom resources.

### Operators

Automate complex application management.

### Service Mesh (Istio/Linkerd)

Advanced traffic management and observability.

### GitOps with ArgoCD

Declarative infrastructure management.

## Resources

- [Official Kubernetes Documentation](https://kubernetes.io/docs)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview)
- [Helm Documentation](https://helm.sh/docs)
- [CNCF Kubernetes Resources](https://www.cncf.io/kubernetes)

## Support & Contribution

For questions, issues, or contributions:

1. Open an issue on GitHub
2. Submit pull requests for improvements
3. Follow Kubernetes contribution guidelines
4. Reference official documentation for complex topics

## License

MIT License - feel free to use and modify for your infrastructure projects.

---

*Last Updated: 2025*
*Maintained for production Kubernetes deployments*
