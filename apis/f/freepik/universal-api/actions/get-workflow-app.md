# Freepik: Get Workflow App



```
POST https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-workflow-app/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freepik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-workflow-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "DXOpclpxKi"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-workflow-app/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "DXOpclpxKi"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Freepik workflow app identifier. Default: `DXOpclpxKi`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "community_name": "Ava Chen",
      "description": "string",
      "estimated_cost_credits": 1,
      "inputs": [
        {}
      ],
      "name": "Ava Chen",
      "sqid": "string",
      "thumbnail_url": "https://example.com",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `community_name` | string | Community publisher name. |
| `description` | string | Workflow app description. |
| `estimated_cost_credits` | number | Estimated cost in credits. |
| `inputs` | array<object> | Workflow app inputs. |
| `name` | string | Workflow app name. |
| `sqid` | string | Workflow app identifier. |
| `thumbnail_url` | string | Thumbnail URL. |
| `visibility` | string | Workflow app visibility. |

## Native endpoint

Through the native Freepik API, this operation is `GET /v1/ai/apps/{{app-id}}` (base URL `https://api.freepik.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workflow-app.md) for the provider-specific parameters and requirements.

