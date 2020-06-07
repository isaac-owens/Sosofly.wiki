API Endpoints

***

## `Root`
* `GET staticpages/root` --> root page

## `Users`

* `GET /api/users` --> returns users for user search
* `POST /api/users` --> sign up new user
* `SHOW /api/users/:id` --> display user profile
* `PATCH /api/users/:id` --> edit user profile

## `Session`

* `POST /api/session` --> login
* `DELETE /api/session` --> logout

## `Playlists`

* `GET /api/playlists/:playlist_id/tracks` --> get a playlist's tracks
* `GET /api/playlists/:playlist_id` --> get a playlist
* `GET /api/users/:user_id/playlists` --> get a user's playlists
* `POST /api/users/:user_id/playlists` --> create a new playlist
* `POST /api/playlists/:playlist_id` --> add tracks to playlist
* `PUT /api/playlists/:playlist_id/tracks` --> reorder or replace a playlist's tracks
* `PUT /api/playlists/:playlist_id` --> update a playlist's details
* `DELETE /api/playlists/:playlist_id` --> remove a playlist
* `DELETE /api/playlists/:playlist_id/tracks` --> remove a track from a playlist
* `SHOW /api/playlist/:id` --> renders playlist show page


## `Tracks`

* `GET /api/tracks` --> get tracks for search
* `GET /api/tracks/:id` --> get a track

## `Albums`

* `GET /api/albums` --> get albums for search
* `GET /api/albums/:id/tracks` --> get an album's tracks
* `SHOW /api/album/:id` --> album show page

## `Artists`

* `GET /api/artists` --> returns artists for search
* `SHOW /api/artist/:id` --> artist show page

## `Search`

* `GET /api/search` --> get search results filtered by query params

## `Likes`

* `POST /api/playlists/:playlist_id/likes` --> like a playlist
* `DELETE /api/playlists/:playlist_id/likes` --> unlike a playlist
* `POST /api/albums/:album_id/likes` --> like an album
* `DELETE /api/albums/:album_id/likes` --> unlike an album
* `POST /api/tracks/:track_id/likes` --> like a track
* `DELETE /api/tracks/:track_id/likes` --> unlike a track

## `Follows`

* `POST /api/artists/:artist_id/follows` --> follow an artist
* `DELETE /api/artists/:artist_id/follows` --> unfollow an artist