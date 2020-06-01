# Users
column name | data type | options
---|---|---
`id` | integer|primary key
`username`|string|null: false, unique: true
`email`|string|null: false
`birthdate`|date|null: false
`gender`|string|null: false
`password_digest`|string|null: false 
`session_token`|string|null: false
`created_at`|datetime
`updated_at`|datetime

# Playlists
column name | data type | options
---|---|---
`id`|integer|primary key
`creator_id`|integer|null: false, indexed
`genre_id|integer|optional: true, indexed
`title`|string|null: false
`description`|text|optional: true
`created_at`|datetime
`updated_at`|datetime

# Tracks
column name | data type | options
---|---|---
`id`|integer|primary key
`title`|string|null: false
`aws_url`|string|null: false
`album_id`|integer|null: false, indexed
`created_at`|datetime
`updated_at`|datetime

# Artists
column name | data type | options
---|---|---
`id`|integer|primary key
`name`|string|null: false
`biography`|text|optional: true
`created_at`|datetime
`updated_at`|datetime

# Albums
column name | data type | options
---|---|---
`id`|integer|primary key
`title`|string|null: false
`artist_id`|integer|null: false, indexed
`year`|integer|optional: true
`created_at`|datetime
`updated_at`|datetime

# Genres
column name | data type | options
---|---|---
`id`|integer|primary key
`category`|string|null: false

# Likes
column name | data type | options
---|---|---
`id`|integer|null: false
`liker_id`|integer|null: false, indexed
`likeable_id|integer|null: false, indexed
`likeable_type|string|null: false
`created_at`|datetime
`updated_at`|datetime

# Follows
column name | data type | options
---|---|---
`id`|integer|null: false
`follower_id`|integer|null: false, indexed
`followable_id`|integer|null: false, indexed
`followable_type`|integer|null: false, indexed

# Added_Tracks
column name | data type | options
---|---|---
`playlist_id`|integer|null: false
`track_id`|integer|null: false