# Kubernetes Manifests

All the k8s configs live here. The setup includes a backend API, PostgreSQL database, and nginx reverse proxy.

## Structure

- `backend/` - Express API deployment (ClusterIP service, not exposed to internet)
- `db/` - PostgreSQL database (ClusterIP service, internal only)
- `reverse-proxy/` - Nginx ingress (LoadBalancer service, public-facing)

## Namespace

Everything runs in the `backend-team` namespace. Make sure your kubectl context is set correctly:

```bash
kubectl config view --minify | grep namespace
```

## Service Communication

The reverse proxy talks to the backend using:
```
http://backend.backend-team.svc.cluster.local:3000
```

Since they're in the same namespace, you could use just `backend:3000`, but the full DNS name makes it clearer where things are.

## Testing

The LoadBalancer exposes the service publicly. Try:

```bash
curl http://209.38.127.237/users (GET/POST)
```

with a domain, uncomment the `server_name` line in the nginx config and point your domain's A record to the LoadBalancer IP.

## Deployment Order

1. Apply database first: `kubectl apply -f db/manifest.yml`
2. Apply backend: `kubectl apply -f backend/manifest.yml`
3. Apply reverse-proxy: `kubectl apply -f reverse-proxy/manifest.yml`

Or just apply everything: `kubectl apply -f .`
