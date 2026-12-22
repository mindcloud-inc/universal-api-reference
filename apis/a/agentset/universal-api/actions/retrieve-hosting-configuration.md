# Agentset: Retrieve Hosting Configuration

Retrieves hosting configuration from Agentset.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-hosting-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agentset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-hosting-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "namespaceId": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-hosting-configuration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "namespaceId": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `namespaceId` | string | yes | The Agentset namespace ID, prefixed with ns_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "allowedEmailDomains": [
          "ava@example.com"
        ],
        "allowedEmails": [
          "ava@example.com"
        ],
        "citationMetadataPath": "string",
        "createdAt": "string",
        "exampleQuestions": [
          "string"
        ],
        "exampleSearchQueries": [
          "string"
        ],
        "llmConfig": {},
        "logo": "string",
        "namespaceId": "Ava Chen",
        "ogDescription": "string",
        "ogImage": "string",
        "ogTitle": "string",
        "protected": true,
        "rerankConfig": {},
        "searchEnabled": true,
        "slug": "string",
        "systemPrompt": "string",
        "title": "string",
        "topK": 1,
        "updatedAt": "string",
        "welcomeMessage": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.allowedEmailDomains` | array<string> |  |
| `data.allowedEmails` | array<string> |  |
| `data.citationMetadataPath` | string |  |
| `data.createdAt` | string |  |
| `data.exampleQuestions` | array<string> |  |
| `data.exampleSearchQueries` | array<string> |  |
| `data.llmConfig` | object |  |
| `data.logo` | string |  |
| `data.namespaceId` | string |  |
| `data.ogDescription` | string |  |
| `data.ogImage` | string |  |
| `data.ogTitle` | string |  |
| `data.protected` | boolean |  |
| `data.rerankConfig` | object |  |
| `data.searchEnabled` | boolean |  |
| `data.slug` | string |  |
| `data.systemPrompt` | string |  |
| `data.title` | string |  |
| `data.topK` | number |  |
| `data.updatedAt` | string |  |
| `data.welcomeMessage` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Agentset API, this operation is `GET /v1/namespace/:namespaceId/hosting` (base URL `https://api.agentset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-hosting-configuration.md) for the provider-specific parameters and requirements.

