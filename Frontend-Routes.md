## Component Heirarchy

* <`Root`
  * <`App`
    * <`HeaderNav`
      * <`UserDropDown`
      * <`Link`
    * (...main component...)
    * <`SideBar`
      * <`SideBarNav`
         * <`Link`
      * <`PlaylistActions`
         * <`Link`
      * <`PlaylistCollection`
         * <`Link`
    * <`PlayBar`
      * <`NowPlaying`
      * <`Controls`
      * <`PlayQueue
      * <`Volume`


***

## (...main component...) rendered routes and components

###  `/`
* When not logged in:
  * < `Splash`
    
* When logged in:
  * < `RecentlyPlayed`
    * < `PlaylistItem`
  * < `Recommended`
    * < `PlaylistItem`
  * < `GenreCollection`
    * < `GenreItem`

#### `/artist/:artistId`
  * < `ArtistShowPage`
    * < `QuickNav`
      * < `Link`
      * < `QuickNavDropDown`
    * < `ArtistAlbums`
      * < `AlbumItem`

#### `/user/:userId`
  * < `UserShowPage`
    * < `QuickNav`
    * < `UserPlaylists`
      * <`PlaylistItem`

#### `/genre/:categoryId`
  * < `GenreShowPage`
    * < `Playlist`

#### `/playlist/:playlistId`
  * < `PlaylistShowPage`
    * < `Track`

#### `/library/playlists`
  * < `LikedPlaylistIndex`
    * < `PlaylistItem`

#### `/library/albums`
  * < `LikedAlbumIndex`
    * < `AlbumItem`

#### `/library/artists`
  * < `FollowedArtistIndex`
    * < `ArtistItem`

#### `/library/tracks`
  * < `PlaylistShowPage`
    * < `Track`

#### `/search`
  * < `GenreIndex`
    * < `GenreItem`

#### `/search/:query`
  * < `TopResult`
  * < `TopSongs`
    * < `TrackItem`
  * < `ArtistSearch`
    * < `ArtistItem`
  * < `AlbumSearch`
    * < `AlbumItem`
  * < `PlaylistSearch`
    * < `PlaylistItem`
  * < `ProfileSearch`
    * < `ProfileItem`
  * < `GenreSearch`
    * < `GenreItem`

#### `/login`
  * < `LoginFormContainer`
    * < `SessionForm`

#### `/signup`
  * < `SignupFormContainer`
    * < `SessionForm`






