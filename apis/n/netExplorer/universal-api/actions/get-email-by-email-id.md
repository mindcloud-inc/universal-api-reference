# NetExplorer: Get Email By Email ID



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-email-by-email-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-email-by-email-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailId": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-email-by-email-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailId": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "from": "string",
      "id": 1,
      "lastSend": "2026-05-07T12:00:00.000Z",
      "object": "string",
      "owner": "string",
      "ownerId": "string",
      "to": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Contenu de l email. |
| `from` | string | Adresse email de l expéditeur. |
| `id` | number | Identifiant numérique unique de l email. |
| `lastSend` | date | Date du dernier envoi. |
| `object` | string | Objet de l email. |
| `owner` | string | Nom complet du propriétaire de l email. |
| `ownerId` | string | Identifiant du propriétaire. |
| `to` | string | Destinataires séparés par des virgules. |
| `type` | string | Type de l email. |

## Native endpoint

Through the native NetExplorer API, this operation is `GET /email/:emailId` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-by-email-id.md) for the provider-specific parameters and requirements.

