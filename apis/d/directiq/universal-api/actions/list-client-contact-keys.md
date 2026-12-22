# DirectIQ: List Client Contact Keys

Retrieves client contact keys from DirectIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-client-contact-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-client-contact-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/list-client-contact-keys/run', {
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
      "clientKeys": [
        [
          {}
        ]
      ],
      "emailCount": 1,
      "firstNameCount": 1,
      "lastNameCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientKeys[]` | array<object> |  |
| `clientKeys[].dateFormat` | string |  |
| `clientKeys[].id` | number |  |
| `clientKeys[].isPublic` | boolean |  |
| `clientKeys[].name` | string |  |
| `clientKeys[].shortCode` | string |  |
| `clientKeys[].totalCount` | number |  |
| `clientKeys[].valueType` | number |  |
| `emailCount` | number |  |
| `firstNameCount` | number |  |
| `lastNameCount` | number |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /contacts/extradata/list` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-client-contact-keys.md) for the provider-specific parameters and requirements.

