# Release0: Get Workspace

Retrieves a workspace from Release0.

```
POST https://connect.mindcloud.co/v2/universal/apps/release0/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Release0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/release0/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/release0/actions/get-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | The workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addons": [
        "string"
      ],
      "billingCycleStart": 1,
      "chatUsage": 1,
      "createdAt": "string",
      "extras": [
        "string"
      ],
      "icon": "string",
      "id": "string",
      "isPastDue": true,
      "isQuarantined": true,
      "isSuspended": true,
      "isVerified": true,
      "lastActivityAt": "string",
      "name": "Ava Chen",
      "paymentFailedAt": "string",
      "plan": "string",
      "redeemedCoupons": "string",
      "slug": "string",
      "stripeConnectId": "string",
      "stripeId": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addons` | array<string> |  |
| `billingCycleStart` | number |  |
| `chatUsage` | number |  |
| `createdAt` | string |  |
| `extras` | array<string> |  |
| `icon` | string |  |
| `id` | string |  |
| `isPastDue` | boolean |  |
| `isQuarantined` | boolean |  |
| `isSuspended` | boolean |  |
| `isVerified` | boolean |  |
| `lastActivityAt` | string |  |
| `name` | string |  |
| `paymentFailedAt` | string |  |
| `plan` | string |  |
| `redeemedCoupons` | string |  |
| `slug` | string |  |
| `stripeConnectId` | string |  |
| `stripeId` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Release0 API, this operation is `GET /v1/workspaces/:workspaceId` (base URL `https://release0.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

