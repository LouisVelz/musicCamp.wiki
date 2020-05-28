# Frontend Routes
Component App gets hooked to root id and encloses other components which most of the time will only re-render based on the path using React-Router Switch

+ Root
  + App
    + NavBar
    + (Main component)
    + Footer

Components enclosed in React-Router Switch and the path that will make them render. All components will use the same Navbar and Footer

+ /singup
  + SessionForm
+ /login
  + SessionForm
+ /users
  + UserIndex
    + AlbumIndex
      + SongIndex
        + SongIndexItem
+ /users/:userId
  + ArtistComponent (artist show)
    + AlbumIndex
      + SongIndex
        + SongIndexItem
+ /albums/:albumId
  + AlbumComponent (album show)
    + SongIndex
      + SongIndexItem
+ /songs/:songId
  + SongComponent (song show)
+ /albums/new
  + AlbumForm
+ /albums/:albumId/edit
  + AlbumForm
+ /songs/new
  + SongForm
+ /songs/:songId/edit
  + SongForm