# donet-crash Here we have an ASP.NET Core Web API that exposes endpoints like /health, /weatherforecast (demo), and /api/products (real CRUD). It uses middleware for request logging and global error handling, and it uses EF Core + SQLite to persist products, with migrations to create/update the database schema. You can run it locally and verify behavior via Swagger or curl. Tests run in ~1–2 seconds to validate basic functionality.
🚀 CrashApi — Production-Ready ASP.NET Core Web API (.NET 9)
A clean, interview-ready ASP.NET Core Web API demonstrating production fundamentals:
Layered architecture (Controllers → Services → Data)
Entity Framework Core + SQLite with migrations
Global exception handling via middleware
Structured logging using ILogger
RESTful CRUD endpoints with pagination
Health check endpoint
Swagger / OpenAPI support
This project is intentionally small but production-shaped, focusing on real-world design decisions rather than toy examples.

📌 Why This Project Exists
This repository demonstrates how I structure a backend API for:
Maintainability
Observability
Testability
Clean separation of concerns
The goal is not feature volume — it is correct architectural defaults.

🧱 Architecture Overview
CrashApi/
├── Controllers/        # HTTP endpoints (thin controllers)
├── Services/           # Business logic layer
├── Data/               # EF Core DbContext + migrations
├── Models/             # Domain entities (POCOs)
├── Contracts/          # DTOs for requests / responses
├── Middleware/         # Cross-cutting concerns
├── Migrations/         # EF Core schema migrations
├── appsettings.json
├── Program.cs          # Dependency injection & pipeline
└── CrashApi.csproj
Design Principles
Controllers orchestrate, services decide
Business logic does not live in controllers
Errors are handled centrally
Logging is structured, not ad-hoc

🧰 Tech Stack
.NET SDK: 9.x
ASP.NET Core Web API
Entity Framework Core 9.x
SQLite (development database)
Swagger / OpenAPI
ILogger for structured logging

▶️ Running the Application
1️⃣ Restore dependencies
dotnet restore
2️⃣ Run the API
dotnet run --project CrashApi/CrashApi.csproj
Swagger UI (development):
http://localhost:5112/swagger
Port may vary depending on your environment.

🗄️ Database & Migrations
This project uses EF Core migrations for schema management.
Create database (if not already created)
dotnet tool run dotnet-ef -- database update \
  --project CrashApi/CrashApi.csproj \
  --startup-project CrashApi/CrashApi.csproj
A SQLite database file (crashapi.db) will be created locally.

🔌 API Endpoints
Health
GET /health
Response:
{ "status": "ok", "utc": "2025-01-01T12:00:00Z" }
Products
GET    /api/products?page=1&pageSize=20
GET    /api/products/{id}
POST   /api/products
PUT    /api/products/{id}
DELETE /api/products/{id}
Example: Create a product
curl -X POST http://localhost:5112/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Widget","price":19.99,"stock":10}'

⚠️ Error Handling
All unhandled exceptions are processed by global exception middleware.
Errors return consistent JSON responses:
{
  "error": "Unexpected error",
  "traceId": "0HMABC123XYZ"
}
This keeps controllers clean and improves observability.

📈 Logging
Request/response lifecycle is logged via middleware
Business actions are logged in the service layer
Uses ILogger<T> for structured, queryable logs

🔒 Security Notes
Authentication and authorization are intentionally not implemented to keep the demo focused.
The architecture is designed to easily support:
JWT authentication
Role-based authorization
API gateway integration

🚧 Possible Enhancements
JWT authentication with [Authorize]
Integration tests for full CRUD workflows
SQL Server provider swap
Dockerfile + CI pipeline
FluentValidation for request validation

## Authentication (JWT demo)
This repo includes a minimal JWT example:
- `POST /api/auth/login` returns a Bearer token (demo accepts any non-empty creds)
- `/api/products/*` is protected with `[Authorize]`

Example:
```bash
TOKEN=$(curl -s -X POST http://localhost:5112/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"john","password":"test"}' | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")

curl -i http://localhost:5112/api/products -H "Authorization: Bearer $TOKEN"

