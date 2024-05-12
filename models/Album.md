# Model Album

The `Album` model represents a Tidal album and its associated information.

## Properties

- `id` (number): The ID of the album.
- `type` (string): The type of the album.
- `title` (string): The title of the album.
- `explicit` (boolean): Indicates if the album contains explicit content.
- `releasedAt` (string): The release date of the album.
- `artists` ([ArtistLite](./ArtistLite)[]): An array of artist objects associated with the album.
- `tracks` ([Track](./Track)[]): An array of track objects associated with the album.
- `image` ([Image](./Image)): An object containing URLs to images associated with the album.
