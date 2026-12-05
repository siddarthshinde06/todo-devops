# Task list: CI/CD demo project

Run locally:  docker compose up --build   then open http://localhost

GitHub secrets needed (repo Settings > Secrets and variables > Actions):
DOCKERHUB_USER, DOCKERHUB_TOKEN, STAGING_HOST, PROD_HOST, SSH_USER, SSH_KEY

GitHub environments (Settings > Environments):
- staging
- production  (add "Required reviewers" for the approval gate)

Each server needs Docker installed, port 80 open, and your SSH public key authorized.
Docker Hub repos todo-backend and todo-frontend should be public (or run docker login on the servers).
