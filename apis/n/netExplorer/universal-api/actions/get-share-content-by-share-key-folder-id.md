# NetExplorer: Get Share Content



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-share-content-by-share-key-folder-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-share-content-by-share-key-folder-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shareKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-share-content-by-share-key-folder-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shareKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shareKey` | string | yes |  |
| `folderId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entityType": 1,
      "guid": "string",
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entityType` | number | Type d'entité ValeurType associé 0Dossier |
| `guid` | string | Le guid du fichier (Si l'entité est un fichier) |
| `id` | number | L'identifiant unique de l'entité |

## Native endpoint

Through the native NetExplorer API, this operation is `GET /share/content/:shareKey/[:folderId]` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-share-content-by-share-key-folder-id.md) for the provider-specific parameters and requirements.

