# Follow Up Boss: List Events

Retrieves events from Follow Up Boss.

```
POST https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Follow Up Boss `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/list-events/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "events": [
        [
          {}
        ]
      ],
      "metadata": {
        "collection": "string",
        "limit": 1,
        "next": {},
        "nextLink": {},
        "offset": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `events[]` | array<object> |  |
| `events[].additional[]` | array<string> |  |
| `events[].created` | string |  |
| `events[].description` | string |  |
| `events[].id` | number |  |
| `events[].message` | string |  |
| `events[].noteId` | object |  |
| `events[].occurred` | string |  |
| `events[].pageDuration` | number |  |
| `events[].pageTitle` | object |  |
| `events[].pageUrl` | object |  |
| `events[].personId` | number |  |
| `events[].property` | object |  |
| `events[].propertySearch` | object |  |
| `events[].source` | string |  |
| `events[].type` | string |  |
| `events[].updated` | string |  |
| `metadata` | object |  |
| `metadata.collection` | string |  |
| `metadata.limit` | number |  |
| `metadata.next` | object |  |
| `metadata.nextLink` | object |  |
| `metadata.offset` | number |  |
| `metadata.total` | number |  |

## Native endpoint

Through the native Follow Up Boss API, this operation is `GET events` (base URL `https://api.followupboss.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

