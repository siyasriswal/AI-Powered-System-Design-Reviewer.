# AI-Powered System Design Reviewer

An interactive tool for reviewing microservice architectures. Describe a system design in the web interface, analyze its service topology, review detected architecture smells and health scores, and explore suggested refactoring changes.

The project combines graph analysis with a Graph Neural Network (GNN). It uses Tarjan’s algorithm to detect strongly connected components and a trained model to analyze architecture patterns.

## Contents

- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Requirements](#requirements)
- [Run locally on Windows](#run-locally-on-windows)
- [Train the model](#train-the-model)
- [Services and ports](#services-and-ports)
- [Troubleshooting](#troubleshooting)

## What it does

- Lets you create or review a microservice topology in the web application
- Identifies architecture smells, including single points of failure, circular dependencies, shared databases, long synchronous chains, hub dependencies, and service intimacy
- Calculates health sub-scores for reliability, scalability, coupling, and availability
- Shows architecture analysis results in the interface
- Evaluates proposed topology changes and reports their predicted score impact

## How it works

1. The React frontend collects the architecture design and sends it to the Spring Boot backend.
2. The backend handles application requests and database integration.
3. The backend communicates with the FastAPI AI engine for architecture analysis.
4. The AI engine represents the design as a graph and runs graph analysis and GNN inference.
5. Analysis results are returned to the frontend for display.

## Architecture

```mermaid
flowchart LR
    User["User"] --> Frontend["React frontend"]
    Frontend --> Backend["Spring Boot backend"]
    Backend --> Database["PostgreSQL"]
    Backend --> AI["FastAPI AI engine"]
    AI --> Graph["Graph analysis and GNN"]
    Graph --> AI
    AI --> Backend
    Backend --> Frontend
```

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS |
| Backend | Java 21, Spring Boot 3, Maven |
| AI service | Python, FastAPI, Uvicorn |
| Graph learning | PyTorch, PyTorch Geometric, GraphSAGE, GATv2 |
| Graph analysis | NetworkX, Tarjan’s strongly connected components algorithm |
| Database | PostgreSQL 16 |
| Local database setup | Docker Desktop and Docker Compose |

## Project structure

```text
MiniProject-01/
├── ai-engine/
│   ├── main.py                  # FastAPI application
│   ├── service.py               # Graph analysis and model inference
│   ├── train_reviewer_gnn.py    # Model and synthetic data training code
│   ├── arch_smell_gnn.pt        # Pre-trained model weights
│   └── requirements.txt
├── backend/
│   ├── pom.xml                  # Maven dependencies and build configuration
│   ├── compose.yaml             # PostgreSQL Docker Compose configuration
│   └── src/
├── docker/
│   └── init.sql                 # Database initialization script
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   └── src/
├── docker-compose.yml
└── README.md
```

## Requirements

Install these tools before starting the application:

- Git
- Node.js and npm
- Python 3.11
- Java Development Kit (JDK) 21
- Apache Maven
- Docker Desktop

Check that the commands are available in a new VS Code terminal:

```powershell
node -v
npm.cmd -v
py -3.11 --version
java -version
mvn -v
docker compose version
```

## Run locally on Windows

Open the project’s root folder in VS Code. Start each service in a separate terminal and keep all three terminals open while using the application.

### 1. Start the AI engine

In the first terminal:

```powershell
cd ai-engine
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

The AI service runs at `http://localhost:8000`. Its interactive API documentation is at `http://localhost:8000/docs`.

### 2. Start the backend

Make sure Docker Desktop is running. In a second terminal:

```powershell
cd backend
mvn spring-boot:run
```

Spring Boot uses the `compose.yaml` file in the backend folder to start PostgreSQL. The backend runs at `http://localhost:8080`.

### 3. Start the frontend

In a third terminal:

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev
```

Open the **Local** URL printed by Vite. It is usually `http://localhost:5173`.

## Train the model

The repository includes pre-trained weights in `ai-engine/arch_smell_gnn.pt`, so training is optional.

To train the model, open another terminal:

```powershell
cd ai-engine
.\.venv\Scripts\python.exe train_reviewer_gnn.py
```

## Services and ports

| Service | Address |
|---|---|
| Frontend | `http://localhost:5173` |
| Spring Boot backend | `http://localhost:8080` |
| FastAPI AI engine | `http://localhost:8000` |
| AI engine API documentation | `http://localhost:8000/docs` |
| PostgreSQL | `localhost:5432` |

## Troubleshooting

- **`py -3.11` cannot find Python:** Install Python 3.11, then restart VS Code and check `py -3.11 --version`.
- **`mvn` is not recognized:** Install Apache Maven, add its `bin` folder to your Windows `Path`, and restart VS Code.
- **`docker` is not recognized:** Install Docker Desktop, start it, and reopen the VS Code terminal.
- **Port already in use:** Stop the other process using that port, then restart the affected service.
- **The frontend loads but analysis does not work:** Check that the AI engine and backend terminals are still running.

## License

Add a license if you want others to reuse or distribute this project. Until you add one, GitHub users can view the code, but you have not granted them an open-source license to reuse it.
