# Simple
```bash
docker build -f Dockerfile.simple -t bun-app-simple .
docker run --rm --name bun-app-simple -p 3000:3000 -e PORT=3000 bun-app-simple
```

# Multi-stage
```bash
docker build -f Dockerfile.multi -t bun-app-multi .
docker run --rm --name bun-app-multi -p 3000:3000 -e PORT=3000 bun-app-multi
```