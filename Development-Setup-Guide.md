# Development Setup

Netra is designed to be "Clone & Run".

## Prerequisites

*   **Docker Desktop** (or Docker Engine + Compose Plugin)
*   **Git**
*   **WSL 2** (if on Windows)/Debian (recommended) 

## Quick Start via Docker

1.  **Clone the Repo**
    ```bash
    git clone https://github.com/PoojasPatel013/Netra.git
    cd Netra
    ```

2.  **Start the Stack**
    ```bash
    docker compose up --build -d
    ```

3.  **Verify Services**
    *   **UI**: [http://localhost:3000](http://localhost:3000)
    *   **API**: [http://localhost:8000/docs](http://localhost:8000/docs)
    *   **Redis Commander**: [http://localhost:8081](http://localhost:8081)
    *   **Neo4j**: [http://localhost:7474](http://localhost:7474) (Auth: `neo4j` / `netra-secret`)

## Project Structure

```
Netra/
├── deploy/             # Infrastructure scripts
├── netra/
│   ├── api/            # FastAPI App
│   ├── core/           # Shared Logic (Graph Models, Stream Wrappers)
│   ├── workers/        # Worker Entrypoints
│   │   ├── ingest.py
│   │   └── ml_analysis.py
│   └── ui/             # React App
└── docker-compose.yml
```

## Running Tests

To run the test suite inside the container:

```bash
docker compose exec api pytest
```
