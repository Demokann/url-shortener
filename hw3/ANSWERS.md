# HW-3 Answers

## 1. What is the difference between a readiness and a liveness probe?

A readiness probe checks whether a container is ready to serve traffic.
When it fails, Kubernetes stops sending Service traffic to that Pod,
but does not restart the container because of that failure.

A liveness probe checks whether a container is still functioning.
After repeated failures, Kubernetes restarts the container.

In my app, /ready checks database connectivity, while /health checks
whether the application responds.

## 2. Why is a Secret not the same as encryption?

A Kubernetes Secret separates sensitive values from application code
and configuration, but its data is normally represented using base64.
Base64 is encoding, not encryption, and can easily be decoded.

Encryption at rest must be configured separately. Access permissions
are also needed to control who can read Secrets.

## 3. What happens when a container crosses its memory limit?

The container may be stopped for using too much memory. Kubernetes
reports this as OOMKilled and restarts it in this Deployment.

