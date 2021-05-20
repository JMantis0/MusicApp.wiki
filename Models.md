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
> A Playlist object for handling all playlist requests and processing. Contains:
> * tracks : A list of all tracks in a playlist.
## Track
> A Track object for handling all track requests and processing. Contains:
> * trackId : A string representation of the tracks ID.
> * title : The tracks title.
> * preview : The preview title of the track.
> * artist : The artist of the track
> * album : The album the track is a part of.
## User
> A User object for handling all user requests and processing. Contains:
> * userId : A string representation of the users ID.
> * firstName : The first name of the user.
> * lastName : The last name of the user.
> * username : The username of the user.
> * password : The password of the user.