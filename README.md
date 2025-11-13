# KPI Dashboard

A web application for creating dashboards using Key Performance Indicators (KPIs). The project provides a backend implemented in Go and a frontend built with React to create, manage, and visualize KPI metrics.

## Purpose

This application helps teams track and visualize KPIs in customizable dashboards so stakeholders can monitor performance and make data-driven decisions.

## Features

- Create and manage KPIs (name, description, target, frequency)
- Organize KPIs into dashboard views
- Visualize KPIs with charts and tables
- Export or share dashboard snapshots

## Architecture

- Backend: Go — REST API, data processing, and serving static assets if desired
- Frontend: React — interactive dashboard UI and visualizations

## Tech stack

- Go (backend)
- React (frontend)
- Node.js & npm/yarn (frontend tooling)
- Git (version control)

## Prerequisites

- Go (recommended >= 1.20)
- Node.js (recommended LTS) and npm or yarn
- Git (to clone and push to remote)

## Repository / Module path advice

If you host the repo on GitHub, use the repository path as the Go module path, for example:

`github.com/<your-username>/KPI_Dashboard` or `github.com/<your-username>/KPI_Dashboard/backend` (if you want the module scoped to the `backend` folder).

To check your remote URL and convert it to a module path, run (PowerShell):

```powershell
cd backend
git remote get-url origin
# convert the output `https://github.com/<user>/KPI_Dashboard.git` -> module path `github.com/<user>/KPI_Dashboard`
```

## Quick start

Follow these steps to run the project locally.

1) Backend (Go)

```powershell
cd backend
# If you don't have a go.mod yet, initialise it (replace with your module path):
# go mod init github.com/<your-username>/KPI_Dashboard/backend
go mod tidy            # add and verify dependencies
go mod download        # download modules to cache
go run .               # run the backend (requires a main package)
```

2) Frontend (React)

```powershell
cd frontend
npm install            # or `yarn`
npm start              # starts the dev server
```

## Build for production

- Build frontend: `cd frontend && npm run build` (or `yarn build`).
- Serve built frontend from a static host or configure the Go backend to serve the `frontend/build` (or `dist`) folder.

## Git notes (if you see branch errors)

If you get `src refspec main does not match any` it usually means you haven't committed yet or your branch name differs. Example commands to create an initial commit and push:

```powershell
cd C:\Users\rashi\Desktop\KPI_dashboard
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

If your remote is missing, add it first:

```powershell
git remote add origin https://github.com/<your-username>/KPI_Dashboard.git
```

## Contributing

Contributions are welcome. Fork, create a branch, and open a pull request. Please add tests for new functionality when applicable.

## License

Add a `LICENSE` file with the project's license (e.g., MIT).

---

If you'd like, I can also:
- initialize the Go module in `backend` (run `go mod init`), or
- run `go mod tidy` and `npm install` for you now.

