# Models

***
## Album
> An Album object for handling all album requests and processing. Contains:
> * albumId : A string representation of the albums ID.
> * title   : The albums title.
## Artist
> An Artist object for handling all artist requests and processing. Contains:
> * artistId : A string representation of the artists ID.
> * name : The artists name.
> * picture : The URL to a picture of the artist.
## Playlist
> A Playlist object for handling all playlist requests and processing. Contains:'
> * playlistId : A string representation of the playlists Id.
> * username : The owner of the playlist.
> * playlistName : The name of the playlist.
> * songs: A list of all songs in a playlist.
## Song
> A Song object for handling all song requests and processing. Contains:
> * songId: A string representation of the songs ID.
> * title : The song title.
> * preview : The preview of the song, held as a link to a mp3.
> * artist : The artist of the song
> * album : The album the song is a part of.
## User
> A User object for handling all user requests and processing. Contains:
> * userId : A string representation of the users ID.
> * firstName : The first name of the user.
> * lastName : The last name of the user.
> * username : The username of the user.
> * password : The password of the user.