# Journy.io: List Account Properties



```
POST https://connect.mindcloud.co/v2/universal/apps/journyio/actions/list-account-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Journy.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/journyio/actions/list-account-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/journyio/actions/list-account-properties/run', {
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
      "group": {
        "id": "string",
        "name": "Ava Chen"
      },
      "isComputed": true,
      "label": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `group.id` | string | Property group identifier. |
| `group.name` | string | Property group name. |
| `isComputed` | boolean | Whether the property is computed by Journy.io. |
| `label` | string | Human-readable property label. |
| `name` | string | Property key. |

## Native endpoint

Through the native Journy.io API, this operation is `GET /properties/accounts` (base URL `https://api.journy.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-account-properties.md) for the provider-specific parameters and requirements.

