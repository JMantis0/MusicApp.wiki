Controls all the mappings in relation to playlists, including all CRUD operations. PlaylistController contains the following methods:

> ### public ResponseEntity<Playlist> createPlaylist(@RequestBody Playlist playlist)
> > Creates a new playlist from the inputted request body, which is converted into a playlist. Will attempt to create the playlist, and if failed, will return a 'HttpStatusCode = 401'. If successful, will return a 'HttpStatusCode - 200'.
> ### public ResponseEntity<List<Playlist>> readPlaylist(@RequestParam String username)
> > Attempts to read all the playlists created by the given user. Will always return a 'HttpStatusCode = 200'.
> ### public ResponseEntity<List<Song>> readPlaylistSongsByPlaylistId(@RequestParam String playlistId)
> > Will attempt to read a playlist determined by its playlistId. If successful, will return the list of songs on the playlist with a 'HttpStatusCode = 200'. If a failure occurs, will return just a 'HttpStatusCode = 401'.
> ###
>