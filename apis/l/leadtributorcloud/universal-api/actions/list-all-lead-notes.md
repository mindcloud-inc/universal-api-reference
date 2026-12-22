# leadtributor.cloud: List All Lead Notes

Retrieves notes for all leads in leadtributor.cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/list-all-lead-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a leadtributor.cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/list-all-lead-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/list-all-lead-notes/run', {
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
| `continuation` | string | no | Continuation token for the next page of notes. |
| `maxResults` | number | no | Maximum number of notes to return. Default: `100`. |
| `modifiedSince` | string | no | Filter notes by last modification time. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "intern": true,
      "leadId": "string",
      "modifiedAt": "string",
      "noteId": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Note creation timestamp. |
| `intern` | boolean | Whether the note is internal. |
| `leadId` | string | Lead ID that owns the note. |
| `modifiedAt` | string | Note modification timestamp. |
| `noteId` | string | Note ID. |
| `text` | string | Note text. |

## Native endpoint

Through the native leadtributor.cloud API, this operation is `GET /notes` (base URL `https://api.leadtributor.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-lead-notes.md) for the provider-specific parameters and requirements.

