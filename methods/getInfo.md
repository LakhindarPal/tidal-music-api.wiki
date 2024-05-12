# Method: getInfo()

> **getInfo**(`url`): `Promise`\<`Track` \| `Artist` \| `Album` \| `Video` \| `Playlist` \| `Mix`\>

Retrieves information from the Tidal API based on the type of URL provided.

## Parameters

- **url**: `string`

The URL to extract information from.

## Returns

`Promise`\<[Track](Track) \| [Artist](Artist) \| [Album](Album) \| [Video](Video) \| [Playlist](Playlist) \| [Mix](Mix)\>

A promise that resolves to the information based on the URL type.

## Usage

```javascript
const { getInfo } = require("tidal-music-api");

// example tidal url
const url = "https://tidal.com/browse/video/319408964";

try {
  const info = await getInfo(url);
  console.log(info);
} catch (error) {
  console.error("Error:", error);
}
```
