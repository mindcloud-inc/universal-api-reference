# SIGNL4: List Subscription Teams

Retrieves teams for a subscription from SIGNL4.

```
POST https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-subscription-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SIGNL4 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-subscription-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriptionId": "sample-subscription-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sIGNL4/actions/list-subscription-teams/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriptionId": "sample-subscription-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriptionId` | string | yes | SIGNL4 subscription ID. Example: `sample-subscription-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "externalName": "Ava Chen",
      "id": "string",
      "imageLastModified": "2026-05-07T12:00:00.000Z",
      "imageWebLastModified": "2026-05-07T12:00:00.000Z",
      "memberIds": [
        "string"
      ],
      "name": "Ava Chen",
      "options": 1,
      "subscriptionId": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `externalName` | string |  |
| `id` | string |  |
| `imageLastModified` | date |  |
| `imageWebLastModified` | date |  |
| `memberIds` | array<string> |  |
| `name` | string |  |
| `options` | number |  |
| `subscriptionId` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native SIGNL4 API, this operation is `GET /v2/subscriptions/{subscriptionId}/teams` (base URL `https://connect.signl4.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscription-teams.md) for the provider-specific parameters and requirements.

