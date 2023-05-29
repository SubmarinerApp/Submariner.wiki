## General notes on support

I primarily use and test Submariner with Navidrome and to a lesser degree, Subsonic.

Servers like Navidrome are recommended because exact filesystem layout is unnecessary and often unwanted - the artificial view based on tags is less likely to cause problems with the data model.

Some servers have differences in how they do IDs. This shouldn't doesn't affect anything, but UUID-style IDs generally avoid the risk of things like integer ID reuse bugs happening.

Note that the Subsonic protocol has no way to determine a featureset beyond API version. Submariner will try things blithely and get back unsupported if your implementation doesn't do them.

## Implementation notes

TODO: A feature matrix here.

### Navidrome

Doesn't support ratings. Ratings will persist in the local database, but won't be reflected on the server.

### lms

Doesn't support token authentication.

### Nextcloud Music

Doesn't do transcoding. Make sure your music is in a format Core Audio supports.