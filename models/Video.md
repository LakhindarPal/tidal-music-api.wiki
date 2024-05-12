# Model: Video

The `Video` model represents a Tidal video and its associated information.

## Properties

- `id` (number): The ID of the video.
- `title` (string): The title of the video.
- `type` (string): The type of the video.
- `duration` (number): The duration of the video in seconds.
- `explicit` (boolean): Indicates if the video contains explicit content.
- `releasedAt` (string): The release date of the video.
- `artists` ([ArtistLite](./ArtistLite)[]): An array of artist objects associated with the video.
- `image` ([Image](./Image)): An object containing URLs to images associated with the video.
