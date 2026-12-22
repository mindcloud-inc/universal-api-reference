# DoneDone: List Workflow Statuses

Retrieves workflow statuses from DoneDone.

```
POST https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/list-workflow-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DoneDone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/list-workflow-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "workflowId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/doneDone/actions/list-workflow-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "workflowId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | DoneDone account ID. |
| `workflowId` | number | yes | DoneDone workflow ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string | Workflow status color token. |
| `id` | number | Workflow status ID. |
| `name` | string | Workflow status name. |

## Native endpoint

Through the native DoneDone API, this operation is `GET /:account_id/workflows/:workflow_id/statuses` (base URL `https://2.donedone.com/public-api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workflow-statuses.md) for the provider-specific parameters and requirements.

