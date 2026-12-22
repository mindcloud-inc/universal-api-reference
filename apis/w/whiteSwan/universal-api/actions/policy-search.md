# White Swan: Policy Search

Retrieves a White Swan policy search by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/policy-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a White Swan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/policy-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "policySearch": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whiteSwan/actions/policy-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "policySearch": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `policySearch` | string | yes | White Swan policy search ID returned by Submit Complete Plan Request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "death_benefit": 1,
      "error_message": "string",
      "goal": "string",
      "linked_plan_request": "https://example.com",
      "policies": {},
      "policies_view_url": "https://example.com",
      "policy_search_id": "string",
      "policy_type": "string",
      "premium_budget": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `death_benefit` | number |  |
| `error_message` | string |  |
| `goal` | string |  |
| `linked_plan_request` | string |  |
| `policies` | object |  |
| `policies_view_url` | string |  |
| `policy_search_id` | string |  |
| `policy_type` | string |  |
| `premium_budget` | number |  |
| `status` | string |  |

## Native endpoint

Through the native White Swan API, this operation is `POST /policy_search` (base URL `https://app.whiteswan.io/api/1.1/wf`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/policy-search.md) for the provider-specific parameters and requirements.

