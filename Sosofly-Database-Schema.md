# Users
column name | data type | options
---|---|---
`id` | integer|
`username`|string
`email`|string
`password_digest`|string
`session_token`|string
`created_at`|datetime
`updated_at`|datetime

# Playlists
column name | data type | options
---|---|---
`id`|integer
`user_id`|integer
`title`|string
`description`|text
`img_url`|string

# Tracks
column name | data type | options
---|---|---
`id`|integer
`title`|string
`playlist_id`|integer
`album_id`|integer

# Albums
column name | data type | options
---|---|---
`id`|integer
`title`|string
`artist_id`|integer
`year`|integer

# Artists
column name | data type | options
---|---|---
`id`|integer
`name`|string
