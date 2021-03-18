* `/us`
  * `musicPlayerComponent`
  * `navComponent`
* `/home` - discover songs
  * `Home`
* `/login` - login
  * `SessionForm`
* `/signup` - signup
  * `SessionForm`
* `/library` - show liked albums and liked artists
  * `Library`
* `/search` - search and show search results
  * `Search`
    * SearchResult
      * `SearchSongIndexItem`
      * `SearchAlbumIndexItem`
      * `SearchArtistIndexItem`
* `/artists/:artistId` - show artist
  * `ArtistIndex`
  * `ArtistIndexItem`
  * `ArtistShowHeader`
  * `ArtistShowPlaylist`
  * `ArtistShow`
* `/albums/:albumId` - show album
  * `AlbumIndex`
  * `AlbumIndexItem`
  * `AlbumShowHeader`
  * `AlbumShowPlaylist`
  * `AlbumShow`
* `/songs/:songId` - show song
  * `SongIndex`
  * `SongIndexItem`
  * `SongShowHeader`
  * `SongShowPlaylist`
  * `SongShow`
* `/liked-songs - show liked songs
  * `LikedSongs`
  * `LikedSongsPlaylist`
  * `LikedSongsHeader`