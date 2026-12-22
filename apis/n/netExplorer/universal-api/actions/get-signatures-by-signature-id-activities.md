# NetExplorer: Get Activity



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-signatures-by-signature-id-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-signatures-by-signature-id-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "signatureId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-signatures-by-signature-id-activities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "signatureId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `signatureId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "date": "string",
      "from": 1,
      "id": 1,
      "signatureId": 1,
      "to": 1,
      "toUser": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string | Type d activité. |
| `date` | string | Date de l activité. |
| `from` | number | Identifiant source. |
| `id` | number | Identifiant de l activité. |
| `signatureId` | number | Identifiant de la signature. |
| `to` | number | Identifiant destination. |
| `toUser` | string | Utilisateur ciblé. |

## Native endpoint

Through the native NetExplorer API, this operation is `GET /signatures/:signatureId/activities` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-signatures-by-signature-id-activities.md) for the provider-specific parameters and requirements.

