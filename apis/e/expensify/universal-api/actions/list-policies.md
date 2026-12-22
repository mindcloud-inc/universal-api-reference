# Expensify: List Policies

Retrieves policies from Expensify.

```
POST https://connect.mindcloud.co/v2/universal/apps/expensify/actions/list-policies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expensify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expensify/actions/list-policies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expensify/actions/list-policies/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `adminOnly` | boolean | no | Whether to return only policies where the selected user is an admin. |
| `userEmail` | string | no | Optional user email to gather the policy list for when third-party domain access has been granted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approvalMode": "string",
      "created": "string",
      "id": "string",
      "name": "Ava Chen",
      "outputCurrency": "string",
      "owner": "string",
      "role": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approvalMode` | string | The approval mode configured for the workspace. |
| `created` | string | When the workspace was created in Expensify. |
| `id` | string | The Expensify policy identifier. |
| `name` | string | The display name of the workspace. |
| `outputCurrency` | string | The default currency for the workspace. |
| `owner` | string | The email address of the workspace owner. |
| `role` | string | The relationship of the selected user to the workspace. |
| `type` | string | The workspace policy type returned by Expensify. |

## Native endpoint

Through the native Expensify API, this operation is `POST ExpensifyIntegrations` (base URL `https://integrations.expensify.com/Integration-Server/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-policies.md) for the provider-specific parameters and requirements.

