# NetExplorer: Get Log By Log ID



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-log-by-log-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-log-by-log-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "logId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-log-by-log-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "logId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `logId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "ip": "string",
      "message": "string",
      "object": "string",
      "objectId": "string",
      "objectType": "string",
      "statut": "string",
      "type": "string",
      "user": "string",
      "userAgent": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | Date à laquelle l'évènement s'est produit. |
| `id` | number | Identifiant numérique unique de l'entrée des journaux. |
| `ip` | string | Adresse IP de connexion de l'utilisateur. |
| `message` | string | Informations complétaires spécifiques à l'évènement. |
| `object` | string | Nom représentatif de l'objet affecté. |
| `objectId` | string | Identifiant unique de l'élément affecté par la requête. |
| `objectType` | string | Type de l'objet affecté par la requête. |
| `statut` | string | Indique si l'évènement est un succès (ADMLLOG_OK) ou un échec (ADMLLOG_ERROR). |
| `type` | string | Type d'évènement enregistré. |
| `user` | string | Nom complet de l'utilisateur. |
| `userAgent` | string | Chaine d'identification du navigateur internet ou de l'outil utilisé pour la connexion. |
| `userId` | string | Identifiant unique de l'utilisateur à l'origine de l'action. Toute action de la part d'un utilisateur non connecté sera affichée comme provenant du compte Invité. |

## Native endpoint

Through the native NetExplorer API, this operation is `GET /log/:logId` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-log-by-log-id.md) for the provider-specific parameters and requirements.

