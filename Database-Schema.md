# Users
column name | data type | options
---|---|---
`id` | integer|primary key
`username`|string|null: false, unique: true
`email`|string|null: false
`password_digest`|string|null: false 
`session_token`|string|null: false
`created_at`|datetime
`updated_at`|datetime

(t.references `followable` polymorphic: true)

# Playlists
column name | data type | options
---|---|---
`id`|integer|primary key
`user_id`|integer|null: false, indexed
`title`|string|null: false
`description`|text|optional: true
`created_at`|datetime
`updated_at`|datetime

(t.references `followable` polymorphic: true)

(t.references `likeable` polymorphic: true)

# Tracks
column name | data type | options
---|---|---
`id`|integer|primary key
`title`|string|null: false
`playlist_id`|integer|null: false, indexed
`album_id`|integer|null: false, indexed
`created_at`|datetime
`updated_at`|datetime

(t.references `likeable` polymorphic: true)

# Albums
column name | data type | options
---|---|---
`id`|integer|primary key
`title`|string|null: false
`artist_id`|integer|null: false, indexed
`year`|integer|optional: true
`created_at`|datetime
`updated_at`|datetime

(t.references `likeable` polymorphic: true)
# Artists
column name | data type | options
---|---|---
`id`|integer|primary key
`name`|string|null: false
`created_at`|datetime
`updated_at`|datetime

(t.references `followable` polymorphic: true)