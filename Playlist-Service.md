A service for handling all playlist services. Contains:
> ### public boolean createPlaylist(Playlist playlist)
> > Takes a playlist to attempt to create, checking the repository for a pre-existing playlist with the same name under the current user.
> > Returns true if the playlist was able to be created, false otherwise.
> ### public List<Playlist> readPlaylist(String username)
> > Takes a username and finds all playlists owned by the current user.
> > Returns a list of all playlists owned by the given user.
> ### public List<Song> readPlaylistSongsByPlaylistId(String playlistId)
> > Takes a playlistId and attempts to find all songs in the given playlist.
> > Returns a list of all the songs in the playlist, null if the playlist cannot be found.
> ### public Playlist readPlaylistById(String playlistId)
> > Takes a playlistId and attempts to find the playlist in the repository.
> > Returns the playlist found, null if it cannot be found.
> ### public Playlist updatePlaylist(Playlist playlist)
> > Takes a playlist and attempts to find the matching playlist and update it.
> > Returns the updated playlist if found, null if it cannot be found.
> ### public Playlist updatePlaylistSongs(String playlistId, Song song)
> > Takes a playlistId and a song to add to the playlist
> > Returns the updated playlist or null if the playlist cannot be found.
> ### public void deletePlaylist(String playlistId)
> > Takes a playlistId of a playlist to delete.
> > Does not return anything
> ### public Playlist deletePlaylistSong(String playlistId, String songId)
> > Takes a playlistId and a songId and attempts to remove the song from the playlist.
> > Returns the updated playlist if successful, null if the song or playlist cannot be found.