# Docker Node App

A minimal Node.js + Express web app, fully containerized with Docker. Ready to open in VS Code and push to GitHub.

## Project structure

```
docker-node-app/
├── public/
│   └── index.html        # Simple frontend page
├── src/
│   └── server.js         # Express server
├── .dockerignore
├── .gitignore
├── docker-compose.yml
├── Dockerfile
├── package.json
└── README.md
```

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- [VS Code](https://code.visualstudio.com/) (recommended extension: "Docker" by Microsoft — VS Code will prompt you via `.vscode/extensions.json`)
- [Git](https://git-scm.com/) installed
- A GitHub account

## 1. Open the project in VS Code

Unzip the project, then:

```bash
cd docker-node-app
code .
```

## 2. Run it with Docker

**Option A — Docker Compose (recommended):**

```bash
docker compose up --build
```

**Option B — Plain Docker commands:**

```bash
docker build -t docker-node-app .
docker run -p 3000:3000 docker-node-app
```

Then open **http://localhost:3000** in your browser. You should see the demo page with two buttons that call the API.

To stop it (Compose): press `Ctrl+C`, then `docker compose down`.

## 3. Run it without Docker (optional, for local dev)

```bash
npm install
npm start
```

Visit http://localhost:3000.

## 4. Push to your own GitHub repository

Inside the `docker-node-app` folder:

```bash
git init
git add .
git commit -m "Initial commit: Dockerized Node.js app"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

> Create the empty repository on GitHub first (no README/license, to avoid merge conflicts), then copy its URL into the `git remote add` command above.

## API endpoints

| Method | Path          | Description                  |
|--------|---------------|-------------------------------|
| GET    | `/`           | Serves the demo frontend page |
| GET    | `/api/health` | Returns server health status |
| GET    | `/api/hello?name=YourName` | Returns a greeting |

## Customizing

- Change the port by setting the `PORT` environment variable (in `docker-compose.yml` or your shell).
- Add npm packages with `npm install <package>` — they'll be picked up automatically the next time you run `docker compose up --build`.
- Edit `public/index.html` for the frontend, `src/server.js` for backend routes.

## License

MIT — use this freely as a starting point for your own projects.
