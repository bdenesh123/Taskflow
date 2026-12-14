
# TaskFlow

### A full-stack task and project management application

TaskFlow is a full-stack web application designed to help individuals and teams organise projects, manage tasks and keep track of their daily activities in one place.

Originally built to solve a personal productivity problem, the application evolved into a platform that combines project management, team collaboration and personal task management.

**[Live Demo](https://taskflow-labs-v1.vercel.app/login)**

---

## Overview

TaskFlow started with a simple idea: having a reliable place to manage everyday tasks and reminders across different devices.

What began as a personal productivity solution gradually evolved into a broader project management application. It provides two ways to organise work:

- **Project Management:** Create projects, organise tasks, manage project members and collaborate within shared workspaces.
- **Personal Tasks:** Manage everyday activities, reminders and individual to-dos independently of projects.

The application was also an opportunity to explore production-oriented engineering practices, including Docker containerisation, automated CI/CD workflows and multi-platform deployment.

## Features

### Project Management
- Create, update and manage projects.
- Organise project activities through structured task management.
- Track task progress using statuses and priorities.
- Manage project members and collaboration.

### Personal Task Management
- Create, edit and delete personal tasks.
- Organise everyday activities and reminders.
- Set task priorities and due dates.
- Track task completion.

### Authentication & Account Management
- JWT-based authentication.
- Protected application routes and API endpoints.
- Account settings and management.
- Account deactivation and permanent deletion workflows.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Vue 3, TypeScript, Vite, Tailwind CSS |
| Backend | Node.js, NestJS, TypeScript |
| Database | PostgreSQL |
| Data Access | Knex.js, Objection.js |
| Authentication | JSON Web Tokens (JWT) |
| Containerisation | Docker, Docker Buildx |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry (GHCR) |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |
| Database Hosting | Neon |

## Architecture

TaskFlow follows a client-server architecture, with a Vue.js frontend communicating with a NestJS REST API.

The backend handles business logic, authentication, data access and communication with the PostgreSQL database.

```mermaid
flowchart TB
    U[User] --> FE[Vue 3 Frontend]
    FE -->|HTTP / REST API| API[NestJS Backend]
    API --> AUTH[JWT Authentication]
    API --> DB[(PostgreSQL Database)]
```

### Application Infrastructure

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | Neon PostgreSQL |

## Docker & CI/CD

TaskFlow uses Docker to containerise the backend application and GitHub Actions to automate the build, validation and deployment workflow.

### Docker

The NestJS backend uses a multi-stage Docker build to produce a production-ready image.

Key implementation details:
- Multi-stage Docker builds.
- Separation of build-time and production dependencies.
- Production container configuration.
- Non-root container execution.
- Multi-platform image builds for AMD64 and ARM64 architectures.

### CI/CD Pipeline

GitHub Actions automates the application validation and backend delivery process whenever changes are pushed to the main branch.

```mermaid
flowchart TD
    A[Push to Main] --> B[GitHub Actions]
    B --> C[Backend CI]
    B --> D[Frontend CI]
    C --> E{CI Successful?}
    D --> E
    E -->|Yes| F[Build Docker Image]
    F --> G[Multi-platform Build]
    G --> H[Publish to GHCR]
    H --> I[Trigger Render Deploy Hook]
    I --> J[Deploy Backend]
```

The workflow includes:

1. **Continuous Integration**
   - Install project dependencies.
   - Run backend linting and automated tests.
   - Build the backend application.
   - Build the frontend application.

2. **Docker Image Publishing**
   - Build the backend Docker image using Docker Buildx.
   - Generate AMD64 and ARM64 images.
   - Publish images to GitHub Container Registry.
   - Tag images with `latest` and the corresponding commit SHA.

3. **Continuous Deployment**
   - Trigger the Render deployment hook after successful image publishing.
   - Deploy the updated backend image to Render.

This workflow provides an automated path from source code changes to a deployed backend application.

## Getting Started

Follow these instructions to run TaskFlow locally.

### Prerequisites

- Node.js 24
- npm
- PostgreSQL database or a compatible hosted PostgreSQL instance
- Git

Docker is optional if you want to run the backend using its container image.

### Clone the Repository

```bash
git clone https://github.com/bdenesh123/Taskflow.git

cd Taskflow
```

### Backend Setup

Navigate to the backend directory:

```bash
cd taskflow-api
```

Install dependencies:

```bash
npm install
```

Configure the required environment variables in a `.env` file.

Start the development server:

```bash
npm run start:dev
```

### Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd taskflow-web
```

Install dependencies:

```bash
npm install
```

Configure the frontend API base URL to point to your local backend.

Start the development server:

```bash
npm run dev
```

The frontend and backend should now be running locally.

> Note: Check the project's environment configuration and package scripts for the exact required variables and commands.

## Deployment

TaskFlow is deployed using the following services:

- **Vercel:** Frontend hosting.
- **Render:** Containerised NestJS backend hosting.
- **Neon:** Managed PostgreSQL database.
- **GitHub Container Registry:** Docker image storage.
- **GitHub Actions:** Automated CI/CD pipeline.

## What I Learned

Building TaskFlow provided practical experience across the full software development lifecycle, including:

- Designing and developing a full-stack application.
- Building REST APIs using NestJS.
- Designing relational database schemas with PostgreSQL.
- Implementing JWT authentication and authorisation.
- Managing frontend and backend integration.
- Containerising applications using Docker.
- Creating production-ready multi-stage Docker builds.
- Building multi-platform Docker images.
- Automating testing, builds and deployment workflows using GitHub Actions.
- Publishing and managing container images through GHCR.
- Deploying containerised applications to a cloud hosting environment.

## Project Links

- **Live Application:** https://taskflow-labs-v1.vercel.app/login
- **GitHub Repository:** https://github.com/bdenesh123/Taskflow

---

Built as an independent full-stack development project.
