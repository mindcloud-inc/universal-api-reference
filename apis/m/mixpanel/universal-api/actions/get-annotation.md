# Mixpanel: Get Annotation

Retrieves an annotation from Mixpanel.

```
POST https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/get-annotation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mixpanel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/get-annotation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "12345",
    "annotationId": "67890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/get-annotation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "12345",
      "annotationId": "67890"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Mixpanel project ID. Example: `12345`. |
| `annotationId` | number | yes | Annotation ID returned by Mixpanel. Example: `67890`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": {
        "date": "string",
        "description": "string",
        "id": 1,
        "projectId": 1,
        "tags": [
          [
            "string"
          ]
        ],
        "user": {
          "firstName": "Ava",
          "id": 1,
          "lastName": "Chen"
        }
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | object |  |
| `results.date` | string |  |
| `results.description` | string |  |
| `results.id` | number |  |
| `results.projectId` | number |  |
| `results.tags[]` | array<string> |  |
| `results.user` | object |  |
| `results.user.firstName` | string |  |
| `results.user.id` | number |  |
| `results.user.lastName` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Mixpanel API, this operation is `GET /app/projects/:projectId/annotations/:annotationId` (base URL `https://mixpanel.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-annotation.md) for the provider-specific parameters and requirements.

