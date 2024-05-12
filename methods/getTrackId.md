# Method: getTrackId()

> **getTrackId**(`url`): `number`

Extracts the track ID from a Tidal track URL.

## Parameters

- **url**: `string`

The Tidal track URL from which to extract the ID.

## Returns

`number`

The extracted track ID, or NaN if the URL does not match the expected format.

## Usage

```javascript
const { getTrackId } = require("tidal-music-api");

// example url
const url = "https://tidal.com/browse/track/188267445";

const id = getTrackId(url);

if (id) console.log(id);
else console.log("Invalid URL");
```
