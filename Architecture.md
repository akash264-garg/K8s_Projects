### Architecture

The request path is one straight line:

**Browser → frontend Service → frontend pod(frontend microservice using FLASK) → backend Service → backend pod(backend microserviceusing LLM) → Qwen → back the same way.**

**Why two Services.** The frontend Service is reachable from outside. The backend Service is `ClusterIP` — no external address at all.

### What is inside the backend image

- A Python base image
- The Qwen2.5-0.5B-Instruct model weights, baked in at build time
- The Flask application code (`app.py`)
- gunicorn as the production server

### Steps:

1. Create a Namespace
2. Create a backend deployment
3. Create a frontend deployment
4. Create a backend service (ClusterIP) --> For internal communication
5. Create a frontend service (NodePort) --> For Exposing to Internet
6. Create a HPA to handle backend deployment

   
