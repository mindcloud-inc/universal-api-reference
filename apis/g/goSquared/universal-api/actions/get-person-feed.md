# GoSquared: Get Person Feed

Retrieves a person's feed events from GoSquared.

```
POST https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-person-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoSquared `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-person-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/get-person-feed/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "personId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `personId` | string | yes | The unique identifier of the person whose feed should be retrieved. |
| `query` | string | no | The query term used to search through the person's event history. |
| `type` | string | no | Comma-delimited event types to include in the feed. Default: `event,sessionEvent`. |
| `from` | string | no | The start date-time for the feed query. |
| `to` | string | no | The end date-time for the feed query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "id": "string",
      "name": "Ava Chen",
      "timestamp": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Provider-specific event payload details. |
| `id` | string | GoSquared event identifier. |
| `name` | string | Display name for the feed event. |
| `timestamp` | string | Timestamp for the feed event. |
| `type` | string | Event type reported in the person's feed. |

## Native endpoint

Through the native GoSquared API, this operation is `GET people/v1/people/:personID/feed` (base URL `https://api.gosquared.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-person-feed.md) for the provider-specific parameters and requirements.

