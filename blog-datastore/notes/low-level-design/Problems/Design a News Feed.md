---
id: a7e9ea55-5458-4f2e-862c-e6732acdffe6
tags:
---
# Design a News Feed

Design a social-media news feed.

## Core requirements — must implement

- [ ] Create accounts.
- [ ] Follow and unfollow other users.
- [ ] Publish posts.
- [ ] Read their personalized news feed.
- [ ] Like and unlike posts.
- [ ] Retrieve post details and like counts.

## Extended requirements — discuss if time permits

- [ ] Pagination to return posts in manageable pages
- [ ] Remove or hide a post according to policy

## Non-functional requirements

- [ ] Thread safety	: Concurrent requests must not corrupt shared state
- [ ] Correctness : No duplicate likes, invalid relationships or inconsistent feed entries
- [ ] Low latency : Publishing and feed reads should be responsive
- [ ] Scalability : Large follower counts should not block publishers
- [ ] Availability : Background failures should not unnecessarily take down feed reads
- [ ] Reliability : Failed fan-out work should be retried or recovered
- [ ] Extensibility	: New ranking policies and delivery strategies should be easy to add


## Assumption
| Area | Assumption |
| :--- | :--- |
| Social Graph | One user can follow many users. |
| Content Creation | One user can publish many posts. |
| Engagement | A post can receive likes from many users. |
| Feed Integrity | Users should not see duplicate feed entries. |
| Feed Ordering | Feed ordering is chronological initially, with ranking extensible. |
| Fan-out Strategy | Asynchronous fan-out is acceptable. |
| Initial Architecture | A single-process implementation is the initial target. |
| Scope & Roadmap | Production extensions will be discussed separately. |

## Solution

### Entities


```mermaid
classDiagram
direction TB

class User {
    +String userId
    +String name
    +UserStatus status
    +DateTime createdAt
}

class Post {
    +String postId
    +String authorId
    +String content
    +DateTime createdAt
    +PostStatus status
    +int likeCount
}

class FollowRelationship {
    +String followerId
    +String followeeId
    +DateTime createdAt
}

class Like {
    +String userId
    +String postId
    +DateTime createdAt
}

class Feed {
    +String userId
    +DateTime lastUpdatedAt
}

class FeedEntry {
    +String postId
    +String userId
    +DateTime addedAt
    +DateTime postCreatedAt
}

class FanOutTask {
    +String taskId
    +String postId
    +String authorId
    +List~String~ recipientIds
    +TaskStatus status
    +int attemptCount
    +DateTime createdAt
}

class UserStatus {
    <<enumeration>>
    ACTIVE
    DEACTIVATED
    DELETED
}

class PostStatus {
    <<enumeration>>
    ACTIVE
    DELETED
}

class TaskStatus {
    <<enumeration>>
    PENDING
    PROCESSING
    COMPLETED
    RETRYING
    FAILED
}

User "1" --> "0..*" Post : authors
User "1" --> "0..*" FollowRelationship : follower
User "1" --> "0..*" FollowRelationship : followee
User "1" --> "0..*" Like : creates
Post "1" --> "0..*" Like : receives
User "1" *-- "1" Feed : owns
Feed "1" *-- "0..*" FeedEntry : contains
FeedEntry "*" --> "1" Post : references
FanOutTask "*" --> "1" Post : distributes
FanOutTask "*" --> "1" User : author
```

- User
  - Represents an account.
 
- Post
  - Represents content created by a user.
  - Posts should be immutable after publication wherever possible. *Immutability makes concurrent sharing easier*

- Feed
  - Represents the posts delivered or made available to a user.
  - Prefer storing post IDs or lightweight feed entries rather than duplicating full post objects.

- Like
  - A like is a relationship between a user and a post.
  - `(postId, userId)` pair must be unique.

- Follow relationship
  - A follow relationship is `(followerId, followeeId)`
  - A user should not follow themselves, and repeated follow requests should not create duplicate relationships.

- Fan-out task
  - A fan-out task represents pending delivery work.


### Services

```mermaid
classDiagram
direction TB

class FeedService {
    +createUser()
    +follow()
    +unfollow()
    +publishPost()
    +getFeed()
    +likePost()
    +unlikePost()
    +deletePost()
}

class UserService {
    +createUser()
    +getUser()
    +getFollowers()
    +getFollowing()
}

class RelationshipService {
    +follow()
    +unfollow()
    +isFollowing()
    +getFollowersSnapshot()
}

class PostService {
    +publishPost()
    +getPost()
    +deletePost()
}

class LikeService {
    +likePost()
    +unlikePost()
    +getLikeCount()
}

class FeedReadService {
    +getFeed()
    +getFeedPage()
    +enrichFeedEntries()
}

class FanOutService {
    +submitPostEvent()
    +enqueueTask()
    +shutdown()
}

class FanOutWorker {
    +run()
    +processTask()
    +retryTask()
}

class RankingStrategy {
    <<interface>>
    +rankCandidates()
}

class ChronologicalRankingStrategy {
    +rankCandidates()
}

class PopularityRankingStrategy {
    +rankCandidates()
}

class TaskQueue {
    +enqueue()
    +dequeue()
    +waitForTask()
    +stop()
}

FeedService --> UserService
FeedService --> RelationshipService
FeedService --> PostService
FeedService --> LikeService
FeedService --> FeedReadService

PostService --> FanOutService
FeedReadService --> RankingStrategy

FanOutService --> TaskQueue
FanOutService --> FanOutWorker : manages workers

FanOutWorker --> TaskQueue

RankingStrategy <|.. ChronologicalRankingStrategy
RankingStrategy <|.. PopularityRankingStrategy
```

> The component that owns mutable state should also own the synchronization protecting that state. This avoids a service having to understand the internal locking rules of every object.



### API

```mermaid
flowchart LR
    Client([Client]) --> API[Public API]

    subgraph UserGraph [User & Social Graph]
        direction TB
        createUser["<b>createUser</b><br/>In: User details<br/>Out: User ID<br/><i>Create account</i>"]
        follow["<b>follow</b><br/>In: Follower ID, Followee ID<br/>Out: Success / failure<br/><i>Create relationship</i>"]
        unfollow["<b>unfollow</b><br/>In: Follower ID, Followee ID<br/>Out: Success / failure<br/><i>Remove relationship</i>"]
    end

    subgraph PostsFeed [Posts & Feed]
        direction TB
        publish["<b>publish</b><br/>In: Author ID, Content<br/>Out: Post ID<br/><i>Create post & initiate distribution</i>"]
        getFeed["<b>getFeed</b><br/>In: User ID, Cursor, Limit<br/>Out: Feed page<br/><i>Retrieve personalized feed</i>"]
        deletePost["<b>deletePost</b><br/>In: Author ID, Post ID<br/>Out: Success / failure<br/><i>Delete or hide post</i>"]
    end

    subgraph Engagement [Engagement]
        direction TB
        like["<b>like</b><br/>In: User ID, Post ID<br/>Out: Whether state changed<br/><i>Like a post</i>"]
        unlike["<b>unlike</b><br/>In: User ID, Post ID<br/>Out: Whether state changed<br/><i>Remove like</i>"]
        getLikeCount["<b>getLikeCount</b><br/>In: Post ID<br/>Out: Count<br/><i>Retrieve like count</i>"]
    end

    API --> UserGraph
    API --> PostsFeed
    API --> Engagement

```

Idempotency means repeating the same logical operation does not create additional unintended effects.
- Like should be idempotent.
- Unlike should be idempotent.
- Follow should be idempotent.
- Publish should support request idempotency if retries are possible.

### Workflows

#### Follow and unfollow

Suppose Bob follows Alice, the logical changes are:
1. Add Bob to Alice's followers.
2. Add Alice to Bob's following.

In a simple in-memory design, the operation needs to protect both relationship collections.
- Two requests simultaneously ask Bob to follow Alice both could check that the relationship doesn't exist and then attempt insertion.
  - Use set insertion under appropriate synchronization, or enforce uniqueness at the database level.
- A safe strategy is to acquire the two user locks in a consistent global order, such as ascending user ID. With a global lock order, both threads acquire locks in the same order, preventing this circular wait.

!!! tip "info"
      A cleaner design for larger systems is to maintain one canonical relationship record
  
      ```
      FollowRelationship
        followerId
        followeeId
      ```
    Then enforce uniqueness on `(followerId, followeeId)`.

#### Publish a post

```mermaid
sequenceDiagram
    participant A as Alice
    participant FS as FeedService
    participant PS as PostService
    participant U as User
    participant FO as FanOutService
    participant Q as Task Queue
    participant W as Workers
    participant F as Follower Feeds

    A->>FS: publish(content)
    FS->>PS: createPost()
    PS-->>FS: Post
    FS->>U: getFollowersSnapshot()
    U-->>FS: Copy of follower IDs
    FS->>FO: submitFanOut(post, snapshot)
    FO->>Q: Enqueue work
    FS-->>A: Return postId

    Q->>W: Workers fetch tasks
    W->>F: Add post to recipient feeds
    F-->>W: Delivery result
```

The publisher should not hold the user's relationship lock while scheduling or executing fan-out. The snapshot gives a stable view of the followers at the moment it was captured. The lock is acquired only while copying the collection.

!!! info "Scaling"
    For large follower counts, enqueue a single event
    ```
    PostPublished {
        postId,
        authorId,
        followerSnapshotVersion
    }
    ```
    
    A background fan-out coordinator can then fetch followers in pages, split recipients into batches, submit batch tasks to workers and retry failed batches.

#### Fan-out worker processing
A worker consumes a task and adds a post to the target user's feed.

```mermaid
flowchart TD
    A["Worker receives delivery task"] --> B["Find recipient feed"]
    B --> C["Check whether post already exists"]
    C --> D{"Already delivered?"}
    D -->|Yes| E["Mark task complete"]
    D -->|No| F["Insert post into feed"]
    F --> G["Record delivery success"]
    E --> H["Finish"]
    G --> H
```

Idempotent feed insertion to avoid duplicate feed. The check and insert must themselves be protected against concurrent workers. A thread-safe set or one per-feed exclusive lock can provide this in the in-memory version.


> If chronological ordering matters, sort feed entries by a stable ordering key, such as `(createdAt,postId)` do not rely on worker completion order to determine feed order.


#### Like and unlike
Use a `mutex` as the operation consists of multiple steps that must behave atomically.

```
lock post's like mutex

if user already exists in likedBy:
    return unchanged

insert user into likedBy
increment likeCount

unlock
```

an atomic counter alone cannot protect the set.


### Fan-out service

#### Bounded queues and backpressure

An unbounded queue can grow indefinitely if publishers submit work faster than workers can process it. So a bounded queue has a maximum capacity. When full, the system must choose a policy:

| Policy | Behavior | Trade-off |
| :--- | :--- | :--- |
| Block producer | Wait for queue capacity | Publisher latency increases |
| Reject submission | Return failure | Caller needs retry/fallback |
| Persist to durable broker | Store work for later | Additional infrastructure |
| Batch submissions | Reduce queue overhead | Larger individual tasks |


> For a production design, a durable broker or event stream is generally preferable to an unbounded in-memory queue.

#### Failure and retry 

A common policy is exponential backoff:

$$delay = \min(maxDelay,\ baseDelay \times 2^{attempt})$$

Add jitter (random variation) so many workers do not retry simultaneously. Permanent failures should not retry indefinitely. Record them for investigation or dead-letter handling.


!!! tip "At-least-once delivery vs exactly-once delivery"
    A background system often provides at-least-once task delivery:
    - A task may be processed more than once.
    - The system retries if it cannot confirm success.
    Exactly-once execution across independent systems is difficult to guarantee.
    
    Instead, design the operation to be idempotent.

### Feed ranking and retrieval strategy

The **Strategy pattern** is useful as the feed service depends on the interface, not a specific ranking algorithm.

### Post publication
To notify downstream consumers when a post is created use Observer pattern.

### Persistence Repository
Use repository for isolating User/Post/Feed persistence implementation

### Fan-out on write vs fan-out on read vs hybrid

- Fan-out on write
  - When Alice publishes a post, distribute it to her followers' feeds.
    - Advantages:
        - Feed retrieval is fast.
        - Feed entries are already prepared.
        - Good for users who publish to a moderate follower base.
    - Disadvantages:
      - Publishing creates significant background work.
      - High-follower accounts can create enormous fan-out.
      - Feed storage duplicates post references.
      - Delivery may be delayed by queue backlogs.
 
  - Fan-out on read
    - When Bob opens his feed, fetch recent posts from the accounts Bob follows and merge them.
    - The actual cost depends on how many candidates are fetched and how many are returned.
    - Advantages:
      - Publishing is cheap.
      - Celebrity posts do not need to be copied into millions of feeds.
      - Less duplicated feed storage.
    - Disadvantages:
      - Feed reads become more expensive.
      - More accounts need to be queried.
      - Ranking and merging are required at read time.
  - Hybrid
    - For normal users, distribute posts during publishing.
    - For celebrities, avoid writing to every follower's feed. Retrieve their recent posts when followers read their feeds.

      ```mermaid
      flowchart TD
          P["User publishes post"] --> C{"Follower count?"}
      
          C -->|"Normal user"| W["Fan-out on write"]
          C -->|"Celebrity / very high follower count"| R["Fan-out on read"]
      
          W --> F["Precomputed follower feeds"]
      
          R --> S["Store post in author's timeline"]
      
          F --> M["Feed read"]
          S --> M
      
          M --> G["Merge candidate posts"]
          G --> K["Rank and paginate"]
          K --> O["Return feed"]
      ```

### Transactional outbox
Consider this failure:
1. Save the post in the database.
2. Application crashes before publishing the fan-out event.
3. The post exists, but followers never receive it.
A transactional outbox addresses this:


```mermaid
flowchart TD
    A[Publish request] --> B[Database transaction]
    B --> C[Save Post]
    B --> D[Save Outbox Event]
    C --> E[Commit]
    D --> E
    E --> F[Outbox Publisher]
    F --> G[Message Broker]
    G --> H[Fan-out Workers]
    H --> I[Recipient Feeds]
```

The post and event are committed together. A background publisher subsequently sends the event to the broker.

Consumers still need idempotency because an event may be delivered more than once.