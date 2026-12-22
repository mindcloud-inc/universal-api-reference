# Affinda: Get list of all workspaces

Retrieves all accessible workspaces from Affinda.

```
POST https://connect.mindcloud.co/v2/universal/apps/affinda/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Affinda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/affinda/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organization": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/affinda/actions/list-workspaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organization": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Filter by name. |
| `organization` | string | yes | Filter by organization. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collections": [
        {}
      ],
      "confirmedDocsCount": 1,
      "documentSplitter": {},
      "documentTypes": [
        "string"
      ],
      "identifier": "string",
      "ingestEmail": "ava@example.com",
      "members": [
        {}
      ],
      "name": "Ava Chen",
      "organization": {},
      "rejectDuplicates": true,
      "rejectInvalidDocuments": true,
      "unvalidatedDocsCount": 1,
      "visibility": "string",
      "whitelistIngestAddresses": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collections` | array<object> |  |
| `confirmedDocsCount` | number |  |
| `documentSplitter` | object |  |
| `documentTypes` | array<string> |  |
| `identifier` | string |  |
| `ingestEmail` | string |  |
| `members` | array<object> |  |
| `name` | string |  |
| `organization` | object |  |
| `rejectDuplicates` | boolean |  |
| `rejectInvalidDocuments` | boolean |  |
| `unvalidatedDocsCount` | number |  |
| `visibility` | string |  |
| `whitelistIngestAddresses` | array<string> |  |

## Native endpoint

Through the native Affinda API, this operation is `GET /v3/workspaces` (base URL `https://api.us1.affinda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

