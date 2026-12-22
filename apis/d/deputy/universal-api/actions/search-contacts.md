# Deputy: Search Contacts

Finds matching contact records in Deputy.

```
POST https://connect.mindcloud.co/v2/universal/apps/deputy/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deputy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deputy/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deputy/actions/search-contacts/run', {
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
      "_DPMetaData": {},
      "Created": "2026-05-07T12:00:00.000Z",
      "Email": "ava@example.com",
      "Email1": "ava@example.com",
      "Id": 1,
      "Mobile": "string",
      "Modified": "2026-05-07T12:00:00.000Z",
      "Phone1": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_DPMetaData` | object |  |
| `Created` | date |  |
| `Email` | string |  |
| `Email1` | string |  |
| `Id` | number |  |
| `Mobile` | string |  |
| `Modified` | date |  |
| `Phone1` | string |  |

## Native endpoint

Through the native Deputy API, this operation is `POST /api/v1/resource/Contact/QUERY` (base URL `https://{{credentials.endpoint}}.deputy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

