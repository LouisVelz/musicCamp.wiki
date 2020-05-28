```
{  
  entities: {  
     songs: {
       1: {
           id: 1,
           title: "Lucky in the Sky without Diamonds",
           album_id: 1,
           artist_id: 11,
           track_num: 1,
           genre_tag: [1],
          },
       2: {
           id: 2,
           title: "Getting Betterer",
           album_id: 1,
           artist_id: 11,
           track_num: 2,
           genre_tag: [3],
          },
       3: {
           id: 3,
           title: "Fixin a whole",
           album_id: 1,
           artist_id: 11,
           track_num: 3,
           genre_tag: [6],
          }
     },
     users: {
       11: {
           id: 11,
           username: "The bees",
           description: "The bees started in the 10's, they play rock and punk rock",
           genres: [2,3,4,5,6],
           albums: [1,2,3],
          },
       13: {
           id: 13,
           username: "The windows",
           description: "The windows started to play in 2015, they have a great career in metal"
           genres: [1],
           albums: [4,5,6],
          }
     },
     albums: {
       1: {
           id: 1,
           title: "Dr salt and pepper and the lonely livers",
           description: "first album by The Bees recorded in 2012",
           artist_id: 11,
           genres: [2,3,4,5,6],
           songs: [1,2,3,4,5,6],
          },
       4: {
           id: 4,
           title: "Strange Days",
           description: "first album by The window, the one everyone likes the most",
           artist_id: 13,
           genres: [2,3,4,5,6],
           songs: [1,2,3,4,5,6],
          }
     },
     genres: {
       1: {
           id: 1,
           tag: rock
          },
       2: {
           id: 2,
           tag: metal
          },
       3: {
           id: 3,
           tag: punk
          },
       4: {
           id: 4,
           tag: folk-rock
          },
       5: {
           id: 5,
           tag: progressive rock
          },
       6: {
           id: 6,
           tag: jazz
          }
     },
  },
  ui: {
     loading: true/false
  },
  modal: {
     open: true/false
  },
  errors: {
     login: ["Incorrect username/password combination"],
     upload: ["album/song title can't be blank"]
  },
  session: { currentUserId: 11 }
}
```
