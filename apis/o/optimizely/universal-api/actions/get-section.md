# Optimizely: Get Section

Retrieves a section from an Optimizely experiment.

```
POST https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-section/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optimizely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-section/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "experimentId": "1",
    "sectionId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-section/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "experimentId": "1",
      "sectionId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `experimentId` | string | yes | The multivariate experiment id. Default: `1`. |
| `sectionId` | string | yes | The section id. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "description": "string",
      "experimentId": 1,
      "id": 1,
      "name": "Ava Chen",
      "projectId": 1,
      "variations": [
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
| `archived` | boolean |  |
| `description` | string |  |
| `experimentId` | number |  |
| `id` | number |  |
| `name` | string |  |
| `projectId` | number |  |
| `variations` | array<object> |  |

## Native endpoint

Through the native Optimizely API, this operation is `GET /experiments/{experimentId}/sections/{sectionId}` (base URL `https://api.optimizely.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-section.md) for the provider-specific parameters and requirements.

