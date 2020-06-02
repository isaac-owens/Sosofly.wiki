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
        * <`NowPlaying`
        * <`Controls`
        * <`PlayQueue
        * <`Volume`
    
* When NOT logged in:
  * <`HeaderNav`
    * <`Link`
  * <`GenreCollection`
    <`GenreItem`
  * <`SideBar`
        * <`SideBarNav`
           * <`Link`
        * <`PlaylistActions`
           * <`Link`
* <`FooterLink`
  * <`Link`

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






