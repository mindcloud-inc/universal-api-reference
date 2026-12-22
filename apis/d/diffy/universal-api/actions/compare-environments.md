# Diffy: Compare Environments

Creates an environment comparison diff in Diffy.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffy/actions/compare-environments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffy/actions/compare-environments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "env1": "string",
    "env2": "string",
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffy/actions/compare-environments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "env1": "string",
      "env2": "string",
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
| `commitSha` | string | no | Git commit SHA for GitHub checks. |
| `env1` | string | yes | First environment to compare: prod, stage, dev, or baseline. |
| `env2` | string | yes | Second environment to compare: prod, stage, dev, or baseline. |
| `id` | number | yes | Project ID. |
| `name` | string | no | Custom diff name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | number | Created diff identifier. |

## Native endpoint

Through the native Diffy API, this operation is `POST /projects/:id/compare` (base URL `https://app.diffy.website/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-environments.md) for the provider-specific parameters and requirements.

