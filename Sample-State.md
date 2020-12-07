```js
{
  entities: {
    users: {
      3: {
        id: 3,
        username: "Dhiveshan",
        email: "DhiveshanChetty@gmail.com"
      },
      4: {
        id: 4,
        username: "RizzaCarla",
        email: "RizzaMarzo@gmail.com"
      }
    },
    artists: {
      1: {
        id: 1,
        artistName: "FKJ",
      },
      2: {
        id: 2,
        artistName: "(((0)))",
      }
    },
    albums: {
      1: {
        id: 1,
        albumTitle: "Ylang Ylang EP",
        totalAlbumTime: "22 mins 22 secs",
        artistId: 1
      },
      2: {
        id: 2,
        albumTitle: "(((2)))",
        totalAlbumTime: "33 mins 33 secs",
        artistId: 2
      }
    },
    songs: {
      1: {
        id: 1,
        albumId: 1,
        songTitle: "Ylang Ylang",
        totalSongTime: "4:44"
      },
      2: {
        id: 2,
        albumId: 2,
        songTitle: "iFeel",
        totalSongTime: "3:33"
      }
    },
    mainPlaylistLikes: {
      1: {
        id: 1,
        mainLikedSongId: 1,
        mainPlaylistId: 1
      }
    },
    mainPlaylist: {
      1: {
        id: 1,
        totalCount: "88 songs",
        playlistName: "Playlist 5",
        authorId: 4
      }
    },
    otherPlaylistLikes: {
      1: {
        id: 2,
        otherLikedSongId: 3,
        otherPlaylistId: 4
      }
    },
    otherPlaylists: {
      1: {
        id: 1,
        totalCount: "39 songs",
        playlistName: "Playlist 3",
        authorId: 3
      }
    }
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 4 }
}
```