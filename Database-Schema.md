# Users
column name | data type | options
---|---|---
`id` | integer|primary key
`username`|string|null: false, unique: true
`email`|string|null: false
`password_digest`|string|null: false 
`session_token`|string|null: false
`followable`|references|polymorphic: true
`created_at`|datetime
`updated_at`|datetime

# Playlists
column name | data type | options
---|---|---
`id`|integer|primary key
`user_id`|integer|null: false, indexed
`title`|string|null: false
`description`|text|optional: true
`img_url`|string|optional:true
`followable`|references|polymorphic: true
`likeable`|references|polymorphic: true
`created_at`|datetime
`updated_at`|datetime

# Tracks
column name | data type | options
---|---|---
`id`|integer|primary key
`title`|string|null: false
`playlist_id`|integer|null: false, indexed
`album_id`|integer|null: false, indexed
`likeable`|references|polymorphic: true
`created_at`|datetime
`updated_at`|datetime

# Albums
column name | data type | options
---|---|---
`id`|integer|primary key
`title`|string|null: false
`artist_id`|integer|null: false, indexed
`year`|integer|optional: true
`likeable`|references|polymorphic: true
`created_at`|datetime
`updated_at`|datetime

# Artists
column name | data type | options
---|---|---
`id`|integer|primary key
`name`|string|null: false
`followable`|references|polymorphic: true
`created_at`|datetime
`updated_at`|datetime