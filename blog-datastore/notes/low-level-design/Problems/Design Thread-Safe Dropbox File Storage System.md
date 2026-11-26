---
id: 218769de-cc36-437b-8cd4-0d2999f47497
tags:
---

# Design Thread-Safe Dropbox File Storage System


??? Info "Terminology"
    - **Logical file**: stable identity, name, parent, owner, lifecycle state.
    - **Version**: immutable content snapshot of a logical file.
    - **Manifest**: ordered list of chunk hashes for one version.
    - **Chunk**: byte block stored by content hash; chunks may be deduplicated only when privacy policy permits it.
    - **Resource**: `FILE` or `FOLDER`, the target of a share or link.
    - **Share**: authenticated principal-to-resource grant.
    - **Share link**: bearer-token grant with independent restrictions.

    This separation is essential: names, folders, ACLs, and version history are metadata; bytes live in object storage. Do not store a multi-GB file as one row, load it wholly into memory, or mutate a committed version in place.

## Core requirements — must implement

- [ ] Users create folders; upload, rename, move, delete, restore, and download files.
- [ ] A user shares a file or folder directly with another user at `VIEW`, `COMMENT`, or `EDIT` level.
- [ ] Owners create, expire, password-protect, restrict, or revoke public links.
- [ ] Large uploads resume after failure, verify chunks, and avoid duplicate finalization.


## Extended requirements — discuss if time permits

- [ ] Files retain immutable versions and can restore an earlier version by creating a new current version.
- [ ] Folder access is inherited by descendants; a direct grant can be more specific.
- [ ] Connected devices obtain ordered changes and resolve edit conflicts deterministically.
- [ ] Users list, search, paginate, view activity, and receive asynchronous notifications.

## Non-functional requirements

- [ ] Authorization must use the latest committed grant/revocation for sensitive operations.
- [ ] Metadata writes are atomic within their database transaction; bytes and asynchronous effects are eventually reconciled.
- [ ] Content is streamed; upload and download memory is bounded by a chunk/buffer.
- [ ] Retries are safe through idempotency keys and immutable versions.
- [ ] Audit trails, retention, encryption, rate limits, and abuse controls are included.

## Explicit assumptions

| Area | Assumption |
| :--- | :--- |
| Storage | metadata is in a database; file bytes are chunked and stored in object storage. |
| Users | Users are authenticated; file owner is fixed unless explicitly transferred. |
| Permissions | `VIEW`, `COMMENT`, `EDIT`, `OWNER`; folder permissions inherit to children. |
| Conflict | Upload/update includes `baseVersionId`; stale writes create a conflict or fail—never silently overwrite. |
| Uploads | Large uploads use resumable chunks with hash verification. |
| Versioning | File content versions are immutable; rename/move is only metadata. |
| Deletes | Soft delete first; permanent cleanup happens later. |
| Consistency | Metadata and access checks are strongly consistent; notifications/search/sync propagation may be eventually consistent. |

## Solution

### Entities


> A 10 MB file split into three chunks:
> ```
> File: report.pdf
>   └─ FileVersion 3
>       └─ Manifest
>           ├─ Item 0 → Chunk hash-A (4 MB)
>           ├─ Item 1 → Chunk hash-B (4 MB)
>           └─ Item 2 → Chunk hash-C (2 MB)
> ```


```mermaid
classDiagram
    class User {
        +userId: String
        +status: UserStatus
    }
    class Folder {
        +folderId: String
        +ownerId: String
        +parentFolderId: String
        +name: String
        +state: ResourceState
    }
    class File {
        +fileId: String
        +ownerId: String
        +parentFolderId: String
        +currentVersionId: String
        +revision: Long
    }
    class FileVersion {
        +versionId: String
        +fileId: String
        +number: Long
        +manifestId: String
        +createdBy: String
    }
    class Manifest {
        +manifestId: String
        +totalBytes: Long
    }
    class ManifestItem {
        +position: Int
        +chunkHash: String
        +bytes: Long
    }
    class Chunk {
        +chunkHash: String
        +storageKey: String
        +bytes: Long
        +refCount: Long
    }
    class Share {
        +shareId: String
        +resourceType: ResourceType
        +resourceId: String
        +granteeId: String
        +role: Role
        +state: GrantState
    }
    class ShareLink {
        +linkId: String
        +resourceId: String
        +tokenHash: String
        +role: Role
        +expiresAt: Instant
    }
    User "1" --> "*" Folder : owns
    User "1" --> "*" File : owns
    Folder "1" --> "*" Folder : contains
    Folder "1" --> "*" File : contains
    File "1" --> "*" FileVersion : versions
    FileVersion "1" --> "1" Manifest : uses
    Manifest "1" --> "*" ManifestItem : orders
    ManifestItem "*" --> "1" Chunk : references
    User "1" --> "*" Share : receives
```



| Record | Fields | Purpose |
| --- | --- | --- |
| `User` | id, name, email, status | Owner/collaborator identity |
| `Folder` | id, name, owner, parentId, state | File hierarchy |
| `File` | id, name, owner, parentId, currentVersionId, revision | Logical file metadata |
| `FileVersion` | id, fileId, version, manifest, author, baseVersion | Version history/conflicts |
| `Manifest` | id, totalSize | File version’s chunk list |
| `ManifestItem` | manifestId, chunkHash, position, size | Chunk ordering |
| `Chunk` | hash, storageKey, size, refCount | Stored file bytes |
| `UploadSession` | id, fileId, userId, baseVersion, expiry, state | Resumable upload |
| `UploadPart` | sessionId, partNo, chunkHash, size | Uploaded-part tracking |
| `Share` | resourceId, granteeId, role, expiry, state | Direct sharing |
| `ShareLink` | resourceId, tokenHash, role, expiry, state | Public-link sharing |
| `OutboxEvent` | id, resourceId, type, payload, publishedAt | Reliable async events |
| `IdempotencyRecord` | key, userId, result, expiry | Safe request retries |

!!! tip "Deletion"
    **Deletion** is normally a state transition to `TRASHED`, not immediate byte removal. A retention worker permanently deletes metadata and decrements chunk references only after retention and legal-hold checks.


??? info "Effective-access algorithm"

    1. Authenticate the actor (or validate a link token separately).
    2. Load the resource and reject missing, trashed, quarantined, or inaccessible ancestors.
    3. If actor is owner, allow owner capabilities.
    4. Load active direct grant on the resource.
    5. Walk ancestors to load active folder grants for the actor, stopping at root.
    6. Combine grants according to a documented rule: use the most specific direct grant first; otherwise the strongest inherited grant. This guide has **no explicit deny** rule.
    7. Map effective role and resource policy to the requested action; authorize immediately before the protected write/download URL is issued.
    
    ```mermaid
    flowchart TD
        A["Request action"] --> B{"Authenticated or valid link?"}
        B -->|"No"| X["Deny"]
        B -->|"Yes"| C{"Resource active?"}
        C -->|"No"| X
        C -->|"Yes"| D{"Owner?"}
        D -->|"Yes"| G["Evaluate owner capability"]
        D -->|"No"| E["Load direct and ancestor grants"]
        E --> F["Compute effective role"]
        F --> G
        G --> H{"Action permitted?"}
        H -->|"Yes"| I["Allow"]
        H -->|"No"| X
    ```


### APIs

- Identity comes from the access token, not a client-supplied `userId`.
- Mutating requests accept `Idempotency-Key`
- Version writes also accept `If-Match`/`baseVersionId`.

| Operation | Endpoint | Notes |
|---|---|---|
| Create folder | `POST /folders` | `{parentId, name}`; unique sibling name. |
| List folder | `GET /folders/{id}/children?cursor=&limit=` | Stable cursor based on `(sortKey, id)`. |
| Start upload | `POST /files/uploads` | Returns session and negotiated part size. |
| Upload part | `PUT /uploads/{sessionId}/parts/{partNo}` | Hash header and idempotent part write. |
| Complete upload | `POST /uploads/{sessionId}/complete` | Manifest + final checksum + base version. |
| Download | `GET /files/{id}/content` | Validates access, returns short-lived signed URL; supports `Range`. |
| Version history | `GET /files/{id}/versions?cursor=` | Read requires current authorization. |
| Restore version | `POST /files/{id}/versions/{versionId}/restore` | Creates a new head version. |
| Share resource | `PUT /resources/{type}/{id}/shares/{granteeId}` | Upsert role/expiry. |
| Public link | `POST /resources/{type}/{id}/links` | Return raw token once. |
| Revoke link/share | `DELETE /links/{id}` / `DELETE /shares/{id}` | Commit revocation before acknowledging. |
| Search | `GET /search?q=&scope=&cursor=&limit=` | Auth-filter results, never filter only after returning. |
| Changes | `GET /changes?cursor=` | Per-user change log for sync. |

### Services


```mermaid
flowchart LR
    C["Client"] --> A["API and authentication"]
    A --> F["File and Folder Service"]
    A --> U["Upload Service"]
    A --> S["Sharing Service"]
    A --> D["Download Service"]
    F --> P["Access Control Service"]
    U --> P
    S --> P
    D --> P
    F --> M["Metadata Repository"]
    U --> M
    S --> M
    U --> O["Object Storage"]
    D --> O
    M --> E["Outbox"]
    E --> Q["Event Broker"]
    Q --> N["Notifications Sync Index"]
```

- Controllers validate syntax and translate errors
- Application services own use cases
- Repositories own persistence
- Adapters own object storage, queues, email, and search.


#### Upload, chunking, deduplication, and versioning

1. Client calls `startUpload` with file metadata, expected bytes, optional content hash, parent, and target/base version.
2. Server authorizes `CREATE_CHILD` or `WRITE`, creates an expiring `UploadSession`, returns chunk size and missing-part state if resuming.
3. Client splits the stream into fixed-size parts (for example, 4–16 MiB); for each part it calculates a hash and uploads it.
4. Chunk store uses an atomic put-if-absent by hash. It verifies the supplied hash before accepting the part.
5. Client calls `complete` with the ordered manifest and whole-file checksum.
6. Server validates every part, authorizes again, detects base-version conflicts, writes immutable `Manifest`, `FileVersion`, updates `File.currentVersionId`, and inserts an outbox event in one transaction.
7. Background work indexes, notifies, and signals sync clients. Session cleanup removes orphaned unreferenced chunks after a safety window.

```mermaid
sequenceDiagram
    participant C as Client
    participant U as Upload Service
    participant O as Object Store
    participant M as Metadata DB
    C->>U: Start upload
    U->>M: Create upload session
    M-->>U: Session created
    U-->>C: Session ID and part size
    loop Each missing part
        C->>U: Put part with hash
        U->>O: Put if absent
        O-->>U: Stored or already present
        U->>M: Record verified part
    end
    C->>U: Complete with manifest and base version
    U->>M: Commit version, file head, outbox
    M-->>U: Commit success
    U-->>C: New version
```

- **Fixed vs content-defined chunks**: fixed chunks are simpler and predictable; content-defined chunking improves dedupe after insertions but adds CPU and implementation complexity.
- **Deduplication privacy**: global hash-based dedupe can expose whether another tenant possesses content. Prefer tenant-scoped dedupe or encrypted chunk domains; never let a “chunk exists” response become an information leak.
- **Reference counts**: increment only when a committed manifest begins referencing a chunk; decrement in the deletion transaction. Physical garbage collection is asynchronous and rechecks references.
- **Integrity**: use cryptographic chunk hashes, ordered manifest positions, total length, and a final content hash. HTTPS alone is not a storage-integrity model.
- **Versioning**: metadata rename/move need not create content versions. Content replacement always creates one. Restore points the head at a new version made from an earlier manifest, preserving history.

#### Conflict policy

For a binary file, do not silently overwrite another editor’s unseen version. On completion, compare `baseVersionId` with current head:

- Equal: commit normally.
- Different: return `409 Conflict`, or create `name (conflicted copy)` with the client’s uploaded version, depending on product policy.
- Text three-way merge is a specialized extension; it needs a base, server head, and client proposal, and is unsuitable as a generic binary-file default.




#### Concurrency choices

| Contended operation | Safe technique |
|---|---|
| Same upload part retried | Unique `(sessionId, partNo)` plus hash comparison; return original receipt. |
| Two writers commit same file | Optimistic concurrency: conditional update where `currentVersionId = baseVersionId` or `revision = expectedRevision`. |
| Two users create same sibling name | Database unique constraint on active `(parentId, normalizedName)`; map violation to `409`. |
| Link max-use count | Atomic conditional increment `accessCount < maxAccessCount`. |
| Deduplicated chunk insertion | Object-store conditional create / DB unique hash; never check-then-insert without atomicity. |
| ACL cache after revocation | Invalidate event; for sensitive reads, use short TTL or versioned ACL epoch. |

Use fine-grained locks only within a process, keyed by file/session/resource. Never hold a lock across network upload, object storage, notification, or user callback. Lock ordering must be stable when moving between folders to prevent deadlocks. In a multi-instance deployment, use DB conditional writes/transactions rather than relying on in-memory locks.

#### Transactional outbox

The database cannot atomically commit metadata and publish to an external broker. The outbox closes the crash window:

```mermaid
flowchart TD
    A["Complete upload"] --> B["Metadata transaction"]
    B --> C["Write file version and new head"]
    B --> D["Write outbox event"]
    C --> E["Commit"]
    D --> E
    E --> F["Outbox publisher"]
    F --> G["Message broker"]
    G --> H["Sync notification search consumers"]
```

- Publisher retries unpublished rows; it may publish an event more than once.
- Consumers store processed event IDs or use idempotent upserts.
- Events carry aggregate version/revision so stale events do not regress a read model.
- The acknowledged write is strongly consistent in metadata; search, notifications, thumbnails, and other projections are eventually consistent.




### Search, listing, pagination, and indexes

Use keyset/cursor pagination, not deep offsets. A cursor encodes the last stable sort tuple, for example `updatedAt|fileId`, signed or opaque to clients. Query cost is typically `O(log N + pageSize)` using a suitable ordered index, versus expensive skipping/scanning for deep offsets.

Search should return only candidates the caller may discover. Authorization changes race with indexing, so exact open/download authorization still happens after result selection.


### Failure table

| Failure | Behavior / recovery |
|---|---|
| Network dies mid-upload | Session retains verified part receipts until expiry; client asks missing parts and resumes. |
| Client retries complete | Idempotency key/session state returns already committed version rather than duplicating it. |
| Object upload succeeded, receipt write failed | Re-upload is safe; later reconciliation detects orphan object and cleans after grace period. |
| Metadata DB commit fails | No file head/version is visible; uploaded objects remain unreferenced and are garbage-collected later. |
| Process crashes after DB commit | Outbox publisher later emits durable event. |
| Broker/notification failure | Retry with backoff and dead-letter monitoring; metadata remains authoritative. |
| Stale editor completes | Conditional head update fails; return conflict/copy policy. |
| Permission revoked during upload | Re-authorize at completion; retain temporary chunks only until cleanup. |
| Permission revoked after signed URL issued | Access persists only for the URL’s short TTL; future URL issuance fails. |
| Worker reprocesses event | Consumer idempotency key prevents duplicate notification/index corruption. |



### Patterns: what they solve and what not to overuse

| Pattern | Useful application | Caution |
|---|---|---|
| Repository | Abstract metadata, sessions, shares, chunks | Keep query methods task-focused; do not make a generic data-access dumping ground. |
| Strategy | Conflict policy, storage backend, notification channel | Prefer injected strategies over `if` chains when variation is real. |
| Observer / pub-sub | Device sync, notifications, indexing via domain events | Never call slow observers synchronously while holding domain locks. |
| Facade | `FileSharingService` coordinates a client-facing workflow | It must delegate; do not turn it into a God object. |
| State | Upload session lifecycle: initiated/uploading/completed/failed/expired | Enforce valid transitions centrally. |
| Factory | Select file store or chunking policy by configuration | Keep creation separate from business rules. |
| Singleton | Potentially a process-local client/configuration holder | Prefer dependency injection: globals hide state and make tests flaky. |
| Outbox | Reliable mutation-to-event handoff | Requires idempotent consumers and cleanup/monitoring. |






### Trade-offs to articulate

| Choice | Benefit | Cost / alternative |
|---|---|---|
| Fixed chunks | Straightforward resumption and part sizing | Lower dedupe after inserted bytes; content-defined chunks improve this. |
| Immutable versions | Simple reads, auditability, safe retry | Storage growth; retention/GC required. |
| Optimistic version checks | No long write locks during network I/O | Client sees conflict; conflict copy/merge policy needed. |
| On-demand inherited ACL evaluation | Revocations apply immediately without fan-out | Ancestor reads; cache with invalidation/epoch. |
| Materialized descendant ACLs | Fast reads | Expensive, error-prone propagation/revocation. |
| Signed object URLs | Scalable direct download | Revocation has TTL lag; use short expiry. |
| Async indexing/notifications | Fast write path and resilience | Eventual consistency and idempotency required. |
| Global dedupe | Lower storage | Cross-tenant privacy and encryption complexity. |


### Common follow-ups and concise answers

| Follow-up | Answer |
|---|---|
| “Why not a global mutex?” | It serializes unrelated files and fails across instances; use conditional DB writes and narrow local locks only where needed. |
| “Can the same file be uploaded twice?” | Retries are idempotent per session/key; content dedupe may reuse chunks, but each explicit completed update has defined version semantics. |
| “What if a share is revoked?” | Commit revocation in metadata, invalidate ACL cache, deny subsequent authorization; previously issued signed URLs last only their short TTL. |
| “How do you avoid lost updates?” | Client submits base version; conditional head update accepts only matching base, otherwise conflict/copy/merge policy. |
| “What happens after DB commit but before queue publish?” | Outbox event is in the same DB transaction and is published/retried asynchronously. |
| “How would you scale download?” | Authorize then issue short-lived range-capable object/CDN URL; data plane bypasses app servers while control plane remains protected. |


