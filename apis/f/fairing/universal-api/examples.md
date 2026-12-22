# Fairing Universal API Examples

These examples use the MindCloud API key and Fairing connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Questions

Retrieves questions from Fairing.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fairing/actions/list-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fairing/actions/list-questions/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "allowOther": true,
      "customerType": "string",
      "frequencyType": "string",
      "id": 1,
      "insertedAt": "2026-05-07T12:00:00.000Z",
      "otherPlaceholder": "string",
      "prompt": "string",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "randomizeResponses": true,
      "responses": [
        {}
      ],
      "submitText": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [List Questions action reference](actions/list-questions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fairing/latest/actions/list-questions).
