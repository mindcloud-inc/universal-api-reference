# NetExplorer: Create Share



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/create-share/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/create-share/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/create-share/run', {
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
      "flags": 1,
      "id": 1,
      "key": "string",
      "roots": [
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
| `flags` | number | Masque numérique des droits appliqués au lien. Valeur numériqueDroit 1Téléchargement uniquement |
| `id` | number | Identifiant numérique unique du partage par lien. |
| `key` | string | Clé de téléchargement du partage par lien. |
| `roots` | array<object> | Liste d'objets Contenu de partage. |

## Native endpoint

Through the native NetExplorer API, this operation is `POST /share` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-share.md) for the provider-specific parameters and requirements.

