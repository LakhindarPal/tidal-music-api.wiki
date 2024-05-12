# Method: getTrackInfo()

> **getTrackInfo**(`trackId`, `countryCode`?): `Promise`\<`Track`\>

Retrieves track information from the Tidal API based on the provided track ID and country code.

## Parameters

- **trackId**: `number`

The ID of the track.

- **countryCode?**: `string`= `"US"`

The country code to use for retrieving the track information. Defaults to "US".

## Returns

`Promise`\<[Track](../models/Track)\>

A promise that resolves to a Track object containing the track information.

## Usage

```javascript
const { getTrackInfo } = require("tidal-music-api");

// example track ID
const id = 188267445;

try {
  const info = await getTrackInfo(id);
  console.log(info);
} catch (error) {
  console.error("Error:", error);
}
```
