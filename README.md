# LowCortisol Platform

A UPC team API for monitoring water and gas sensors and organizing the response to anomalies. The application models sites and devices, evaluates readings against thresholds, and records alerts and incidents.

**Stack** · .NET 10, ASP.NET Core, Entity Framework Core, PostgreSQL, Docker, and Swagger/OpenAPI.

## Architecture

```mermaid
flowchart TD
    A["REST controllers"] --> B["Workplace and DeviceControl"]
    A --> C["Monitoring and Notification"]
    B --> D["Persistence adapters"]
    C --> D
    D --> E["PostgreSQL"]
```

Kirk Quiliano contributed [device-control REST endpoints](https://github.com/upc-pre-202610-1asi0730-12144-flowalert/lowcortisol-platform/commit/aace169a92eac525c0624560a94a09014970b6a3), [device command queries](https://github.com/upc-pre-202610-1asi0730-12144-flowalert/lowcortisol-platform/commit/4b191f475), and [valve operation queries](https://github.com/upc-pre-202610-1asi0730-12144-flowalert/lowcortisol-platform/commit/3412e9bce). The [bounded-context status](docs/bounded-context-status.md) tracks which modules expose REST endpoints. Plan and Support are future backend areas.

## Run locally

Install the .NET 10 SDK. For persistence checks, run a local PostgreSQL instance and set `ConnectionStrings__DefaultConnection` in your shell to its connection string. For a local demonstration without PostgreSQL, set `Persistence__Provider=InMemory`.

```sh
dotnet restore LowCortisol.Platform.API/LowCortisol.Platform.API.csproj
dotnet run --project LowCortisol.Platform.API/LowCortisol.Platform.API.csproj --launch-profile http
```

Swagger UI runs at `http://localhost:5077/swagger`. The OpenAPI document is at `/swagger/v1/swagger.json`. For production database configuration, the platform accepts `DATABASE_URL`, `ConnectionStrings__DefaultConnection`, or the deployment’s `DATABASE_*` settings.

### PostgreSQL migrations and seed data

With `dotnet-ef` installed, apply existing migrations using:

```sh
dotnet ef database update --project LowCortisol.Platform.API/LowCortisol.Platform.API.csproj
```

Development can create the database on startup. With `Persistence__SeedOnStartup=true`, the demo seeder populates sites, devices, readings, alerts, and incidents when the database has no sites.

## Manual verification

From Swagger, list sites, inspect a site’s physical model, then compare `/api/v1/monitoring/summary`, `/api/v1/thresholds/active`, and the open anomalies, alerts, and incidents. Use test records for write actions. This is a team coursework snapshot with local and [container](Dockerfile) workflows.
