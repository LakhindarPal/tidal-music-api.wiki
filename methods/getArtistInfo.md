# Method: getArtistInfo()

> **getArtistInfo**(`artistId`, `countryCode`?): `Promise`\<`Artist`\>

Retrieves the information of an artist from the Tidal API based on the provided artist ID and country code.

## Parameters

- **artistId**: `number`

The ID of the artist.

- **countryCode?**: `string`= `"US"`

The country code to use for retrieving the artist information. Defaults to "US".

## Returns

`Promise`\<[Artist](../models/Artist)\>

A promise that resolves to an Artist object containing the artist information.

## Usage

```javascript
const { getArtistInfo } = require("tidal-music-api");

// example artist ID
const id = 3995478;

try {
  const info = await getArtistInfo(id);
  console.log(info);
} catch (error) {
  console.error("Error:", error);
}
```
