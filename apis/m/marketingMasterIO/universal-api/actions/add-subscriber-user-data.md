# Marketing Master IO: Add Subscriber User Data

Adds user data to a Messenger subscriber in Marketing Master IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/add-subscriber-user-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Marketing Master IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/add-subscriber-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriber_id": "string",
    "value": "string",
    "variable_key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/add-subscriber-user-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriber_id": "string",
      "value": "string",
      "variable_key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriber_id` | string | yes |  |
| `value` | string | yes | Value to store for the subscriber custom variable. |
| `variable_key` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | boolean |  |

## Native endpoint

Through the native Marketing Master IO API, this operation is `POST /v1/messenger/subscriber/:subscriber_id/user_data/:variable_key` (base URL `https://api.marketingmaster.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-subscriber-user-data.md) for the provider-specific parameters and requirements.

