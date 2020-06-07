## Component Heirarchy

* <`Root`
  * <`App`
    * (...main component...)
***

## (...main component...) rendered Route components

###  `/`
* When not logged in:
  * < `Splash`

### `/account`
* <`AccountHeaderNav`
  * <`UserDropDown`
    *`Link`
  * <Route component={overview/profile}
* <`AccountSideBar`
* <`AccountFooterNav`

### `/account/profile`
* <`AccountEditForm`

### `/account/overview`
* <`AccountOverview`

### `/webplayer`
* When logged in:
  * <`HeaderNav`
    * <`UserDropDown`
      * < `Link`
  * <`WebplayerMainContent`
    * < `RecentlyPlayed`
      * < `PlaylistItem`
    * < `Recommended`
      * < `PlaylistItem`
    * < `GenreCollection`
      * < `GenreItem`
  * <`SideBar`
      * <`SideBarNav`
         * <`Link`
      * <`PlaylistActions`
         * <`Link`
      * <`PlaylistCollection`
         * <`Link`
  * <`PlayBar`
    * <`PlayerControlsLeft`
    * <`PlayerControlsCenter`
    * <`PlayerControlsRight`
    
* When NOT logged in:
  * <`HeaderNav`
    * <`Link`
  * <`WebplayerMainContent`
    * <`GenreCollection`
      * <`GenreItem`
  * <`SideBar`
    * <`SideBarNav`
      * <`Link`
    * <`PlaylistActions`
      * <`Link`
* <`FooterBarLink`
  * <`Link`

#### `webplayer/artist/:artistId`
  * < `ArtistShowPage`
    * < `QuickNav`
      * < `Link`
      * < `QuickNavDropDown`
    * < `ArtistAlbums`
      * < `AlbumItem`

#### `webplayer/user/:userId`
  * < `UserShowPage`
    * < `QuickNav`
    * < `UserPlaylists`
      * <`PlaylistItem`

#### `webplayer/genre/:categoryId`
  * < `GenreShowPage`
    * < `Playlist`

#### `webplayer/playlist/:playlistId`
  * < `PlaylistShowPage`
    * < `Track`

#### `webplayer/library/playlists`
  * < `LikedPlaylistIndex`
    * < `PlaylistItem`

#### `webplayer/library/albums`
  * < `LikedAlbumIndex`
    * < `AlbumItem`

#### `webplayer/library/artists`
  * < `FollowedArtistIndex`
    * < `ArtistItem`

#### `webplayer/library/tracks`
  * < `PlaylistShowPage`
    * < `Track`

#### `webplayer/search`
  * < `GenreIndex`
    * < `GenreItem`

#### `webplayer/search/:query`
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






