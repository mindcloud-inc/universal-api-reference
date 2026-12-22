# Hiboutik: List Modifiers

Retrieves modifiers from Hiboutik.

```
POST https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-modifiers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hiboutik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-modifiers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-modifiers/run', {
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
      "modifierEnabled": 1,
      "modifierId": 1,
      "modifierName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `modifierEnabled` | number |  |
| `modifierId` | number |  |
| `modifierName` | string |  |

## Native endpoint

Through the native Hiboutik API, this operation is `GET /modifiers/` (base URL `https://mindcloudhiboutik20260402.hiboutik.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-modifiers.md) for the provider-specific parameters and requirements.

