# ChartMogul: List Contacts

Retrieves contacts from ChartMogul.

```
POST https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChartMogul `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "customerExternalId": "string",
      "customerUuid": "string",
      "dataSourceUuid": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "lastSeen": "2026-05-07T12:00:00.000Z",
      "linkedIn": "https://example.com",
      "notes": "string",
      "phone": "string",
      "position": 1,
      "title": "string",
      "twitter": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerExternalId` | string |  |
| `customerUuid` | string |  |
| `dataSourceUuid` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `lastSeen` | date |  |
| `linkedIn` | string |  |
| `notes` | string |  |
| `phone` | string |  |
| `position` | number |  |
| `title` | string |  |
| `twitter` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native ChartMogul API, this operation is `GET /contacts` (base URL `https://api.chartmogul.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

