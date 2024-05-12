# Method: getAlbumInfo()

> **getAlbumInfo**(`albumId`, `countryCode`?): `Promise`\<`Album`\>

Retrieves album information from the Tidal API based on the provided album ID and country code.

## Parameters

- **albumId**: `number`

The ID of the album.

- **countryCode?**: `string`= `"US"`

The country code to use for retrieving the album information. Defaults to "US".

## Returns

`Promise`\<[Album](../models/Album)\>

A promise that resolves to an Album object containing the album information.

## Usage

```javascript
const { getAlbumInfo } = require("tidal-music-api");

// example album ID
const id = 230064409;

try {
  const info = await getAlbumInfo(id);
  console.log(info);
} catch (error) {
  console.error("Error:", error);
}
```
