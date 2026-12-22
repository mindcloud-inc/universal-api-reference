# Keap: List Emails



```
POST https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Keap `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-emails/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keap/actions/list-emails/run', {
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
      "contactId": "string",
      "id": "string",
      "originalProvider": "string",
      "sentDate": "2026-05-07T12:00:00.000Z",
      "sentFromAddress": "string",
      "sentTime": "2026-05-07T12:00:00.000Z",
      "sentToAddress": "string",
      "sentToBccAddresses": "string",
      "sentToCcAddresses": "string",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactId` | string |  |
| `id` | string |  |
| `originalProvider` | string |  |
| `sentDate` | date |  |
| `sentFromAddress` | string |  |
| `sentTime` | date |  |
| `sentToAddress` | string |  |
| `sentToBccAddresses` | string |  |
| `sentToCcAddresses` | string |  |
| `subject` | string |  |

## Native endpoint

Through the native Keap API, this operation is `GET /emails` (base URL `https://api.infusionsoft.com/crm/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-emails.md) for the provider-specific parameters and requirements.

