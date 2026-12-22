# YepCode: Get processes

Retrieves a list of processes from YepCode.

```
POST https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-processes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YepCode `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-processes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yepCode/actions/get-processes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keywords` | string | no | Search keywords applied to process name or description. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "parametersSchema": {
        "description": "string",
        "title": "string",
        "type": "string"
      },
      "programmingLanguage": "string",
      "readme": "string",
      "settings": {
        "dependencies": {
          "autoDetect": true,
          "scopedToProcess": true
        },
        "formsConfig": {
          "enabled": true
        },
        "publicConfig": {
          "enabled": true
        }
      },
      "slug": "string",
      "sourceCode": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": "string",
      "webhook": {
        "enabled": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `parametersSchema.description` | string |  |
| `parametersSchema.title` | string |  |
| `parametersSchema.type` | string |  |
| `programmingLanguage` | string |  |
| `readme` | string |  |
| `settings.dependencies.autoDetect` | boolean |  |
| `settings.dependencies.scopedToProcess` | boolean |  |
| `settings.formsConfig.enabled` | boolean |  |
| `settings.publicConfig.enabled` | boolean |  |
| `slug` | string |  |
| `sourceCode` | string |  |
| `updatedAt` | date |  |
| `updatedBy` | string |  |
| `webhook.enabled` | boolean |  |

## Native endpoint

Through the native YepCode API, this operation is `GET /processes` (base URL `https://cloud.yepcode.io/api/{{credentials.team}}/rest`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-processes.md) for the provider-specific parameters and requirements.

