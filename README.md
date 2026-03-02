# Sample React App (Docker-ready)

This is a sample React app built with Vite and configured for containerized deployment.

## Run locally

```bash
npm install
npm run dev
```

App URL: `http://localhost:5173`

## Build locally

```bash
npm run build
npm run preview
```

Preview URL: `http://localhost:4173`

## Docker build and run

Build the image:

```bash
docker build -t sample-react-app .
```

Run the container:

```bash
docker run --rm -p 8080:80 sample-react-app
```

App URL: `http://localhost:8080`

## Notes

- The Docker image uses a multi-stage build:
  - `node:22-alpine` to build static files.
  - `nginx:1.27-alpine` to serve production assets.
- SPA routing is handled by `nginx.conf` via `try_files ... /index.html`.

