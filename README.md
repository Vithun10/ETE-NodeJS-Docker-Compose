# Task 3 — Node.js, GitHub Actions and Docker Compose

## Deploy locally (Windows PowerShell)

1. Start Docker Desktop.
2. Open PowerShell in this folder.
3. Run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\deploy.ps1
```

Or run directly:

```powershell
docker compose up -d --build
docker compose ps
```

Open:
- Application: http://localhost:3000
- Health check: http://localhost:3000/health

## Stop the application

```powershell
docker compose down
```

## Remove containers and MongoDB persistent data

```powershell
docker compose down -v
```

## Git and GitHub quick setup

Create an empty GitHub repository first, then run these commands in this folder (replace the URL):

```powershell
git init
git add .
git commit -m "Initial Node.js application with Docker Compose"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

For the feature branch / Pull Request demonstration:

```powershell
git switch -c feature/health-endpoint
# Make a small change to app.js and save it
git add .
git commit -m "Add health endpoint"
git push -u origin feature/health-endpoint
```

Open the GitHub repository and create a Pull Request from `feature/health-endpoint` into `main`. Merge it on GitHub.

The GitHub Actions workflow in `.github/workflows/build.yml` runs on pushes and pull requests to `main`.

## Docker Hub (optional if time permits)

```powershell
docker login
docker tag ete-nodejs-app:1.0 YOUR-DOCKERHUB-USERNAME/ete-nodejs-app:1.0
docker push YOUR-DOCKERHUB-USERNAME/ete-nodejs-app:1.0
```

Replace `YOUR-DOCKERHUB-USERNAME` with your Docker Hub username.
