# NetExplorer: Delete File



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/delete-file-by-file-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/delete-file-by-file-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/delete-file-by-file-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deletion": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isFile": true,
      "modification": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "nbFiles": 1,
      "nbFolders": 1,
      "owner": "string",
      "ownerId": "string",
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deletion` | date | Date de suppression du fichier. |
| `id` | number | Identifiant numérique unique de l'élément de la corbeille. |
| `isFile` | boolean | Indique s'il s'agit d'un fichier ou d'un dossier. |
| `modification` | date | Date de dernière modification du fichier avant suppression. |
| `name` | string | Nom de l'élément de la corbeille. |
| `nbFiles` | number | Nombre de fichiers présents dans le dossier. Ne s'applique pas aux fichiers |
| `nbFolders` | number | Nombre de sous-dossiers présents dans le dossier. Ne s'applique pas aux fichiers |
| `owner` | string | Nom complet de l'utilisateur propriétaire du fichier supprimé. |
| `ownerId` | string | Identifiant unique de l'utilisateur propriétaire du fichier supprimé. |
| `size` | number | Taille de l'élément de la corbeille. |

## Native endpoint

Through the native NetExplorer API, this operation is `DELETE /file/:fileId` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-file-by-file-id.md) for the provider-specific parameters and requirements.

