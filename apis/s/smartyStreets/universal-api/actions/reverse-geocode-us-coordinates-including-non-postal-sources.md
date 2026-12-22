# Smarty-streets: Reverse Geocode US Coordinates Including Non Postal Sources

Finds nearby US addresses in Smarty-streets by coordinates, including non-postal sources.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/reverse-geocode-us-coordinates-including-non-postal-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smarty-streets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/reverse-geocode-us-coordinates-including-non-postal-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": "64.75214",
    "longitude": "-147.353"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartyStreets/actions/reverse-geocode-us-coordinates-including-non-postal-sources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latitude": "64.75214",
      "longitude": "-147.353"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `latitude` | number | yes | Latitude in decimal degrees. Default: `64.75214`. Example: `64.75214`. |
| `longitude` | number | yes | Longitude in decimal degrees. Default: `-147.353`. Example: `-147.353`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Smarty-streets API returns.

## Native endpoint

Through the native Smarty-streets API, this operation is `GET https://us-reverse-geo.api.smarty.com/lookup` (base URL `https://us-street.api.smarty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-geocode-us-coordinates-including-non-postal-sources.md) for the provider-specific parameters and requirements.

