# Dockerfile Cheatsheet — React + Nginx

## Multi-Stage Build — Why?
Stage 1 builds the app → Stage 2 serves it. Everything from Stage 1 (Node, npm, source code, node_modules) is **discarded**. Final image is ~45MB vs ~1GB.

---

## Stage 1 — Build

```dockerfile
FROM node:24-alpine as builder
```
> Node.js on minimal Alpine Linux. `as builder` names the stage for Stage 2 to reference.

```dockerfile
ENV NODE_ENV=production
```
> Tells frameworks to enable production optimisations.

```dockerfile
RUN mkdir -p /app && chown -R node:node /app
WORKDIR /app
```
> Create `/app`, give ownership to unprivileged `node` user, set as working directory.

```dockerfile
COPY --chown=node:node package*.json ./
RUN npm ci --omit=dev
```
> ⚡ **Cache trick** — copy package files first, install deps, THEN copy source. `npm ci` is strict/deterministic (requires lock file). Layer stays cached until `package.json` changes.

```dockerfile
COPY --chown=node:node . .
RUN npm run build
```
> Copy source, compile React app → outputs to `/app/build`.

---

## Stage 2 — Serve

```dockerfile
FROM nginxinc/nginx-unprivileged:alpine3.23-perl
```
> Fresh start — no Node.js. Unprivileged = runs as non-root. ⚠️ Default port is **8080** not 80.

```dockerfile
COPY --from=builder /app/build /usr/share/nginx/html
```
> Pull only the compiled output from Stage 1. Nothing else crosses this boundary.

```dockerfile
COPY nginx.conf /etc/nginx/conf.d/default.conf
```
> Custom config — needed for React Router support.

```dockerfile
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
> `EXPOSE` is documentation only. `daemon off` keeps Nginx in foreground so Docker doesn't kill the container.

---

---

## nginx.conf

```nginx
server {
    listen 80;
```
> Virtual server listening on port 80. ⚠️ Change to `8080` if using `nginx-unprivileged`.

```nginx
    root /usr/share/nginx/html;
    index index.html;
```
> `root` — base directory where Nginx looks for files. `index` — default file served for `/`.

```nginx
    gzip on;
    gzip_types text/plain text/css application/json application/javascript ...;
```
> Compress responses before sending. Typically 60-70% size reduction on JS/CSS bundles. Only text formats listed — images are already compressed, gzipping them wastes CPU.

```nginx
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public immutable";
    }
```
> Match static asset URLs by extension (`~*` = case-insensitive regex).
> `expires 1y` — browser caches for 1 year, never re-requests.
> `immutable` — don't even revalidate, file will never change.
> Safe because Vite/Webpack hash filenames (`main.a3f9c2.js`) — new content = new filename = cache miss automatically.

```nginx
    location / {
        try_files $uri $uri/ /index.html;
    }
```
> The React Router fix. Try in order:
> 1. `$uri` — exact file match (`/assets/logo.png` → found ✅)
> 2. `$uri/` — directory match (rarely hits)
> 3. `/index.html` — fallback for everything else
>
> Without this, `/dashboard` returns 404 because no file called `dashboard` exists on disk. With it, Nginx falls back to `index.html` and React Router handles the URL client-side.

---

## Key Concepts

| Concept | Why it matters |
|---|---|
| `COPY package*.json` before `COPY . .` | Caches `npm ci` layer — saves 2-3 min per build |
| `npm ci` over `npm install` | Locks exact versions, faster, deterministic |
| Multi-stage build | Strips Node/npm/source from final image |
| `daemon off` | Keeps Nginx as PID 1 so container stays alive |
| `nginx-unprivileged` | Runs as non-root — security best practice |

## Common Gotchas

- `nginx-unprivileged` → default port is **8080**, not 80
- `NODE_ENV=production` before `npm ci` can break builds if build tools are in devDependencies
- No `package-lock.json` → `npm ci` will fail
- No `.dockerignore` → `node_modules` gets copied into image, bloating it