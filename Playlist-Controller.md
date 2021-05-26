Controls all the mappings in relation to playlists, including all CRUD operations. PlaylistController contains the following methods:

> ### public ResponseEntity<Playlist> createPlaylist(@RequestBody Playlist playlist)
> > Creates a new playlist from the inputted request body, which is converted into a playlist. Will attempt to create the playlist, and if failed, will return a 'HttpStatusCode = 401'. If successful, will return a 'HttpStatusCode - 200'.
> ### public ResponseEntity<List<Playlist>> readPlaylist(@RequestParam String username)
> > Attempts to read all the playlists created by the given user. Will always return a 'HttpStatusCode = 200'.
> ### public ResponseEntity<List<Song>> readPlaylistSongsByPlaylistId(@RequestParam String playlistId)
> > Will attempt to read a playlist determined by its playlistId. If successful, will return the list of songs on the playlist with a 'HttpStatusCode = 200'. If a failure occurs, will return just a 'HttpStatusCode = 401'.
> ### public ResponseEntity<Playlist> updatePlaylist(@RequestBody Playlist playlist)
> > Attempts to update a playlist with a new playlist recieved from the front end. If the playlist cannot be updated for some reason, will return a 'HttpStatusCode = 401'. If the update is successful, will return the updated playlist and a 'HttpStatusCode = '200'.
> ### public ResponseEntity<Playlist> updatePlaylistSongs(@RequestParam String playlistId, @RequestBody Song song)
> > Attempts to add a new song to a given playlist, using the inputted playlistId and the song object. If successful, will return the updated playlist containing the new song and a 'HttpStatusCode = 200'. If a failure occurs, will return only a 'HttpStatusCode = 401'.
> ### public ResponseEntity<Playlist> updatePlaylistSongsMultiple(@RequestParam String playlistdId, @RequestBody List<Song> songs)
> > Iterates through the list of songs inputted from the frontend, and updates the playlist using the updatePlaylistSongs method. Will always return a 'HttpStatusCode = 200'.
> ### public ResponseEntity<List<Playlist>> deletePlaylist(@RequestParam String playlistId)
> > Removes a playlist from the database, failing if it cannot. Will find the owner of the playlist. If a failure occurs, will only return a 'HttpStatusCode = 401'. If successful, will return a list of all the users playlists, updated to not include the deletion and a 'HttpStatusCode = 200'.
> ## public ResponseEntity<Playlist> deletePlaylistSong(@RequestParam String playlistId, @RequestParam String songId)
> > Attempts to remove a song from the given playlist. If a failure occurs, will only return a 'HttpStatusCode = 401'. If successful, will return the updated playlist and a 'HttpStatusCode = 200'.