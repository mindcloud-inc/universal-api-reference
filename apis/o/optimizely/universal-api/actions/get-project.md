# Optimizely: Get Project

Retrieves project details from the Optimizely API.

```
POST https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optimizely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "4844790198566912"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "4844790198566912"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The Optimizely project id. Default: `4844790198566912`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "confidenceThreshold": 1,
      "created": "string",
      "id": 1,
      "isClassic": true,
      "isFlagsEnabled": true,
      "lastModified": "string",
      "name": "Ava Chen",
      "platform": "string",
      "status": "string",
      "webSnippet": {
        "codeRevision": 1,
        "library": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `confidenceThreshold` | number |  |
| `created` | string |  |
| `id` | number |  |
| `isClassic` | boolean |  |
| `isFlagsEnabled` | boolean |  |
| `lastModified` | string |  |
| `name` | string |  |
| `platform` | string |  |
| `status` | string |  |
| `webSnippet.codeRevision` | number |  |
| `webSnippet.library` | string |  |

## Native endpoint

Through the native Optimizely API, this operation is `GET /projects/{projectId}` (base URL `https://api.optimizely.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

