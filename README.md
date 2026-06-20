# Customer 360 Sync — MuleSoft Integration

An API-led integration that synchronizes customer data between Salesforce and a PostgreSQL database, exposed through a unified Customer 360 API. Built with Mule 4 and deployed end-to-end on CloudHub 2.0.

## Architecture

This project follows MuleSoft's API-led connectivity pattern across three layers.

**System layer** — `sf-system-api` and `db-system-api` each wrap a single backend (Salesforce, Postgres) and expose plain CRUD operations. Nothing downstream ever talks to Salesforce or the database directly; everything goes through these two APIs.

**Process layer** — `customer-sync-process-api` owns the actual sync logic. It pulls accounts from `sf-system-api`, compares them against `db-system-api`, and creates or updates records as needed. Because a full sync can take a couple of minutes, the sync endpoint is asynchronous: it accepts the request, kicks off the work in the background, and returns immediately. Progress is checked separately via a status endpoint.

**Experience layer** — `customer360-experience-api` is the single public-facing API. It merges Salesforce and database data into one unified customer view, proxies sync triggers and status checks, and exposes a health check across all three downstream services. Nothing outside this project should ever need to know the System or Process APIs exist.

```
Client
  |
  v
Experience API  (customer360-experience-api)
  |
  +--> Process API  (customer-sync-process-api)
  |        |
  |        +--> System API  (sf-system-api)   --> Salesforce
  |        +--> System API  (db-system-api)   --> PostgreSQL (Neon)
  |
  +--> System API  (sf-system-api)   [direct, for the merged 360 view]
  +--> System API  (db-system-api)   [direct, for the merged 360 view]
```

All four applications are deployed independently on CloudHub 2.0 and communicate with each other over HTTPS using their public CloudHub URLs.

## Tech stack

- Mule runtime 4.4.x, Anypoint Studio
- Salesforce connector — OAuth 2.0 (Username-Password flow), Object Store V2 for token persistence
- Database connector — PostgreSQL (Neon, free tier)
- APIkit + RAML 1.0 for all four APIs
- DataWeave 2.0 for all transformations
- Deployed to CloudHub 2.0 (Edge release channel)

## Endpoints

### sf-system-api
| Method | Path | Description |
|---|---|---|
| GET | `/accounts` | List Salesforce accounts |
| GET | `/accounts/{id}` | Get a single account |
| POST | `/accounts` | Create an account in Salesforce |
| PUT | `/accounts/{id}` | Update an account in Salesforce |

### db-system-api
| Method | Path | Description |
|---|---|---|
| GET | `/customers` | List customers |
| GET | `/customers/{id}` | Get a single customer |
| POST | `/customers` | Create a customer record |
| PUT | `/customers/{id}` | Update a customer record |
| DELETE | `/customers/{id}` | Delete a customer record |
| PUT | `/customers/sync/{sf_account_id}` | Update sync status by Salesforce account ID |

### customer-sync-process-api
| Method | Path | Description |
|---|---|---|
| POST | `/sync` | Trigger a full sync (async — returns 202 immediately) |
| GET | `/sync/status` | Current sync status of all customers |
| POST | `/sync/account/{sf_account_id}` | Sync a single account |

### customer360-experience-api
| Method | Path | Description |
|---|---|---|
| GET | `/customers` | Unified 360 view — merged Salesforce + database data |
| GET | `/customers/{sf_account_id}` | Single unified customer view |
| POST | `/sync` | Trigger sync (proxies to process API, async) |
| GET | `/sync/status` | Sync status (proxies to process API) |
| GET | `/health` | Health check across all three downstream APIs |

## Design decisions worth calling out

**Async sync instead of a long-held request.** The first version of `/sync` ran the entire loop synchronously and held the HTTP connection open until all 50 records finished. On CloudHub this regularly hit gateway timeouts and returned 500s, even though the sync itself was succeeding. The fix was to wrap the sync logic in Mule's `async` scope: the endpoint now returns `202 Accepted` immediately, the actual work runs in the background, and `/sync/status` is polled separately to check progress. This also matches how most real-world systems handle long-running jobs — trigger, acknowledge, poll — rather than blocking on the result.

**Partial failure is treated as a normal outcome, not an error.** A full sync can have some records fail (missing fields, transient API errors) without the entire batch failing. Each record is synced inside its own `try`/`error-handler` block, so one bad record doesn't stop the other 49. The response reports `synced`, `failed`, and `total` counts, with status `PARTIAL` when some records fail — this is closer to how production sync jobs actually behave than an all-or-nothing approach.

**Salesforce OAuth required Object Store V2.** Locally, Mule holds the OAuth token in memory, which is fine since the app never restarts. On CloudHub, the app can restart or redeploy at any time, which wipes in-memory state — this caused the `OAuth authorization dance not yet performed` error. The fix was wiring the Salesforce connector's `oauth-store-config` to a persistent Object Store V2 instance, so the token survives restarts.

## Issues hit during CloudHub deployment (and how they were resolved)

**Port mismatch — app deployed and showed "Running" but every request returned 502.** CloudHub 2.0 routes all public HTTPS traffic to port 8081 internally, regardless of what port the app is configured to listen on. The Mule app itself was healthy and had started cleanly, which made this confusing at first since nothing in the logs indicated a problem. Setting `http.port = 8081` in the Runtime Manager properties (overriding the local default of 8082/8083/8084) resolved it immediately.

**Stale deployments serving old code.** A couple of times, redeploying after a code change kept executing the previous version's logic — confirmed via log messages that referenced flow names from the old XML. A plain redeploy wasn't enough; the fix was a full Maven clean, forced dependency update, deleting the application from Runtime Manager entirely, and redeploying fresh.

**OAuth flow choice for server-to-server integration.** Authorization Code flow (the one the Connected App was originally set up for) requires a browser redirect, which doesn't fit a backend service running on CloudHub with no user present. Switching to the Username-Password OAuth flow, paired with Object Store V2 for token persistence, was the right fit for this kind of unattended, service-to-service connection.

**SOQL field error on Account.** Initial queries selected `PersonEmail`, which only exists on Person Accounts — a non-default Salesforce feature. Standard Business Accounts don't have that field, which raised a "no such column" error. Switching to `Email` resolved it.

## Local setup

Each of the four projects can be run independently in Anypoint Studio. They expect:

- A Salesforce Developer org with a Connected App (Consumer Key/Secret) and OAuth scopes `full` + `refresh_token`
- A free Neon PostgreSQL project with a `customers` table (schema below)
- `application.yaml` populated per project with the relevant credentials and downstream API hosts/ports

```sql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    sf_account_id VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    phone VARCHAR(50),
    industry VARCHAR(100),
    annual_revenue DECIMAL(15,2),
    billing_city VARCHAR(100),
    billing_country VARCHAR(100),
    sync_status VARCHAR(20) DEFAULT 'PENDING',
    last_synced_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

Run order locally: `sf-system-api` and `db-system-api` first, then `customer-sync-process-api`, then `customer360-experience-api`, since each layer depends on the one below it being up.
