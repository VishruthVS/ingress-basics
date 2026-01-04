# Backend Service

Simple Express + PostgreSQL API running on Kubernetes.

## Database Connection

The app connects to PostgreSQL using:
```
postgres://postgres:postgres@db:5432/postgres
```

**Note**: Since we're running in the `backend-team` namespace, the connection uses just `db` as the hostname instead of the full DNS name `db.default.svc.cluster.local`. Services in the same namespace can talk to each other using short names.

## Endpoints

- `GET /users` - Fetch all users
- `POST /users` - Create a new user (send `{ "name": "John" }`)

## Local Development

To install dependencies:

```bash
bun install
```

To run:

```bash
bun run index.ts
```

## Building for Kubernetes

The Docker image needs to be built for `linux/amd64` to work with most Kubernetes clusters:

```bash
docker buildx build --platform linux/amd64 -t vishruthvs/k8-prac:3 --push .
```

This project was created using `bun init` in bun v1.2.2. [Bun](https://bun.sh) is a fast all-in-one JavaScript runtime.
