# Method: getInfo()

> **getInfo**(`url`): `Promise`\<`Track` \| `Artist` \| `Album` \| `Video` \| `Playlist` \| `Mix`\>

Retrieves information from the Tidal API based on the type of URL provided.

## Parameters

- **url**: `string`

The URL to extract information from.

## Returns

`Promise`\<[Track](../models/Track) \| [Artist](../models/Artist) \| [Album](../models/Album) \| [Video](../models/Video) \| [Playlist](../models/Playlist) \| [Mix](../models/Mix)\>

A promise that resolves to the information based on the URL type.

## Usage

```javascript
const { getInfo } = require("tidal-music-api");

// example media ID
const id = 230064409;

try {
  const info = await getInfo(id);
  console.log(info);
} catch (error) {
  console.error("Error:", error);
}
```
