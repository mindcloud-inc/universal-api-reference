# Stormboard: Get Storm Details

Retrieves Storm details from Stormboard.

```
POST https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/get-storm-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stormboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/get-storm-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stormId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/get-storm-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stormId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stormId` | number | yes | Storm ID from the Stormboard share dialog or related storm record. |
| `thumbnail` | string | no | Optional storm thumbnail value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": 1,
      "storm": {
        "admin": 1,
        "goals": "string",
        "ideastyle": "string",
        "key": "string",
        "legendpalette": "string",
        "readonly": 1,
        "status": "string",
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | number |  |
| `storm` | object |  |
| `storm.admin` | number |  |
| `storm.goals` | string |  |
| `storm.ideastyle` | string |  |
| `storm.key` | string |  |
| `storm.legendpalette` | string |  |
| `storm.readonly` | number |  |
| `storm.status` | string |  |
| `storm.title` | string |  |

## Native endpoint

Through the native Stormboard API, this operation is `GET /storms/:storm_id` (base URL `https://api.stormboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-storm-details.md) for the provider-specific parameters and requirements.

