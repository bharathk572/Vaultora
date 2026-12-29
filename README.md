# Vaultora

**Online banking simulator built with Spring Boot, React, PostgreSQL and Redis.**

Vaultora lets customers transfer funds, pay bills, manage beneficiaries and share receipts. An admin dashboard provides a separate view of customers, transactions and billers. All accounts and payments are simulated.

[Quick start](#quick-start) · [Try a transfer](#try-a-transfer) · [Architecture](#architecture) · [API checks](#api-checks) · [Testing](#testing)

## Quick start

Install JDK 21, Maven, Node.js 20 or later, npm and Docker with Compose. Start Docker before running the commands below.

### 1. Start the data services

```sh
git clone https://github.com/bharathk572/Vaultora.git
cd Vaultora
docker compose up -d
docker compose ps
```

The [Compose configuration](docker-compose.yml) starts four PostgreSQL 16 instances on ports `5432–5435` and Redis 7 on port `6380`. Wait for all five containers to start before launching the API.

### 2. Start the Spring Boot API

In the same terminal, run the following commands.

```sh
cd backend
mvn spring-boot:run
```

Open the [health endpoint](http://localhost:8081/api/health) and check for `"status": "UP"`.

### 3. Start the React client

Open a second terminal in the repository root.

```sh
cd frontend
npm ci
npm run dev
```

Open [Vaultora at localhost:3000](http://localhost:3000). Vite forwards API requests to Spring Boot on port `8081`.

## Try a transfer

On a fresh database, [the startup routine](backend/src/main/java/com/banking/config/DataInitializer.java) creates sample accounts and saved beneficiaries.

| Email | Password | MPIN |
| --- | --- | --- |
| `alice@bank.local` | `password123` | `1234` |

1. Sign in and open **Transfer Funds**. Select Alice’s account, `ACC-1001`.
2. Type `Bob` in the payee search and select **Bob (Roommate)**, account `ACC-1002`.
3. Enter `25.00`, choose **Proceed with MPIN** and confirm with the demo MPIN.
4. Open **Transactions** to inspect the receipt. On a fresh database, Alice’s balance drops from `$5,000.00` to `$4,975.00`.

> [!IMPORTANT]
> Use fictional data only. The bundled credentials and default JWT signing key are for local development. Keep the demo services off public networks.

## Architecture

```mermaid
flowchart LR
    UI["React 18 · Vite"] -->|HTTP| API["Spring Boot 3.3 · Java 21"]
    API -->|Rate limits and suggestions| Redis["Redis 7"]
    API -->|Accounts and ledger| DB["PostgreSQL · Shard 1"]
    API -->|Shard replication| Shards["PostgreSQL · Shards 2–4"]
```

### How a transfer works

The [transfer service](backend/src/main/java/com/banking/service/TransferService.java) locks both accounts in account-number order to reduce the risk of deadlocks. For a new transfer, it verifies the MPIN and available funds, updates both balances and records a ledger entry in one primary database transaction.

The [shard connection manager](backend/src/main/java/com/banking/systemdesign/sharding/ShardConnectionManager.java) also attempts to copy the transaction and balances to the affected shards. These writes are best effort. A successful transfer confirms the primary write but does not guarantee that every shard has caught up.

| Component | Implementation |
| --- | --- |
| [Rate limiting](backend/src/main/java/com/banking/systemdesign/ratelimiter) | A Redis Lua script checks and updates each token bucket atomically. If Redis is unavailable, each API instance applies the same rules with independent local counters. |
| [Autocomplete](backend/src/main/java/com/banking/service/BankingAutocompleteService.java) | A prefix trie searches active billers and each customer’s saved payees. Suggestions mask account numbers and use saved IDs to distinguish payees with identical nicknames. |
| [Transaction IDs](backend/src/main/java/com/banking/systemdesign/idgenerator) | A Snowflake-style generator combines time, node and sequence values to produce transaction identifiers. |
| [Receipt links](backend/src/main/java/com/banking/systemdesign/urlshortener) | Short codes let customers reopen receipts from a compact URL. |

### Rate limits and search

Each request category has a separate token bucket. Typing a payee’s name uses the autocomplete bucket, so a long search leaves the transfer and payment limits untouched.

| Category | Capacity | Refill |
| --- | ---: | --- |
| Autocomplete | 30 | 5 tokens every second |
| Sign-in and registration, MPIN, transfers, bill payments, beneficiaries and transaction history | 10 per category | 20 tokens every 15 seconds, capped at 10 |

Configure the buckets in [application.properties](backend/src/main/resources/application.properties). When a bucket is empty, the API returns HTTP `429` with the seconds until the next refill in `Retry-After`. Transaction history retries once after that delay. Switching accounts cancels the pending retry.

Biller search matches names, individual words and biller IDs. After a biller status change commits, the next search uses the updated catalog. Adding a saved payee invalidates only that customer’s [cached suggestions](backend/src/main/java/com/banking/service/AutocompleteCache.java).

## API checks

With the backend running, open these endpoints directly in a browser.

| Endpoint | What to check |
| --- | --- |
| [`GET /api/health`](http://localhost:8081/api/health) | The API responds with its service name, status and timestamp. |
| [`GET /api/autocomplete/billers?query=tax&limit=5`](http://localhost:8081/api/autocomplete/billers?query=tax&limit=5) | The suggestions include **Rates & Taxes Office** while that biller is active. |
| [`GET /api/metrics`](http://localhost:8081/api/metrics) | The `rateLimiter` object reports allowed and rejected requests, average decision time and the number of decisions handled by the local fallback. |

## Testing

| Working directory | Command | Purpose |
| --- | --- | --- |
| `backend/` | `mvn test` | Run unit and integration tests with an in-memory H2 database. |
| `frontend/` | `npm run build` | Build the React application into `frontend/dist/`. |

To check shared rate limits and cache invalidation, start a disposable Redis instance on an unused port. For example, run these commands from `backend/` with Docker running.

```sh
docker run --rm -d --name vaultora-test-redis -p 127.0.0.1:6381:6379 redis:7-alpine
mvn "-Dspring.data.redis.port=6381" "-Dtest=RedisIntegrationIT" test
docker stop vaultora-test-redis
```

The H2 suite does not verify replication across PostgreSQL instances. Use the Compose environment to exercise that path.

To stop the demo, press `Ctrl+C` in each application terminal, then run `docker compose down` from the repository root. Docker retains the named database volumes for the next run.
