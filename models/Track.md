# Model: Track

The `Track` model represents a Tidal track and its associated information.

## Properties

- `id` (number): The ID of the track.
- `type` (string): The type of the track.
- `title` (string): The title of the track.
- `duration` (number): The duration of the track in seconds.
- `explicit` (boolean): Indicates if the track contains explicit content.
- `position` (number): The position of the track.
- `artists` ([ArtistLite](./ArtistLite)[]): An array of artist objects associated with the track.
- `album` ([AlbumLite](./AlbumLite) | null): The album object associated with the track. Can be null if not available.
- `image` ([Image](./Image)): An object containing URLs to images associated with the track.
