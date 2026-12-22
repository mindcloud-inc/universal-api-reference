# Nautical: List Email Templates

Retrieves a list of email templates from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-email-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-email-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-email-templates/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "emailTemplates": {
          "edges": [
            {
              "node": {
                "createdAt": "ava@example.com",
                "id": "ava@example.com",
                "senderEmailAddress": "ava@example.com",
                "subject": "ava@example.com",
                "title": "ava@example.com"
              }
            }
          ],
          "pageInfo": {
            "endCursor": "ava@example.com",
            "hasNextPage": true
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.emailTemplates.edges[].node.createdAt` | string |  |
| `data.emailTemplates.edges[].node.id` | string |  |
| `data.emailTemplates.edges[].node.senderEmailAddress` | string |  |
| `data.emailTemplates.edges[].node.subject` | string |  |
| `data.emailTemplates.edges[].node.title` | string |  |
| `data.emailTemplates.pageInfo.endCursor` | string |  |
| `data.emailTemplates.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-email-templates.md) for the provider-specific parameters and requirements.

