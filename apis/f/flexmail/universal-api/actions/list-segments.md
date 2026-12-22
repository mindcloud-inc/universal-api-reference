# Flexmail: List Segments

Retrieves available contact segments from Flexmail.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/list-segments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flexmail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/list-segments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/list-segments/run', {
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
      "id": "string",
      "last_campaign_date": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "number_of_contacts": 1,
      "parent_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | The identifier of the segment. |
| `last_campaign_date` | date | The last campaign date for the segment when available. |
| `name` | string | The segment name. |
| `number_of_contacts` | number | The number of contacts in the segment. |
| `parent_id` | string | The parent segment identifier when present. |

## Native endpoint

Through the native Flexmail API, this operation is `GET /segments` (base URL `https://api.flexmail.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-segments.md) for the provider-specific parameters and requirements.

