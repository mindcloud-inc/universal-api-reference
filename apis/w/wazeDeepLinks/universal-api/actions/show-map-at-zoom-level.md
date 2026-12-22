# Waze Deep Links: Show Map At Zoom Level

Generates a Waze map URL for a zoom level.

```
POST https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/show-map-at-zoom-level/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Waze Deep Links `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/show-map-at-zoom-level/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "z": "8"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/show-map-at-zoom-level/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "z": "8"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `z` | number | yes | Map magnification level from 6 to 8192. Example: `8`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string | Generated Waze deep link URL. |

## Native endpoint

Through the native Waze Deep Links API, this operation is `GET https://waze.com/ul` (base URL `https://waze.com/ul`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-map-at-zoom-level.md) for the provider-specific parameters and requirements.

