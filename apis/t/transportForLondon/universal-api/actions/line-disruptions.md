# Transport for London: Get Line Disruptions

Retrieves disruptions for selected lines in Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/line-disruptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/line-disruptions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/line-disruptions/run', {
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
| `ids` | string | yes | Comma-separated TfL line IDs, such as victoria,circle. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "lastUpdate": "2026-05-07T12:00:00.000Z",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `created` | date |  |
| `description` | string |  |
| `lastUpdate` | date |  |
| `type` | string |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /Line/:ids/Disruption` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/line-disruptions.md) for the provider-specific parameters and requirements.

