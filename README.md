# RetailFlow

RetailFlow is a Java 21 and Spring Boot service that tracks how retail entities change over time. A store can report that an item is back in stock, and another service can look up its current status, review its history, or subscribe to state changes through Kafka.

## How an event moves through RetailFlow

```mermaid
flowchart TD
    API["POST /events"] --> Ingest["Event ingestion"]
    Consumer["Kafka consumer · business-events"] --> Ingest
    Ingest --> Process["Check event ID and apply change"]
    Process --> DB[("PostgreSQL · state, audit, processed IDs")]
    Ingest -->|PROCESSED only| Output["Kafka · business-state-changed"]
    Consumer -.->|Listener failure| DLT["Kafka · business-events-dead-letter"]
```

Both entry points call the same [ingestion service](src/main/java/com/retailflow/event_intelligence/service/BusinessEventIngestionService.java). Two identifiers serve different purposes.

- **`entityId`** identifies the item across updates. It also serves as the Kafka key for outgoing state changes.
- **`eventId`** identifies one change. When the service recognizes a previously processed ID, it returns `DUPLICATE_IGNORED` and skips the state update, audit insert, and Kafka publication.

For a new event, the [processing service](src/main/java/com/retailflow/event_intelligence/service/EventProcessingService.java) saves the current state, audit entry, and processed ID in one PostgreSQL transaction. After that transaction commits, the ingestion service calls the Kafka publisher.

## Run locally

Install JDK 21, Maven, Docker with Compose, and curl. Run the following commands from the repository root. The application runs on the host and uses [Docker Compose](docker-compose.yml) for its dependencies.

```bash
docker compose up -d postgres redis zookeeper kafka
docker compose ps
```

Once PostgreSQL is healthy and Kafka is ready, start the application.

```bash
mvn spring-boot:run
```

In a second terminal, check the service.

```bash
curl -sS http://localhost:8080/actuator/health
```

The [local configuration](src/main/resources/application.yml) uses port `8080` for HTTP, `5432` for PostgreSQL, `6379` for Redis, and `9092` for Kafka. Actuator also exposes `/actuator/metrics` and `/actuator/prometheus`.

## Try a restock event

Send a status change for item `item-1001`.

```bash
curl -i -X POST http://localhost:8080/events \
  -H 'Content-Type: application/json' \
  -d '{
    "eventId": "evt-restock-001",
    "entityId": "item-1001",
    "entityType": "ITEM",
    "eventType": "STATUS_CHANGED",
    "sourceSystem": "STORE_APP",
    "previousStatus": "OUT_OF_STOCK",
    "newStatus": "AVAILABLE",
    "occurredAt": "2026-05-19T10:00:00Z"
  }'
```

The first submission of this event ID returns HTTP `202 Accepted` with the following body.

```json
{
  "eventId": "evt-restock-001",
  "entityId": "item-1001",
  "processingStatus": "PROCESSED",
  "currentStatus": "AVAILABLE"
}
```

**Run the same POST again.** The response still has HTTP status `202`, but `processingStatus` changes to `DUPLICATE_IGNORED`. Check the state and audit history below. In this sequential example, the history contains one entry for `evt-restock-001` after both requests.

```bash
curl -sS http://localhost:8080/entities/item-1001/state
curl -sS http://localhost:8080/entities/item-1001/events
```

To record another change for the same item, keep the `entityId` and supply a new `eventId`. The [request model](src/main/java/com/retailflow/event_intelligence/api/BusinessEventRequest.java) defines the required fields and validation rules.

## Query current state with GraphQL

```bash
curl -sS http://localhost:8080/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ entityState(entityId: \"item-1001\") { currentStatus lastEventId lastSourceSystem } }"}'
```

The [GraphQL resolver](src/main/java/com/retailflow/event_intelligence/graphql/EntityStateGraphQLController.java) reads directly from PostgreSQL. The [REST query service](src/main/java/com/retailflow/event_intelligence/service/EntityQueryService.java) caches current state in Redis for up to five minutes. Event processing evicts the item's cache entry. History reads go directly to PostgreSQL, ordered by `occurredAt` descending.

## Processing guarantees and limits

- **Concurrent duplicates.** Checking an event ID and recording it are separate operations. Two simultaneous requests can both pass the initial check.
- **Event ordering.** Updates apply in processing order. A late event can overwrite the current state even when its `occurredAt` timestamp is older.
- **Kafka delivery.** A failure between database commit and Kafka publication can leave a saved change without a notification. The [consumer error handler](src/main/java/com/retailflow/event_intelligence/config/KafkaConfig.java) routes listener failures to the dead-letter topic with zero retries. It handles the incoming consumer path only.

## Tests and cleanup

```bash
mvn test
```

The [JUnit and Mockito tests](src/test/java/com/retailflow/event_intelligence/kafka) cover consumer delegation, publication after a `PROCESSED` result, and suppression of publication after a `DUPLICATE_IGNORED` result. They use mocks and can run without the Docker services.

Stop the application with Ctrl+C, then stop the local dependencies.

```bash
docker compose stop kafka zookeeper redis postgres
```
