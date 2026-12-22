# Affinda: Get usage by workspace

Retrieves monthly credits usage for an Affinda workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-workspace-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Affinda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-workspace-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/affinda/actions/get-workspace-usage/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `end` | string | no | End date of the period to retrieve. Format: YYYY-MM |
| `identifier` | string | yes | Workspace's identifier |
| `start` | string | no | Start date of the period to retrieve. Format: YYYY-MM |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "month": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `month` | string |  |

## Native endpoint

Through the native Affinda API, this operation is `GET /v3/workspaces/:identifier/usage` (base URL `https://api.us1.affinda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace-usage.md) for the provider-specific parameters and requirements.

