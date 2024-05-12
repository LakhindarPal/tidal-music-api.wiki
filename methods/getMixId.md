# Method: getMixId()

> **getMixId**(`url`): `string`

Extracts the mix ID from a given URL.

## Parameters

- **url**: `string`

The URL from which to extract the mix ID.

## Returns

`string`

- The extracted mix ID, or empty string if the URL does not match the expected format.

## Usage

```javascript
const { getMixId } = require("tidal-music-api");

// example url
const url = "https://tidal.com/browse/mix/005a8e20de5f0e46511435eb8a7521";
const id = getMixId(url);

if (id) console.log(id);
else console.log("Invalid URL");
```
