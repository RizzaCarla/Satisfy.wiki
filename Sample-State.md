# Under Construction

```
{
  entities: {
    users: {
      artists: {
        1: {
         id: 1,
         username: "FrenchKiwiJuice",
         email: "frenchkiwijuice@gmail.com",
         session_token: "74da9DABOthekingQDdygw",
         password_digest: "678872097456440246833",
         creator: true,
         artist_name: "FKJ",
         image_url: "https://fakeurl.com",
         playlist: {
           1: {
             id: 1,
             playlist_name: "Playlist 5",
             songs: {
               1: {
                 id: 2,
                 song_title: "iFeel",
                 album_title: "(((0)))",
                 date_added: 09/21/2020,
                 liked: true,
                 total_song_time: 258
               }
             }
           }
         }
       },
       2: {
         id: 2,
         username: "JuneMarieezy",
         email: "JuneMarieezy@gmail.com",
         session_token: "74da8BABAqgueenQDdygw",
         password_digest: "45216321164856123461",
         creator: true,
         artist_name: "(((0)))",
         image_url: "https://fakeurl.com",
         playlist: "Playlist 3"
       },
      }
      3: {
        id: 3,
        username: "Dhiveshan",
        email: "DhiveshanChetty@gmail.com",
        session_token: "74djd8sLAq93KeI1Ddygw",
        password_digest: "51648951554124751245",
        creator: false,
        image_url: "https://fakeurl.com",
        playlist: "Playlist 1"
      },
      4: {
        id: 4,
        username: "RizzaCarla",
        email: "RizzaMarzo@gmail.com",
        session_token: "74da9sKU7e02ujs87hJWfw",
        password_digest: "115114795278307892358",
        creator: false,
        image_url: "https://fakeurl.com",
        playlist: "Playlist 2"
      }
    },
    songs: {
      1: {
        id: 1,
        song_title: "Ylang Ylang",
        total_song_time: 213,
        album_id: 1
      },
      2: {
        id: 2,
        song_title: "iFeel",
        total_song_time: 258,
        album_id: 2
      }
    },
    albums: {
      1: {
        album_title: "Ylang Ylang EP",
        artist_id: 1,
        total_album_time: 1270    
      },
      2: {
        album_title: "(((2)))",
        artist_id: 2,
        total_album_time: 2407
      }
    },
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 4 }
}
```