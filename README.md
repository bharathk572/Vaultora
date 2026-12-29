# Vaultora

Vaultora is an online banking simulator built by [Bharath K](https://github.com/bharathk572) and [Ahamed Jaseem](https://github.com/Ahmed-O28) for the System Design Lab at SSN College of Engineering. This repository contains Bharath's copy of the lab project.

Customers can transfer funds, save beneficiaries, pay bills and view transaction receipts. An admin dashboard manages customer accounts and billers. All balances and transactions are simulated.

## System design

The React frontend sends requests to a Spring Boot API. The lab uses four PostgreSQL instances to explore sharding and Redis to share state between backend instances.

| Component | What to look for |
| --- | --- |
| [Rate limiter](backend/src/main/java/com/banking/systemdesign/ratelimiter) | A Redis Lua script consumes tokens atomically. An in-memory limiter handles Redis outages. |
| [Autocomplete](backend/src/main/java/com/banking/service/BankingAutocompleteService.java) | A trie supports prefix searches for billers and saved beneficiaries. Redis caches suggestions. |
| [Shard routing](backend/src/main/java/com/banking/systemdesign/sharding) | The backend maps records to database shards and manages their connections. |
| [Transaction IDs](backend/src/main/java/com/banking/systemdesign/idgenerator) | Snowflake-style IDs identify transactions across nodes. |
| [Receipt links](backend/src/main/java/com/banking/systemdesign/urlshortener) | Short codes point to saved receipts. |

Bharath contributed to the Spring Boot backend, including the rate limiter and autocomplete. Ahamed also maintains [his copy of the project](https://github.com/Ahmed-O28/Vaultora).

## Run locally

Use Java 21, Maven, Node.js 20 or later, and Docker Compose. Run these commands from the repository root to start PostgreSQL, Redis and the API.

```sh
docker compose up -d
cd backend
mvn spring-boot:run
```

In a second terminal, start the frontend from the repository root.

```sh
cd frontend
npm ci
npm run dev
```

Open [Vaultora](http://localhost:3000) and sign in with the seeded demo account `alice@bank.local`, password `password123` and MPIN `1234`. Try typing `City` in the biller search to find City Electric Co.

The API listens on port 8081. PostgreSQL uses ports 5432–5435 and Redis uses port 6380. Keep this lab setup local. The sample credentials and default signing key are for development only.

## Checks

Run `mvn test` in `backend` for the H2 test suite and `npm run build` in `frontend` for the production build. The H2 tests do not exercise the full PostgreSQL cluster.
