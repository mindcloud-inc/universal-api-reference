# Scale: Get Multiple Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-multiple-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-multiple-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-multiple-projects/run', {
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
| `createdAfter` | string | no | Only return projects created after this ISO 8601 timestamp. |
| `createdBefore` | string | no | Only return projects created before this ISO 8601 timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "projects": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `projects` | array<object> | Array of project objects. |

## Native endpoint

Through the native Scale API, this operation is `GET /v2/projects` (base URL `https://api.scale.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-multiple-projects.md) for the provider-specific parameters and requirements.

