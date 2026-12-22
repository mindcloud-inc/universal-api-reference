# National Park Service: List Events

Retrieves events from National Park Service.

```
POST https://connect.mindcloud.co/v2/universal/apps/nationalParkService/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a National Park Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalParkService/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nationalParkService/actions/list-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateEnd` | string | no | End date in yyyy-mm-dd format. |
| `dateStart` | string | no | Start date in yyyy-mm-dd format. |
| `pageNumber` | string | no | Event results page number. NPS defaults to 1. |
| `pageSize` | string | no | Number of events per page. NPS defaults to 10. |
| `parkCode` | string | no | Comma-delimited NPS park codes. |
| `q` | string | no | Search term. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "errors": [
        {}
      ],
      "pagenumber": "string",
      "pagesize": "string",
      "total": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `errors` | array<object> |  |
| `pagenumber` | string |  |
| `pagesize` | string |  |
| `total` | string |  |

## Native endpoint

Through the native National Park Service API, this operation is `GET /events` (base URL `https://developer.nps.gov/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

