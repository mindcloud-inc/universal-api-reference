# KickFire: Get My API Data

Retrieves MyAPI custom account attributes from KickFire.

```
POST https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-my-api-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KickFire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-my-api-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyField": "twitter.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-my-api-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyField": "twitter.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyField` | string | yes | Lookup value accepted by the MyAPI endpoint. Example: `twitter.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | number |  |
| `status` | string |  |

## Native endpoint

Through the native KickFire API, this operation is `GET /my` (base URL `https://api.kickfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-api-data.md) for the provider-specific parameters and requirements.

