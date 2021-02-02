## Overall Database Schema
<img src="https://github.com/Kimi-Zou/capstone-make-a-wish/blob/main/documentation/database-schema.png?raw=true" alt="Capstone project Make-a-Wish Database Schema" width="1000">

## Table - Relationships
<img src="https://github.com/Kimi-Zou/capstone-make-a-wish/blob/main/documentation/table-relationships.png?raw" alt="Capstone project Make-a-Wish Database Relationships Table Diagram" width="300" />

* Status Codes:
<br>&nbsp; 0 - Pending
<br>&nbsp; 1 - Accepted
<br>&nbsp; 2 - Declined

* User IDs:
<br>&nbsp; user_one_id < user_two_id

## Table - EntityTypes
<img src="https://github.com/Kimi-Zou/capstone-make-a-wish/blob/main/documentation/table-entity-types.png?raw=true" alt="Capstone project Make-a-Wish Database EntityTypes Table Diagram" width="300" />

* Define Entity Types with seed data:

| Entity Type ID | Entity | Notification description |
| --- | ----------- | ----- |
| 1 | Friend | Creating a friend request. |
| 2 | Friend | Accepting a friend request. |
| ... | ... | ... |

## Table - NotificationObjects
<img src="https://github.com/Kimi-Zou/capstone-make-a-wish/blob/main/documentation/table-notification-objects.png?raw=true" alt="Capstone project Make-a-Wish Database NofiticationObjects Table Diagram" width="300" />

* Entity ID:
<br>&nbsp; Based on Entity Type, fetch entity from Users/Relationships/Wishes Table. `entity_id` will be the `id` of that table.
