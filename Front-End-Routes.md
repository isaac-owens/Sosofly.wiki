## Component Heirarchy

* <`Root`
  * <`App`
    * <`HeaderNav`
      * <`DropDown`
    * ...main component...
    * <`SideBar`
      * <`SideBarNav`
      * <`Library`
    * <`PlayBar`
      * <`NowPlaying`


***

## Rendered Routes

###  `/`
  * < `RecentlyPlayed`
    * < `Playlist`
  * < `Recommended`
    * < `Playlist`
  * < `GenreCollection`
    * < `Playlist`
#### `/genre/:category_id`
  * < `Genre`
#### `/playlist/:playlist_id`
  * < `PlaylistPage`
    * < `Track`
#### `/library/playlists`
  * < `LikedPlaylistIndex`
    * < `Playlist`
#### `/library/albums`
  * < `LikedAlbumIndex`
    * < `LikedAlbumItem`
#### `/library/artists`
  * < `FollowedArtistIndex`
    * < `FollowedArtistItem`
#### `/library/tracks`
  * < `LikedTrackIndex`
    * < `Track`
#### `/search`
  * < `Genre`
#### `/artist/:artist_id`
  * < `ArtistProfile`
#### `/user/:user_id`
  * < `UserProfile`
#### `/login`
  * < `LoginForm`
#### `/signup`
  * < `SignupForm`






