# HappyFox: List Contact Groups

Retrieves contact groups from HappyFox.

```
POST https://connect.mindcloud.co/v2/universal/apps/happyFox/actions/list-contact-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HappyFox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyFox/actions/list-contact-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happyFox/actions/list-contact-groups/run', {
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
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "taggedDomains": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Contact group description. |
| `id` | number | HappyFox contact group ID. |
| `name` | string | Contact group display name. |
| `taggedDomains` | string | Comma-delimited domains auto-associated with the group. |

## Native endpoint

Through the native HappyFox API, this operation is `GET /contact_groups/` (base URL `https://{{credentials.accountDomain}}/api/1.1/json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-groups.md) for the provider-specific parameters and requirements.

