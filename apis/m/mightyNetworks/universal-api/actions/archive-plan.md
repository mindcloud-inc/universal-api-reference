# Mighty Networks: Archive Plan

Archives a plan in Mighty Networks, canceling subscriptions and revoking access.

```
POST https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/archive-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mighty Networks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/archive-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "networkId": "{{credentials.networkId}}",
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/archive-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "networkId": "{{credentials.networkId}}",
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `networkId` | string | yes | The Mighty Networks network ID. Default: `{{credentials.networkId}}`. |
| `id` | number | yes | The ID of the plan to archive. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |

## Native endpoint

Through the native Mighty Networks API, this operation is `DELETE /networks/:network_id/plans/:id/` (base URL `https://api.mn.co/admin/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/archive-plan.md) for the provider-specific parameters and requirements.

