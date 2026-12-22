# EasyBroker: Retrieve Location

Retrieves location details from EasyBroker.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/retrieve-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyBroker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/retrieve-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/retrieve-location/run', {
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
      "fullName": "Ava Chen",
      "localities": [
        {
          "fullName": "Ava Chen",
          "name": "Ava Chen",
          "type": "string"
        }
      ],
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fullName` | string |  |
| `localities[].fullName` | string |  |
| `localities[].name` | string |  |
| `localities[].type` | string |  |
| `name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native EasyBroker API, this operation is `GET /locations` (base URL `https://api.easybroker.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-location.md) for the provider-specific parameters and requirements.

