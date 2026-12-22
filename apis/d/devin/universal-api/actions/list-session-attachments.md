# Devin: List Session Attachments

Retrieves session attachments from a Devin session.

```
POST https://connect.mindcloud.co/v2/universal/apps/devin/actions/list-session-attachments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Devin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devin/actions/list-session-attachments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "devinId": "string",
    "orgId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/devin/actions/list-session-attachments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "devinId": "string",
      "orgId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `devinId` | string | yes | Session ID prefixed with devin-. |
| `orgId` | string | yes | Devin organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end_cursor": "string",
      "has_next_page": true,
      "items": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end_cursor` | string | Cursor for the next page. |
| `has_next_page` | boolean | Whether more results are available. |
| `items` | array<object> | Session attachments returned by Devin. |
| `total` | number | Total count when returned by Devin. |

## Native endpoint

Through the native Devin API, this operation is `GET /v3/organizations/:org_id/sessions/:devin_id/attachments` (base URL `https://api.devin.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-session-attachments.md) for the provider-specific parameters and requirements.

