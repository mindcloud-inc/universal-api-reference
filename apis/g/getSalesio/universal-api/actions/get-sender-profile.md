# GetSales.io: Get Sender Profile



```
POST https://connect.mindcloud.co/v2/universal/apps/getSalesio/actions/get-sender-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GetSales.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getSalesio/actions/get-sender-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "senderProfileUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/getSalesio/actions/get-sender-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "senderProfileUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `senderProfileUuid` | string | yes | UUID of the sender profile to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignee_user_id": 1,
      "first_name": "Ava",
      "label": "string",
      "last_name": "Chen",
      "status": "string",
      "team_id": 1,
      "user_id": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignee_user_id` | number |  |
| `first_name` | string |  |
| `label` | string |  |
| `last_name` | string |  |
| `status` | string |  |
| `team_id` | number |  |
| `user_id` | number |  |
| `uuid` | string |  |

## Native endpoint

Through the native GetSales.io API, this operation is `GET /flows/api/sender-profiles/{senderProfileUuid}` (base URL `https://amazing.getsales.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sender-profile.md) for the provider-specific parameters and requirements.

