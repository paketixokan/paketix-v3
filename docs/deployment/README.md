# Deployment Guide

## Environments
- Development: Local Docker Compose
- Staging: Kubernetes on DigitalOcean
- Production: Multi-region K8s on AWS

## Infrastructure
- [Kubernetes Configs](./kubernetes/)
- [Terraform Modules](./terraform/)
- [Monitoring Setup](./monitoring/)

## CI/CD Pipeline
- GitHub Actions for CI
- ArgoCD for GitOps
- Automated rollbacks
