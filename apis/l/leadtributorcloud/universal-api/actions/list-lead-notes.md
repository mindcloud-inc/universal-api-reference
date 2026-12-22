# leadtributor.cloud: List Lead Notes

Retrieves notes for a lead in leadtributor.cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/list-lead-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a leadtributor.cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/list-lead-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/list-lead-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadId` | string | yes | ID of the lead whose notes to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "intern": true,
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
| `modifiedAt` | string | Note modification timestamp. |
| `noteId` | string | Note ID. |
| `text` | string | Note text. |

## Native endpoint

Through the native leadtributor.cloud API, this operation is `GET /leads/:leadId/notes` (base URL `https://api.leadtributor.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lead-notes.md) for the provider-specific parameters and requirements.

