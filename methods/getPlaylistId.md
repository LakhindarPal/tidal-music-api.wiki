# Method: getPlaylistId()

> **getPlaylistId**(`url`): `string`

Extracts the playlist ID from a Tidal playlist URL.

## Parameters

- **url**: `string`

The URL of the Tidal playlist.

## Returns

`string`

The playlist ID, or empty string if the URL does not match the expected format.

## Usage

```javascript
const { getPlaylistId } = require("tidal-music-api");

// example url
const url =
  "https://tidal.com/browse/playlist/9b4ae7bd-2774-4641-a0af-ad931ad3f250";

const id = getPlaylistId(url);

if (id) console.log(id);
else console.log("Invalid URL");
```
