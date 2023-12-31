## General notes on support

I primarily use and test Submariner with Navidrome and to a lesser degree, Subsonic.

Versions of Subsonic from before 3.0 had trouble with real directory hierarchies that didn't match a specific prescribed layout. Since 3.0, Submariner uses tag based IDs, so it shouldn't have issues with directory layout.

Some servers have differences in how they do IDs. This shouldn't doesn't affect anything, but UUID-style IDs generally avoid the risk of things like integer ID reuse bugs happening. Submariner will try to always update the database from the returned metadata, which may heal from ID reuse issues.

Note that the Subsonic protocol has no way to determine a featureset beyond API version. Submariner will try things blithely and get back unsupported if your implementation doesn't do them, usually disabling them from the UI. But it has to try first.

## Implementation notes

TODO: A feature matrix here.

### Navidrome

Doesn't support ratings. Ratings will persist in the local database, but won't be reflected on the server.

### lms

Doesn't support token authentication.

### Nextcloud Music

Doesn't do transcoding. Make sure your music is in a format Core Audio supports.