# DatoCMS: Update Model

Updates an existing model in DatoCMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/update-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DatoCMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/update-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemTypeId": "string",
    "attributes": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datoCMS/actions/update-model/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemTypeId": "string",
      "attributes": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemTypeId` | string | yes | Model ID or API key. |
| `attributes` | object | yes | Model attributes payload. Example: `[object Object]`. |
| `attributes.name` | string | no |  |
| `attributes.apiKey` | string | no |  |
| `attributes.collectionAppeareance` | string | no |  |
| `attributes.collectionAppearance` | string | no |  |
| `attributes.singleton` | boolean | no |  |
| `attributes.allLocalesRequired` | boolean | no |  |
| `attributes.sortable` | boolean | no |  |
| `attributes.modularBlock` | boolean | no |  |
| `attributes.draftModeActive` | boolean | no |  |
| `attributes.draftSavingActive` | boolean | no |  |
| `attributes.tree` | boolean | no |  |
| `attributes.orderingDirection` | string | no |  |
| `attributes.orderingMeta` | string | no |  |
| `attributes.hasSingletonItem` | boolean | no |  |
| `attributes.hint` | string | no |  |
| `attributes.inverseRelationshipsEnabled` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native DatoCMS API, this operation is `PUT /item-types/:itemTypeId` (base URL `https://site-api.datocms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-model.md) for the provider-specific parameters and requirements.

