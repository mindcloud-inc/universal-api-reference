# DirectIQ: List Contact Keys

Retrieves contact keys from DirectIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-contact-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-contact-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-contact-keys/run', {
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
      "dateFormat": "string",
      "hidden": true,
      "id": 1,
      "keyName": "Ava Chen",
      "keyType": 1,
      "position": 1,
      "shortCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateFormat` | string |  |
| `hidden` | boolean |  |
| `id` | number |  |
| `keyName` | string |  |
| `keyType` | number |  |
| `position` | number |  |
| `shortCode` | string |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /contacts/extradata/listkeys` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-keys.md) for the provider-specific parameters and requirements.

