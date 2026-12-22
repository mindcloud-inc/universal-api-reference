# Transport for London: Get Road Disruptions

Retrieves road disruptions for selected roads in Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/road-disruptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/road-disruptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/road-disruptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | string | yes | Comma-separated TfL road IDs, such as A1,A2. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "comments": "string",
      "corridorIds": [
        "string"
      ],
      "currentUpdate": "string",
      "currentUpdateDateTime": "2026-05-07T12:00:00.000Z",
      "endDateTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "location": "string",
      "severity": "string",
      "startDateTime": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "subCategory": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `comments` | string |  |
| `corridorIds` | array<string> |  |
| `currentUpdate` | string |  |
| `currentUpdateDateTime` | date |  |
| `endDateTime` | date |  |
| `id` | string |  |
| `location` | string |  |
| `severity` | string |  |
| `startDateTime` | date |  |
| `status` | string |  |
| `subCategory` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /Road/:ids/Disruption` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/road-disruptions.md) for the provider-specific parameters and requirements.

