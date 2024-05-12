# Model: Artist

The `Artist` model represents a Tidal artist and its associated information.

## Properties

- `id` (number): The ID of the artist.
- `name` (string): The name of the artist.
- `type` (string): The type of the artist.
- `bio` (string): The biography of the artist.
- `mixes` ([Mix](./Mix)[]): An array of mix objects associated with the artist.
- `albums` ([Album](./Album)[]): An array of album objects associated with the artist.
- `credits` ([Track](./Track)[]): An array of track objects where the artist is credited.
- `singles` ([Album](./Album)[]): An array of single album objects associated with the artist.
- `playlists` ([Playlist](./Playlist)[]): An array of playlist objects associated with the artist.
- `videos` ([Video](./Video)[]): An array of video objects associated with the artist.
- `tracks` ([Track](./Track)[]): An array of track objects associated with the artist.
- `image` ([Image](./Image)): An object containing URLs to images associated with the artist.

## Note

- `tracks` property in `mixes`, `albums`, `singles`, and `playlists` can be empty. You are asked to check and fetch the tracks separately if necessary.
