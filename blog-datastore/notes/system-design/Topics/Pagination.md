---
id: 1252f732-8128-4c96-a6e0-2421b17cf5bf
tags:
---
# Pagination

Pagination is the technique of splitting a large result set into smaller, manageable chunks instead of returning everything in one API response.
- Reduces response size and network bandwidth.
- Controls database load and memory consumption.
- Improves API response latency.
- Prevents expensive large-result queries.
- Supports browsing large datasets efficiently.


## Types of pagination

### Offset-based pagination

Client specifies how many records to skip and how many to return.

```text
GET /posts?limit=20&offset=40

# SQL

SELECT *
FROM posts
ORDER BY created_at DESC
LIMIT 20 OFFSET 40;
```

#### Advantages
- Simple to implement.
- Easy to jump to a particular page.
- Useful for small, relatively static datasets.

#### Disadvantages
- Large offsets can be expensive because the database may scan and discard many rows.
- Inserts/deletes between requests can cause duplicates or skipped records.
    ```mermaid
    sequenceDiagram
        participant C as Client
        participant DB as Database
        C->>DB: Page 1: OFFSET 0 LIMIT 2
        DB-->>C: A, B
        Note over DB: New record X inserted at top
        C->>DB: Page 2: OFFSET 2 LIMIT 2
        DB-->>C: B, C
        Note over C: B appears twice
    ```
- Performance often degrades on deep pages.

### Cursor-based pagination (keyset pagination)
The client sends a cursor representing the last item received.


```sql
SELECT *
FROM posts
WHERE (created_at, post_id) < (:last_time, :last_id)
ORDER BY created_at DESC, post_id DESC
LIMIT 20;
```
A good cursor should be based on a deterministic ordering. Multiple posts can have identical timestamps. Without a unique tie-breaker, records may be skipped or repeated.

#### Advantages
- Efficient for deep pagination with a suitable index.
- Avoids scanning and discarding large offsets.
- More stable when new records are inserted before the current cursor.
- Ideal for feeds, timelines, and large collections.

#### Disadvantages
- Cannot easily jump directly to page 100.
- Requires a deterministic ordering.
- Cursor generation and validation add complexity.
- Deletions and updates can still affect traversal semantics.

!!! important "Cursor query"
  Cursor pagination is only efficient when the database has an appropriate index. The index allows the database to seek near the cursor instead of scanning and discarding a large number of rows.

#### Production example

```
{
  "items": [
    {"id": "p101", "createdAt": "2026-11-25T10:00:00Z"},
    {"id": "p100", "createdAt": "2026-11-25T09:59:00Z"}
  ],
  "hasMore": true,
  "nextCursor": "opaque-token"
}
```

```mermaid
flowchart TD
    A["Client requests feed"] --> B["API Gateway"]
    B --> C["Feed Service"]
    C --> D["Validate cursor"]
    D --> E["Query using last-seen key"]
    E --> F["Fetch limit + 1 records"]
    F --> G["Build next cursor"]
    G --> H["Return items + nextCursor"]
    H --> I["Client requests next page"]
```

Fetch `limit + 1` if the client requests 20 records, fetch 21:
- Return the first 20.
- If a 21st record exists, set `hasMore = true`
- Generate the next cursor from the last returned record.
- Otherwise, set `hasMore = false`

### Page-number pagination
The client requests a page number and page size `GET /products?page=3&pageSize=20` 

$$offset = (page - 1) \times pageSize$$

This is usually implemented using offset pagination.

### Token-based pagination

!!! info "About"
    Token-based pagination is an API design approach, not a fundamentally different database pagination algorithm. The token may encode an offset, keyset cursor, or other continuation state.

The server returns an opaque continuation token rather than exposing the underlying cursor. 

```json
{
  "items": ["A", "B", "C"],
  "nextPageToken": "eyJjcmVhdGVkQXQiOi..."
}

GET /posts?pageToken=eyJjcmVhdGVkQX...
```

Useful when:
- Pagination involves multiple data sources.
- Queries have complex ordering or filtering.
- The backend wants to hide cursor implementation details.
- The token needs to carry query state or a snapshot identifier.


## Pagination in distributed systems
Each shard returns its local top N results. The service merges them into a globally ordered result and returns the requested page.

```mermaid
flowchart TD
    A["Pagination request"] --> B["Feed Service"]
    B --> C["Shard 1"]
    B --> D["Shard 2"]
    B --> E["Shard 3"]
    C --> F["Merge sorted results"]
    D --> F
    E --> F
    F --> G["Return top N records"]
```