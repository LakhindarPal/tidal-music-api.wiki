# Model: Mix

The `Mix` models represents a Tidal mix and its associated information.

## Properties

- `id` (number): The ID of the mix.
- `type` (string): The type of the mix.
- `title` (string): The title of the mix.
- `artists` ([Artist](./Artist)[]): An array of artist objects associated with the mix.
- `tracks` ([Track](./Track)[]): An array of track objects associated with the mix.
- `image` ([Image](./Image)): An object containing URLs to images associated with the mix.
