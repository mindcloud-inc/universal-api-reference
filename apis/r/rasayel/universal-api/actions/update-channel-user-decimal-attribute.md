# Rasayel: Update Channel User Decimal Attribute

Updates a decimal attribute on a Rasayel channel user.

```
POST https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/update-channel-user-decimal-attribute/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rasayel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/update-channel-user-decimal-attribute/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/update-channel-user-decimal-attribute/run', {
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
      "attrType": "string",
      "decimalValue": 1,
      "id": "string",
      "name": "Ava Chen",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attrType` | string |  |
| `decimalValue` | number |  |
| `id` | string |  |
| `name` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Rasayel API, this operation is `POST /` (base URL `https://api.rasayel.io/api/graphql`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-channel-user-decimal-attribute.md) for the provider-specific parameters and requirements.

