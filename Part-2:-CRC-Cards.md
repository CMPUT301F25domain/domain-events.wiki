### User
| Responsibility | Collaborators |
|----------------|----------------|
| Hold profile data | SessionManager |
| Own/relate to domain data | UserRepository |
| Manage privacy flags and settings | Entry |


### SessionManager
| Responsibility | Collaborators |
|----------------|----------------|
| Handle sign-in/out and current user | UserRepository |
| Maintain auth state listener | FirestoreGateway |
| Token refresh and auth guard for data ops | EntryRepository |


### Entry (core domain project)
| Responsibility | Collaborators |
|----------------|----------------|
| Represent user-created record (id, ownerId, title, body,<br>timestamp, location/photoUris/tags/visibility) | EntryRepository |
| Validate fields (title not empty, etc.) | ImageStorageService |
| Own relationships to user content | User |


### EntryRepository
| Responsibility | Collaborators |
|----------------|----------------|
| CRUD for Entry (create, update, delete, query by tag/date) | FirestoreGateway |
| Handle pagination & query composition | SyncManager |
| Map Firestore docs ↔ Entry objects | Validator |
| Expose flows/LiveData for UI | ImageStorageService |


### EntryController
| Responsibility | Collaborators |
|----------------|----------------|
| Orchestrate use cases (create, attach images, edit, delete) | SessionManager |
| Enforce business rules (limits per day, field policies) | UserRepository |
| Combine repositories for workflow | Entry |


### Comment
| Responsibility | Collaborators |
|----------------|----------------|
| Represent discussion on an Entry (id, entryId, authorId, text, timestamp) | CommentRepository |
| Support user interaction threads | User |
| Reference parent Entry | Entry |


### CommentRepository
| Responsibility | Collaborators |
|----------------|----------------|
| CRUD for Comment, stream comments per Entry | FirestoreGateway |
| Map Firestore docs ↔ Comment objects | ImageStorageService |
| Manage comment auth & access | SessionManager |


### Tag
| Responsibility | Collaborators |
|----------------|----------------|
| Lightweight label (name, color) | Entry |
| Used for filtering/search | EntryRepository |


### UserRepository
| Responsibility | Collaborators |
|----------------|----------------|
| CRUD for User profiles and caching | FirestoreGateway |
| Update profile settings and avatar | ImageStorageService |
| Sync with session data | SessionManager |


### FirestoreGateway
| Responsibility | Collaborators |
|----------------|----------------|
| Firestore access (collections, queries, transactions) | EntryRepository |
| Handle uniform error mapping & retry policy | ImageStorageService |
| Manage authentication layer | Validator |
| Shared gateway across data modules | SessionManager |


### ImageStorageService
| Responsibility | Collaborators |
|----------------|----------------|
| Upload/download/delete media | EntryController |
| Generate download URLs | EntryRepository |
| Maintain optional local cache & size handling | UserRepository |


### SyncManager
| Responsibility | Collaborators |
|----------------|----------------|
| Queue writes while offline | FirestoreGateway |
| Resolve conflicts on reconnect (client-wins/merge) | Repositories |


### Validator
| Responsibility | Collaborators |
|----------------|----------------|
| Field-level & aggregate validation (title length, tag count, image size) | EntryController |
| Reusable rules for tests | Repositories |
| Integrate validation for UI ViewModels | — |
