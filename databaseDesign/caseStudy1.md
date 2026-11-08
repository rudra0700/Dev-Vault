# A Social Media design

## Business requirement 

# Social Media Platform

## Business Requirements & Data Design Brief

### 1. Project Overview

This project is a portfolio-scale social media platform designed to demonstrate practical backend and database architecture skills.

The system allows users to create and interact with content, build social relationships, communicate with other users, and receive notifications about relevant activities.

The primary architectural objective is not to reproduce the scale of platforms such as Facebook. Instead, the system is intentionally scoped to demonstrate how business requirements can be translated into a consistent, normalized, and constraint-driven database design.

The design emphasizes:

* Clear entity boundaries
* Explicit relationships
* Cardinality and optionality
* Data ownership
* Business invariants
* Referential integrity
* Historical data
* Transactional consistency
* Query-oriented indexing
* Controlled denormalization where justified

---

# 2. Business Actors

### User

The primary actor of the system.

A user can:

* Manage their profile
* Create and manage posts
* Follow other users
* Like posts
* Comment on posts
* Receive notifications
* Participate in conversations
* Send messages

The system may later introduce administrative actors, but the initial database design focuses on the core user-facing domain.

---

# 3. Functional Requirements

## 3.1 User Management

The system shall allow a user to:

1. Create an account.
2. Authenticate using their registered credentials.
3. Maintain profile information.
4. Update their display name, biography, and profile image.
5. Have a unique username.
6. Have a unique email address.
7. Have an account status representing the current account lifecycle.

### Business rules

* A user must have a unique identifier.
* Email addresses must be unique.
* Usernames must be unique.
* A user's password must never be stored in plaintext.
* A user must exist before content or relationships can be associated with that user.

---

# 4. Post Management

The system shall allow users to:

1. Create posts.
2. Edit their own posts.
3. Delete their own posts.
4. View posts.
5. Attach media to posts.

### Business rules

* Every post must have exactly one author.
* A user may create zero or many posts.
* A post may contain zero or many media items.
* A post must preserve its creation timestamp.
* Editing a post must not change its original creation time.
* A deleted post must not leave invalid references in related records.

---

# 5. Media Management

A post may contain media such as images or videos.

### Business rules

* Every media record belongs to exactly one post.
* A post may contain zero or many media records.
* Media records must identify their media type.
* The system must preserve the ordering of multiple media items when ordering matters.
* The actual media file may be stored outside the database; the database stores its reference/location and metadata.

---

# 6. Comment Management

Users shall be able to comment on posts.

The system shall allow users to:

1. Create comments.
2. Edit their own comments.
3. Delete their own comments.
4. View comments associated with a post.

### Business rules

* Every comment must belong to exactly one post.
* Every comment must have exactly one author.
* A user may create zero or many comments.
* A post may contain zero or many comments.
* A comment has its own creation and modification timestamps.
* Comment ownership must be preserved.

Nested comment replies are intentionally excluded from the initial scope to keep the first version of the domain model focused.

---

# 7. Like Management

Users shall be able to like and unlike posts.

### Business rules

* A user may like zero or many posts.
* A post may receive zero or many likes.
* A user cannot like the same post more than once.
* A like belongs to exactly one user and exactly one post.
* A like records when the interaction occurred.

### Data integrity requirement

The database must enforce the invariant:

```text
One user + one post = at most one active like
```

Therefore the relationship requires a uniqueness constraint on:

```text
(user_id, post_id)
```

This prevents duplicate likes even when multiple requests reach the backend concurrently.

---

# 8. Follow Management

Users shall be able to follow and unfollow other users.

### Business rules

* A user may follow zero or many users.
* A user may have zero or many followers.
* Following is directional.
* If User A follows User B, it does not imply that User B follows User A.
* A user cannot follow themselves.
* The same user cannot follow another user more than once.
* A follow relationship records when the relationship was created.
* A follow relationship may later be removed through an unfollow operation.

### Data integrity requirements

The system must enforce:

```text
follower_id != following_id
```

and:

```text
UNIQUE(follower_id, following_id)
```

The follow relationship is therefore modeled as a separate business relationship rather than being embedded inside the User entity.

---

# 9. Notification Management

The system shall generate notifications for relevant social activities.

Examples include:

* A user follows another user.
* A user likes another user's post.
* A user comments on another user's post.

A notification identifies:

* The recipient
* The actor responsible for the event
* The type of notification
* The related business object
* Whether the notification has been read
* When the notification was created

### Business rules

* Every notification must have exactly one recipient.
* A user may receive zero or many notifications.
* Notifications have a lifecycle from unread to read.
* Notification creation time must be preserved.
* The system must be able to retrieve a user's notifications efficiently.

---

# 10. Conversation Management

The system shall support user-to-user and group communication.

A conversation represents the communication context, while individual messages represent communication events inside that context.

### Business rules

* A conversation has its own identity.
* A conversation may contain multiple participants.
* A user may participate in multiple conversations.
* A user cannot be associated with the same conversation more than once.
* Participant membership may have a joining time.
* Group participants may leave a conversation.

Because User and Conversation form a many-to-many relationship, the relationship is represented by a separate association entity:

```text
ConversationParticipant
```

---

# 11. Message Management

Users shall be able to send messages inside conversations.

### Business rules

* Every message belongs to exactly one conversation.
* Every message has exactly one sender.
* A conversation may contain zero or many messages.
* A user may send zero or many messages.
* Messages preserve their creation timestamp.
* Messages may have an edited or deleted state.
* A sender should be a participant of the conversation in which the message is created.

The final rule represents a cross-entity business invariant and may require transactional/application-level validation in addition to ordinary foreign keys.

---

# 12. Core Business Entities

The initial domain model contains the following entities:

```text
User
Post
Media
Comment
Like
Follow
Notification
Conversation
ConversationParticipant
Message
```

These entities are not selected simply because they are common in social media applications. Each exists because it represents either:

1. An independent business object, or
2. A relationship with its own business facts, lifecycle, constraints, or attributes.

---

# 13. Core Relationships

| Relationship                                        | Cardinality | Business Meaning                   |
| --------------------------------------------------- | ----------- | ---------------------------------- |
| User → Post                                         | 1:N         | A user creates posts               |
| User → Comment                                      | 1:N         | A user authors comments            |
| Post → Comment                                      | 1:N         | A post contains comments           |
| Post → Media                                        | 1:N         | A post can contain media           |
| User → Like                                         | 1:N         | A user creates likes               |
| Post → Like                                         | 1:N         | A post receives likes              |
| User → User through Follow                          | N:N         | Users follow other users           |
| User → Notification                                 | 1:N         | A user receives notifications      |
| User → Conversation through ConversationParticipant | N:N         | Users participate in conversations |
| Conversation → Message                              | 1:N         | A conversation contains messages   |
| User → Message                                      | 1:N         | A user sends messages              |

---

# 14. Data Integrity Principles

The database is treated as the final guardian of important business invariants.

Where practical, business rules shall be represented through database constraints rather than relying exclusively on application-level validation.

Examples include:

```text
PRIMARY KEY
FOREIGN KEY
UNIQUE
NOT NULL
CHECK
DEFAULT
```

Examples of important invariants include:

```text
Email must be unique.

Username must be unique.

A post must have an author.

A comment must have an author and post.

A user cannot like the same post twice.

A user cannot follow themselves.

A user cannot create duplicate follow relationships.

A participant cannot be added to the same conversation twice.
```

Application-level validation may still exist, but database constraints provide the final integrity boundary.

---

# 15. Ownership Model

The system explicitly models ownership.

```text
User
 └── owns → Post

User
 └── authors → Comment

User
 └── creates → Like

User
 └── creates → Follow

User
 └── receives → Notification

User
 └── participates → Conversation

User
 └── sends → Message
```

Ownership is important when determining:

* Authorization
* Foreign-key placement
* Delete behavior
* Access patterns
* Lifecycle management

---

# 16. Historical Data

The system distinguishes between current state and historical facts.

Examples of historical information include:

```text
user.created_at
post.created_at
comment.created_at
like.created_at
follow.created_at
message.created_at
notification.created_at
participant.joined_at
```

The design should avoid unnecessarily destroying historical information when a record is no longer active.

For entities where deletion history matters, fields such as:

```text
deleted_at
```

may be used instead of immediately physically deleting the record.

The exact deletion strategy is determined per entity rather than applying one global deletion policy.

---

# 17. Deletion Requirements

Deletion behavior must be explicitly defined for every foreign-key relationship.

The design will evaluate whether each relationship requires:

```text
CASCADE
RESTRICT / NO ACTION
SET NULL
```

The choice depends on business ownership and whether the child record has independent historical value.

For example:

```text
Post → Media
```

may have a different deletion policy from:

```text
User → Message
```

because the business meaning and historical requirements differ.

---

# 18. Query and Performance Requirements

The database design must support common application queries efficiently.

Examples include:

### User

```text
Find user by email.
Find user by username.
```

### Posts

```text
Find posts created by a user.
Find recent posts.
Find a specific post.
```

### Comments

```text
Find comments for a post.
Find comments created by a user.
```

### Likes

```text
Check whether a user liked a post.
Find users who liked a post.
Find posts liked by a user.
```

### Follows

```text
Find users followed by a user.
Find followers of a user.
Check whether A follows B.
```

### Notifications

```text
Find unread notifications for a user.
Find recent notifications for a user.
```

### Messaging

```text
Find conversations for a user.
Find participants of a conversation.
Find messages in a conversation ordered by time.
```

Indexes will be derived from these access patterns rather than added arbitrarily.

---

# 19. Transaction and Concurrency Requirements

The system must remain correct when multiple requests modify the same business data concurrently.

For example:

Two requests attempt to like the same post simultaneously.

The application may receive:

```text
Request A → Like(Post 10, User 5)
Request B → Like(Post 10, User 5)
```

The database must still prevent duplicate likes.

Therefore, uniqueness constraints and appropriate transactional behavior are part of the architecture.

Similar reasoning applies to:

* Duplicate follows
* Conversation membership
* Message creation
* Notification creation
* Any future counters or derived values

---

# 20. Normalization Strategy

The initial logical model favors normalization where it protects:

* Data integrity
* Consistency
* Clear ownership
* Independent lifecycle
* Avoidance of update anomalies

However, normalization will not be treated as an absolute rule.

If a frequently accessed derived value creates a measurable performance problem, controlled denormalization may be introduced.

Examples that may be considered later:

```text
post.like_count
post.comment_count
user.follower_count
user.following_count
```

These values are intentionally excluded from the initial logical model until their performance requirements justify them.

---

# 21. Scope Boundaries

The initial system intentionally does not attempt to reproduce every feature of a large social network.

Out of scope for the first version:

* Algorithmic recommendation systems
* Machine-learning ranking
* Distributed feed infrastructure
* Live streaming
* Stories
* Reels
* Advertising
* Payment systems
* Large-scale analytics infrastructure
* End-to-end encryption
* Multi-region database architecture
* Event-sourcing infrastructure
* Microservice decomposition

These can be considered future architectural extensions rather than requirements of the initial system.

---

# 22. Architectural Objective

The purpose of this project is not simply to create a working CRUD application.

The database should demonstrate the ability to translate business requirements into a defensible data model.

The design process follows:

```text
Business Requirements
        ↓
Business Facts
        ↓
Actors
        ↓
Entities
        ↓
Attributes
        ↓
Relationships
        ↓
Cardinality & Optionality
        ↓
Business Invariants
        ↓
Constraints
        ↓
Lifecycle & Ownership
        ↓
Access Patterns
        ↓
Indexes
        ↓
Transactions & Concurrency
        ↓
Controlled Denormalization
        ↓
Physical Database Design
```

The final database design should therefore be explainable from the original business requirements rather than being a collection of arbitrary tables.

---

# 23. Initial Entity Set

The resulting initial logical model is:

```text
User
Post
Media
Comment
Like
Follow
Notification
Conversation
ConversationParticipant
Message
```

Each entity and relationship should be traceable back to one or more explicit business requirements or business invariants.

This traceability is the primary design principle of the project.


## Question when making relationship

```
1. What does the relationship mean?
2. Cardinality?
3. Optional or required?
4. Where should the FK live?
5. Does the relationship have attributes?
6. Does it have its own lifecycle?
7. Does time/history matter?
8. What constraints are required?
9. What happens on delete?
10. Can the relationship change?
11. What queries will we run against it?
```

## We find out 10 table for version 1

```
1. User
2. Post
3. Media
4. Comment
5. Like
6. Follow
7. Notification
8. Conversation
9. ConversationParticipant
10. Message
```

## Cardinality + optionality

```
USER -> POST
User: 0..N Posts
Post: exactly 1 User
Business Rule : A user can create many posts (one to many)
Optionality + Cardinality : An user may have or have not post but a post must belong to an user

USER --> COMMENT
User : 0..N Comments
Comments : exactly 1 User
Business Rule : A user can create many comment(one to many)
Optionality + Cardinality :  A user may have or have not comment but a commnet must belong to an user

POST --> COMMENT
Post : 0..N Comments
Comments : exactly 1 Post
Business Rule : A post can can have many comment(one to many)
Optionality + Cardinality :  A post may have or have not comment but a commnet must belong to a post

POST --> MEDIA
Post : 0..N Media
Media : exactly 1 Post
Business Rule : A post can have zero or many media attachments.
Optionality + Cardinality :  A post may have or have not media but a media must belong to a post

USER --> LIKE
User : 0..N Like
Like : exactly 1 User
Business Rule : A user can like many posts.
Optionality + Cardinality :  A user may have or have not like a post but a like must belong to a user

POST --> LIKE
Post : 0..N Like
Like : exactly 1 Post
Business Rule : A post can receive many likes.
Optionality + Cardinality :  A post may or may not have a like but  a post must belong to a post

Here USER and POST is many to many relationship through "like" table. Because a user can like many posts and a posts can like by many user. But in this scenario  a post still has a single creator (one-to-many), but the likes are tracked separately via the association table

Follow: User ↔ User
This is another many to many relationship. The business requirement is a user can follow many users, and a user can be followed by many users. We solve this using and association table called "follow". It will be a "self-referencing" many to many relationship

Notification --> User
Notification has two relationship. Container and Actor
User : 0..N Notification
Notification : exactly 1 recipient/user
Business Rule : One user can receive many notifications(Container). The actor is the user who caused the notification (Actor).
Optionality + Cardinality :  One user can receive zero or many notifications but a notification must belong to an user.

USER --> CONVERSATION (MANY TO MANY)
User : 0..N Conversation
Conversation : 0..N User
Business Rule : A user can participate in many conversations. But a conversation can have many users
Optionality + Cardinality :  A post may or may not have a like but  a post must belong to a post

CONVERSATION --> MESSAGE
Conversation : 0..N Message
Message : exactly 1 conversation
Business Rule : A conversation can contain many messages(one to many).
Optionality + Cardinality :  A conversation can contain many messagese but a message must belong to a conversation

USER --> MESSAGE
User : 0..N Message
Message : exactly 1 User/sender
Business Rule : A user can send many message (one to many)
Optionality + Cardinality :  A conversation can contain many messagese but a message must belong to a conversation

But there's an important business rule.The sender must be a participant of that conversation. This cannot be represented by the simple FK: "sender_id → User.id" alone. Because the database could theoretically have:

Message
conversation_id = 100
sender_id = 999

where User 999 isn't a participant in Conversation 100. That's a cross-relationship business invariant . We'll deal with that later when we discuss constraints and transactions.
```

## Prisma file

```
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}


// ============================================================
// ENUMS
// ============================================================

enum UserStatus {
  ACTIVE
  BLOCKED
  SUSPENDED
  DELETED
}

enum PostStatus {
  ACTIVE
  DELETED
}

enum MediaType {
  IMAGE
  VIDEO
}

enum NotificationType {
  FOLLOW
  LIKE
  COMMENT
}

enum NotificationEntityType {
  POST
  COMMENT
  FOLLOW
}

enum ConversationType {
  DIRECT
  GROUP
}


// ============================================================
// USER
// ============================================================

model User {
  id           String     @id @default(cuid())
  username     String     @unique
  email        String     @unique
  passwordHash String

  displayName  String
  bio          String?
  avatarUrl    String?

  status       UserStatus @default(ACTIVE)

  createdAt    DateTime   @default(now())
  updatedAt    DateTime   @updatedAt


  // ----------------------------------------------------------
  // User → Post
  // User 1 ─── 0..N Post
  //
  // FK:
  // Post.authorId → User.id
  // ----------------------------------------------------------

  posts        Post[]


  // ----------------------------------------------------------
  // User → Comment
  // User 1 ─── 0..N Comment
  //
  // FK:
  // Comment.authorId → User.id
  // ----------------------------------------------------------

  comments     Comment[]


  // ----------------------------------------------------------
  // User → Like
  // User 1 ─── 0..N Like
  //
  // FK:
  // Like.userId → User.id
  // ----------------------------------------------------------

  likes        Like[]


  // ----------------------------------------------------------
  // User → Follow
  //
  // User 1 ─── 0..N Follow
  //                 ↑
  //          followerId
  // ----------------------------------------------------------

  following    Follow[] @relation("UserFollowing")


  // ----------------------------------------------------------
  // User → Follow
  //
  // User 1 ─── 0..N Follow
  //                 ↑
  //          followingId
  // ----------------------------------------------------------

  followers    Follow[] @relation("UserFollowers")


  // ----------------------------------------------------------
  // User → Notification
  //
  // As recipient:
  //
  // User 1 ─── 0..N Notification
  //                 ↑
  //          recipientId
  // ----------------------------------------------------------

  notifications Notification[] @relation("NotificationRecipient")


  // ----------------------------------------------------------
  // User → Notification
  //
  // As actor:
  //
  // User 1 ─── 0..N Notification
  //                 ↑
  //             actorId
  // ----------------------------------------------------------

  notificationsCaused Notification[] @relation("NotificationActor")


  // ----------------------------------------------------------
  // User → ConversationParticipant
  //
  // User 1 ─── 0..N ConversationParticipant
  //                         ↑
  //                       userId
  // ----------------------------------------------------------

  conversationParticipants ConversationParticipant[]


  // ----------------------------------------------------------
  // User → Message
  //
  // User 1 ─── 0..N Message
  //                 ↑
  //              senderId
  // ----------------------------------------------------------

  messagesSent Message[] @relation("MessageSender")
}


// ============================================================
// POST
// ============================================================

model Post {
  id        String     @id @default(cuid())

  // FK
  authorId  String

  content   String

  status    PostStatus @default(ACTIVE)

  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt
  deletedAt DateTime?


  // ----------------------------------------------------------
  // Post → User
  //
  // Every Post must have exactly ONE User.
  //
  // Post.authorId is REQUIRED.
  // ----------------------------------------------------------

  author User @relation(
    fields: [authorId],
    references: [id],
    onDelete: Restrict,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // Post → Media
  //
  // Post 1 ─── 0..N Media
  // ----------------------------------------------------------

  media Media[]


  // ----------------------------------------------------------
  // Post → Comment
  //
  // Post 1 ─── 0..N Comment
  // ----------------------------------------------------------

  comments Comment[]


  // ----------------------------------------------------------
  // Post → Like
  //
  // Post 1 ─── 0..N Like
  // ----------------------------------------------------------

  likes Like[]


  @@index([authorId, createdAt])
  @@index([status, createdAt])
}


// ============================================================
// MEDIA
// ============================================================

model Media {
  id        String    @id @default(cuid())

  // FK
  postId    String

  mediaType MediaType
  url       String
  sortOrder Int

  createdAt DateTime  @default(now())


  // ----------------------------------------------------------
  // Media → Post
  //
  // Every Media belongs to exactly ONE Post.
  //
  // Media.postId is REQUIRED.
  // ----------------------------------------------------------

  post Post @relation(
    fields: [postId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  @@index([postId, sortOrder])
}


// ============================================================
// COMMENT
// ============================================================

model Comment {
  id        String    @id @default(cuid())

  // FKs
  postId    String
  authorId  String

  content   String

  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  deletedAt DateTime?


  // ----------------------------------------------------------
  // Comment → Post
  //
  // Every Comment belongs to exactly ONE Post.
  // ----------------------------------------------------------

  post Post @relation(
    fields: [postId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // Comment → User
  //
  // Every Comment has exactly ONE author.
  // ----------------------------------------------------------

  author User @relation(
    fields: [authorId],
    references: [id],
    onDelete: Restrict,
    onUpdate: Cascade
  )


  @@index([postId, createdAt])
  @@index([authorId, createdAt])
}


// ============================================================
// LIKE
// ============================================================

model Like {
  id        String   @id @default(cuid())

  // FKs
  userId    String
  postId    String

  createdAt DateTime @default(now())


  // ----------------------------------------------------------
  // Like → User
  //
  // Every Like belongs to exactly ONE User.
  // ----------------------------------------------------------

  user User @relation(
    fields: [userId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // Like → Post
  //
  // Every Like belongs to exactly ONE Post.
  // ----------------------------------------------------------

  post Post @relation(
    fields: [postId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // BUSINESS INVARIANT
  //
  // One User + One Post = at most one Like
  // ----------------------------------------------------------

  @@unique([userId, postId])

  @@index([postId, createdAt])
  @@index([userId, createdAt])
}


// ============================================================
// FOLLOW
// ============================================================

model Follow {
  id          String   @id @default(cuid())

  // Both FKs point to User.id
  followerId  String
  followingId String

  createdAt   DateTime @default(now())


  // ----------------------------------------------------------
  // Relationship #1
  //
  // User 1 ─── 0..N Follow
  //
  // User is the FOLLOWER.
  // ----------------------------------------------------------

  follower User @relation(
    "UserFollowing",
    fields: [followerId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // Relationship #2
  //
  // User 1 ─── 0..N Follow
  //
  // User is the person BEING FOLLOWED.
  // ----------------------------------------------------------

  following User @relation(
    "UserFollowers",
    fields: [followingId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // BUSINESS INVARIANT
  //
  // Same follower cannot follow same user twice.
  // ----------------------------------------------------------

  @@unique([followerId, followingId])

  @@index([followerId, createdAt])
  @@index([followingId, createdAt])
}


// ============================================================
// NOTIFICATION
// ============================================================

model Notification {
  id           String                 @id @default(cuid())

  // FKs
  recipientId  String
  actorId      String

  type         NotificationType
  entityType   NotificationEntityType
  entityId     String

  isRead       Boolean                @default(false)
  createdAt    DateTime               @default(now())
  readAt       DateTime?


  // ----------------------------------------------------------
  // Notification → User
  //
  // Recipient
  //
  // User 1 ─── 0..N Notification
  // ----------------------------------------------------------

  recipient User @relation(
    "NotificationRecipient",
    fields: [recipientId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // Notification → User
  //
  // Actor
  //
  // User 1 ─── 0..N Notification
  // ----------------------------------------------------------

  actor User @relation(
    "NotificationActor",
    fields: [actorId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // entityId is intentionally NOT a normal FK.
  //
  // Why?
  //
  // entityType can point to:
  // POST
  // COMMENT
  // FOLLOW
  //
  // This is a polymorphic reference.
  // ----------------------------------------------------------

  @@index([recipientId, isRead, createdAt])
  @@index([actorId, createdAt])
  @@index([entityType, entityId])
}


// ============================================================
// CONVERSATION
// ============================================================

model Conversation {
  id        String           @id @default(cuid())

  type      ConversationType

  createdAt DateTime         @default(now())
  updatedAt DateTime         @updatedAt


  // ----------------------------------------------------------
  // Conversation → ConversationParticipant
  //
  // Conversation 1 ─── 0..N Participants
  // ----------------------------------------------------------

  participants ConversationParticipant[]


  // ----------------------------------------------------------
  // Conversation → Message
  //
  // Conversation 1 ─── 0..N Message
  // ----------------------------------------------------------

  messages Message[]
}


// ============================================================
// CONVERSATION PARTICIPANT
// ============================================================

model ConversationParticipant {
  id             String   @id @default(cuid())

  // FKs
  conversationId String
  userId         String

  joinedAt       DateTime @default(now())
  leftAt         DateTime?


  // ----------------------------------------------------------
  // ConversationParticipant → User
  //
  // Every participant record belongs to exactly ONE User.
  // ----------------------------------------------------------

  user User @relation(
    fields: [userId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // ConversationParticipant → Conversation
  //
  // Every participant record belongs to exactly ONE Conversation.
  // ----------------------------------------------------------

  conversation Conversation @relation(
    fields: [conversationId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // BUSINESS INVARIANT
  //
  // A user cannot be added to the same conversation twice.
  // ----------------------------------------------------------

  @@unique([conversationId, userId])

  @@index([userId, joinedAt])
  @@index([conversationId, joinedAt])
}


// ============================================================
// MESSAGE
// ============================================================

model Message {
  id             String    @id @default(cuid())

  // FKs
  conversationId String
  senderId       String

  content        String

  createdAt      DateTime  @default(now())
  editedAt       DateTime?
  deletedAt      DateTime?


  // ----------------------------------------------------------
  // Message → Conversation
  //
  // Every Message belongs to exactly ONE Conversation.
  //
  // Message.conversationId is REQUIRED.
  // ----------------------------------------------------------

  conversation Conversation @relation(
    fields: [conversationId],
    references: [id],
    onDelete: Cascade,
    onUpdate: Cascade
  )


  // ----------------------------------------------------------
  // Message → User
  //
  // Every Message has exactly ONE sender.
  //
  // Message.senderId is REQUIRED.
  // ----------------------------------------------------------

  sender User @relation(
    "MessageSender",
    fields: [senderId],
    references: [id],
    onDelete: Restrict,
    onUpdate: Cascade
  )


  @@index([conversationId, createdAt])
  @@index([senderId, createdAt])
}
```
