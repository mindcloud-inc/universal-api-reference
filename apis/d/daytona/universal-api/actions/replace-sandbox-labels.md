# Daytona: Replace Sandbox Labels

Replaces sandbox labels in Daytona.

```
POST https://connect.mindcloud.co/v2/universal/apps/daytona/actions/replace-sandbox-labels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Daytona `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/daytona/actions/replace-sandbox-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sandboxIdOrName": "Ava Chen",
    "labels": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/daytona/actions/replace-sandbox-labels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sandboxIdOrName": "Ava Chen",
      "labels": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sandboxIdOrName` | string | yes | ID or name of the sandbox. |
| `labels` | object | yes | Key-value pairs of labels. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "labels": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `labels` | object | Key-value pairs of labels. |

## Native endpoint

Through the native Daytona API, this operation is `PUT /sandbox/[:sandboxIdOrName]/labels` (base URL `https://app.daytona.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-sandbox-labels.md) for the provider-specific parameters and requirements.

