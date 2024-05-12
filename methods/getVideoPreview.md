# Method: getVideoPreview()

> **getVideoPreview**(`videoId`): `Promise`\<`string`\>

Retrieves the URL of the preview video for the given video ID.

## Parameters

- **videoId**: `number`

The ID of the video.

## Returns

`Promise`\<`string`\>

A promise that resolves to the URL of the preview video.

## Usage

```javascript
const { getVideoPreview } = require("tidal-music-api");

// example video ID
const id = 319408964;

try {
  const preview = await getVideoPreview(id);
  console.log(preview);
} catch (error) {
  console.error("Error:", error);
}
```
