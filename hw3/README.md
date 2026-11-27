# HW-3: URL Shortener on Kubernetes

My HW-2 FastAPI + PostgreSQL application, deployed in the Killercoda
Kubernetes playground.

App image: `demokanturan/url-shortener:hw3-v1`

## How to apply

Copy the k8s folder into Killercoda, then run from that folder:

```bash
kubectl apply --dry-run=client -f .

kubectl create secret generic url-shortener-secret \
  --from-literal=DB_PASSWORD=hw3-demo-password

kubectl apply -f configmap.yaml
kubectl apply -f postgres.yaml
kubectl rollout status deployment/db --timeout=180s

kubectl apply -f app.yaml
kubectl rollout status deployment/url-shortener --timeout=180s
```

The password above is a demo value. Create the Secret once in a fresh
environment.

## How to check

```bash
kubectl get pods
kubectl describe pod -l app=url-shortener

kubectl port-forward service/url-shortener 8000:8000
```

Leave port forwarding running. In a second Killercoda terminal:

```bash
curl -i http://localhost:8000/health
curl -i http://localhost:8000/ready

curl -sS -X POST http://localhost:8000/shorten \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'

curl -i http://localhost:8000/REPLACE_WITH_RETURNED_SHORT_CODE
```

## What I observed

- Both Pods showed 1/1 Ready, Running, and zero restarts.
- /health and /ready returned HTTP 200.
- Shortening the HW-3 GitHub URL returned short code Q4YAvb.
- Opening /Q4YAvb returned HTTP 307 with the original GitHub URL
  in the Location header.
- Screenshots are included in the screenshots folder.

PostgreSQL uses temporary emptyDir storage. Its data is lost if
the database Pod is deleted or replaced.

