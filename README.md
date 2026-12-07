# Reliable Webhook Processor

A webhook processing system built using NestJS, Next.js, PostgreSQL, TypeScript, and Docker. It handles incoming webhook events with duplicate detection, background processing, and automatic retries.

## Tech Stack
- Backend: NestJS, TypeScript
- Frontend: Next.js, React
- Database: PostgreSQL, TypeORM
- Infrastructure: Docker, Docker Compose

## Architecture
1. Receive and validate webhook events through the NestJS API.
2. Store events in PostgreSQL.
3. Detect duplicate events using unique event IDs.
4. Background workers claim and process pending events.
5. Retry failed events according to the retry policy.
6. Mark successfully processed or permanently failed events.

Workers coordinate through PostgreSQL using database locking and event leases.

## Correctness Guarantees
- Duplicate event detection.
- Persistent event storage.
- Concurrent worker coordination.
- Automatic retries for failed events.
- Recovery of events with expired leases.

## Known Limitations
- External actions may execute more than once if a worker crashes before updating the event status.
- Long-running tasks may exceed lease timeouts.
- Exactly-once execution of external side effects is not guaranteed.

## Design Decisions
- PostgreSQL for persistent storage and transaction support.
- NestJS for modular backend development.
- Next.js for the frontend dashboard.
- Docker Compose for running all services together.
- Multiple workers for concurrent processing.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/ananta-ladane/Reliable_Webhook_Processor.git
cd Reliable_Webhook_Processor
```

Start the application:

```bash
docker compose up --build
```

This should start the backend, frontend, PostgreSQL, and at least two workers.

Stop the application:

```bash
docker compose down
```

## What I'd Do Next
- Add automated tests for retries and duplicate events.
- Improve worker recovery and lease management.
- Add monitoring and structured logging.
- Improve error handling and idempotency.


Project: Reliable Webhook Processor
