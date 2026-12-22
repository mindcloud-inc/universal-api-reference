# Shuffler: Run Category Action

Creates a category action run in Shuffler.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/run-category-action/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffler `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/run-category-action/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appName": "Ava Chen",
    "category": "string",
    "label": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/run-category-action/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appName": "Ava Chen",
      "category": "string",
      "label": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appName` | string | yes | App name. |
| `category` | string | yes | Category name. |
| `fields[]` | array | no | Field payload array. |
| `label` | string | yes | Action label. |
| `skipWorkflow` | boolean | no | Skip workflow execution. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |

## Native endpoint

Through the native Shuffler API, this operation is `POST /apps/categories/run` (base URL `https://shuffler.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-category-action.md) for the provider-specific parameters and requirements.

