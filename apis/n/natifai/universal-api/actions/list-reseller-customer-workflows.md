# Natif.ai: List Reseller Customer Workflows

Retrieves workflows for a reseller customer in Natif.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-reseller-customer-workflows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Natif.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-reseller-customer-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-reseller-customer-workflows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | UUID of the customer. |
| `locale` | string | no | Locale/language to use for workflow labels. |
| `limit` | number | no | Maximum number of workflows to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessible_child_workflows": [
        "string"
      ],
      "any_child_deidentified": true,
      "beta": true,
      "category": "string",
      "character_set": "string",
      "customer_id": "string",
      "description": "string",
      "image": "string",
      "is_latest_architecture": true,
      "kind": "string",
      "last_training_date": "2026-05-07T12:00:00.000Z",
      "locked": true,
      "long_description": "string",
      "migration_due_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "num_of_deeper_descendant_workflows": 1,
      "num_of_inaccessible_child_workflows": 1,
      "parent_model_ahead": true,
      "parent_workflow_id": "string",
      "permissions": [
        "string"
      ],
      "preview": true,
      "retrievable_results": [
        "string"
      ],
      "shareable": true,
      "shared_tenant_count": 1,
      "tags": [
        {}
      ],
      "training_state": "string",
      "visibility": "string",
      "workflow_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessible_child_workflows` | array<string> |  |
| `any_child_deidentified` | boolean |  |
| `beta` | boolean |  |
| `category` | string |  |
| `character_set` | string |  |
| `customer_id` | string |  |
| `description` | string |  |
| `image` | string |  |
| `is_latest_architecture` | boolean |  |
| `kind` | string |  |
| `last_training_date` | date |  |
| `locked` | boolean |  |
| `long_description` | string |  |
| `migration_due_at` | date |  |
| `name` | string |  |
| `num_of_deeper_descendant_workflows` | number |  |
| `num_of_inaccessible_child_workflows` | number |  |
| `parent_model_ahead` | boolean |  |
| `parent_workflow_id` | string |  |
| `permissions` | array<string> |  |
| `preview` | boolean |  |
| `retrievable_results` | array<string> |  |
| `shareable` | boolean |  |
| `shared_tenant_count` | number |  |
| `tags` | array<object> |  |
| `training_state` | string |  |
| `visibility` | string |  |
| `workflow_id` | string |  |

## Native endpoint

Through the native Natif.ai API, this operation is `GET /reseller/customers/[:customerId]/workflows` (base URL `https://api.natif.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reseller-customer-workflows.md) for the provider-specific parameters and requirements.

