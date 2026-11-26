# Watcharr on TOS privacy policy

Your NAS administrator operates this Watcharr instance. The app keeps account names, password hashes, profile information, watchlists, ratings, notes, tags, and activity. Settings, the SQLite database, caches and service logs are stored on the NAS. Watcharr uses this data to sign users in, track viewing and support selected integrations. Profile and list visibility depend on the user's profile settings.

Film and television lookups send the search query or media identifiers, the configured API credential, and normal connection metadata to TMDB. Posters may be loaded from its image service. Optional game metadata, media-server sign-in and sync, or Trakt imports contact the configured Twitch/IGDB, Jellyfin, Emby, Plex, or Trakt services and send the associated credentials, selections or IDs. The NAS retrieves the container image from GitHub Container Registry, which receives the usual request metadata.

Users can view, edit or remove watchlist entries and tags through the interface. Data remains until deleted, subject to NAS backup retention. Service logs rotate with up to three archived files and a 28-day age limit for rotated logs. Contact the NAS administrator about account removal, backups, or access to instance data. For packaging issues, use the [package repository](https://github.com/LuYifei-TOS-Apps/tos-watcharr/issues).

The package runs Watcharr as a non-root user and restricts application-directory access. Keep the administrator password and backups private. Use a trusted network or HTTPS and review the sign-up and profile visibility settings before sharing the instance.
