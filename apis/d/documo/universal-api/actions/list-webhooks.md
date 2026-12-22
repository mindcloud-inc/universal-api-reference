# Documo: List Webhooks

Retrieves webhook endpoint records from Documo.

```
POST https://connect.mindcloud.co/v2/universal/apps/documo/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documo/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documo/actions/list-webhooks/run', {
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
| `accountId` | string | no | Account UUID to filter webhooks. |
| `numberId` | string | no | Fax number UUID to filter webhooks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "rows": [
        {
          "attachmentEnabled": true,
          "authType": "string",
          "createdAt": "2026-05-07T12:00:00.000Z",
          "enabled": true,
          "name": "Ava Chen",
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "url": "https://example.com",
          "uuid": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `rows[].attachmentEnabled` | boolean |  |
| `rows[].authType` | string |  |
| `rows[].createdAt` | date |  |
| `rows[].enabled` | boolean |  |
| `rows[].name` | string |  |
| `rows[].updatedAt` | date |  |
| `rows[].url` | string |  |
| `rows[].uuid` | string |  |

## Native endpoint

Through the native Documo API, this operation is `GET /webhooks` (base URL `https://api.documo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

