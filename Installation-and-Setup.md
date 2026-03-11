# Installation & Setup

---

## Prerequisites

| Component | Required Version | Purpose |
|---|---|---|
| Python | 3.9+ | Backend runtime |
| Node.js | 14+ | Frontend build toolchain |
| Docker & Docker Compose | Latest | Containerised services (PostgreSQL, MinIO) |
| npm or yarn | Latest | Frontend dependency management |

---

## Backend Setup

**1. Clone the repository**

```bash
git clone https://github.com/gfragi/haic_benchmark_suite.git
cd haic_benchmark_suite/backend
```

**2. Create and activate a virtual environment**

```bash
python3 -m venv bench-env
source bench-env/bin/activate   # Windows: bench-env\Scripts\activate
```

**3. Install Python dependencies**

```bash
pip install -r requirements.txt
```

**4. Run database migrations**

```bash
alembic upgrade head
```

**5. Start the backend server**

```bash
uvicorn app.main:app --reload
# Or from the project root:
PYTHONPATH=backend uvicorn app.main:app --reload
```

The API is available at: **http://localhost:8000**
Interactive Swagger docs: **http://localhost:8000/docs**

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** Swagger UI at `/docs` showing the available API endpoint groups.

---

## Frontend Setup

**1. Navigate to the frontend directory**

```bash
cd frontend
```

**2. Install dependencies**

```bash
npm install
```

**3. Start the development server**

```bash
npm run serve
```

The frontend is available at: **http://localhost:8080**

<!-- SCREENSHOT PLACEHOLDER -->
> 📸 **Screenshot:** The application home screen at `http://localhost:8080` showing the sidebar navigation.

---

## Running with Docker Compose

For a fully containerised deployment (recommended for partners), start all services — backend, frontend, PostgreSQL, and MinIO — with a single command:

```bash
docker-compose up --build
```

> **Note:** Ensure a `.env` file is present at the project root with `MINIO_BUCKET`, database credentials, and any Keycloak configuration before starting.

---

## Environment Variables

| Variable | Example Value | Description |
|---|---|---|
| `MINIO_BUCKET` | `haic-logs` | MinIO bucket name for storing log files and results |
| `MINIO_ENDPOINT` | `localhost:9000` | MinIO server endpoint |
| `DATABASE_URL` | `postgresql://user:pass@localhost/haic` | PostgreSQL connection string |
| `KEYCLOAK_URL` | `http://localhost:8080/auth` | Keycloak URL (if authentication is enabled) |

---

## Testing

**Backend** (pytest):

```bash
cd backend
pytest
```

**Frontend** (Jest):

```bash
cd frontend
npm run test:unit
```

---

*Next: [HAIC Evaluation Workflow →](HAIC-Evaluation-Workflow)*
