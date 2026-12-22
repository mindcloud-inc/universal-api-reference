# Quantum Digital: List User Lists



```
POST https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-user-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantum Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-user-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantumDigital/actions/list-user-lists/run', {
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
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateUpdated": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "listCount": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | date | When the contact list was created. |
| `dateUpdated` | date | When the contact list was last updated. |
| `id` | number | Provider list identifier. |
| `listCount` | number | Number of contacts in the list. |
| `name` | string | Contact list name. |

## Native endpoint

Through the native Quantum Digital API, this operation is `GET /v1/userlists` (base URL `https://api.quantumdigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-lists.md) for the provider-specific parameters and requirements.

