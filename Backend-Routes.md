# Backend Routes

## HTML
+ GET / StaticPagesController#root

## API Endpoints

### **Users**
+ GET /api/users
  + returns user information, albums, songs and genres which can be accessed with the search feature
+ GET /api/users/:id
  + returns an artist show page and all the songs and albums belonging to the artist
+ POST /api/users
  + renders new page for user sign up
### **Session**
+ POST /api/session
  + log in
+ DELETE /api/session
  + log out
## All the following POST/PATCH/DELETE actions require user login
### **Albums**
+ GET /api/albums
  + returns relevant albums filter by data/params
+ GET /api/albums/:id
  + returns an album and the songs belonging to that album
+ POST /api/albums
  + creates an album
+ PATCH /api/albums/:id
  + edits an album (title, description, etc)
+ DELETE /api/albums/:id
  + deletes an album and all the songs belonging to that album
### **Songs**
+ GET /api/songs
  + returns relevant songs filter by data/params accessed with the search feature
+ GET /api/songs/:id
  + returns a song 
+ POST /api/songs/:id
  + creates a song inside an album
+ PATCH /api/songs/:id
  + edits a song (title, description, etc)
+ DELETE /api/songs/:id
  + deletes a song
### **Genres**
+ GET /api/genres
  + returns relevant albums, artists, songs belonging to that genre

### **Bonus**
+ There can be more routes directing to other pages like bandcamp weekly, selling right now, bandcamp daily and others