# Filestage: List Files in Section

Retrieves files from a Filestage section.

```
POST https://connect.mindcloud.co/v2/universal/apps/filestage/actions/list-files-in-section/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Filestage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filestage/actions/list-files-in-section/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sectionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filestage/actions/list-files-in-section/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sectionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sectionId` | string | yes | Section Id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "externalId": "string",
      "id": "string",
      "name": "Ava Chen",
      "projectId": "string",
      "reviewLink": "https://example.com",
      "sectionId": "string",
      "versions": [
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
| `created` | date |  |
| `externalId` | string |  |
| `id` | string |  |
| `name` | string |  |
| `projectId` | string |  |
| `reviewLink` | string |  |
| `sectionId` | string |  |
| `versions` | array<object> |  |

## Native endpoint

Through the native Filestage API, this operation is `GET /sections/{sectionId}/files` (base URL `https://api.filestage.io/ext/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-files-in-section.md) for the provider-specific parameters and requirements.

