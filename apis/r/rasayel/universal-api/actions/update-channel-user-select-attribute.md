# Rasayel: Update Channel User Select Attribute

Updates a select attribute on a Rasayel channel user.

```
POST https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/update-channel-user-select-attribute/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rasayel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/update-channel-user-select-attribute/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rasayel/actions/update-channel-user-select-attribute/run', {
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
      "id": "string",
      "name": "Ava Chen",
      "selectLabel": "string",
      "selectValue": "string",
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
| `id` | string |  |
| `name` | string |  |
| `selectLabel` | string |  |
| `selectValue` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native Rasayel API, this operation is `POST /` (base URL `https://api.rasayel.io/api/graphql`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-channel-user-select-attribute.md) for the provider-specific parameters and requirements.

