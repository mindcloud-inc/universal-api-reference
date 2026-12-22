# Twenty: Update Object Metadata



```
POST https://connect.mindcloud.co/v2/universal/apps/twenty/actions/update-object-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twenty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twenty/actions/update-object-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twenty/actions/update-object-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "fields": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "icon": "string",
          "id": "string",
          "isActive": true,
          "isCustom": true,
          "isNullable": true,
          "isSystem": true,
          "label": "string",
          "name": "Ava Chen",
          "type": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ],
      "icon": "string",
      "id": "string",
      "imageIdentifierFieldMetadataId": "string",
      "isActive": true,
      "isCustom": true,
      "isSystem": true,
      "labelIdentifierFieldMetadataId": "string",
      "labelPlural": "string",
      "labelSingular": "string",
      "namePlural": "Ava Chen",
      "nameSingular": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `fields[].createdAt` | date |  |
| `fields[].description` | string |  |
| `fields[].icon` | string |  |
| `fields[].id` | string |  |
| `fields[].isActive` | boolean |  |
| `fields[].isCustom` | boolean |  |
| `fields[].isNullable` | boolean |  |
| `fields[].isSystem` | boolean |  |
| `fields[].label` | string |  |
| `fields[].name` | string |  |
| `fields[].type` | string |  |
| `fields[].updatedAt` | date |  |
| `icon` | string |  |
| `id` | string |  |
| `imageIdentifierFieldMetadataId` | string |  |
| `isActive` | boolean |  |
| `isCustom` | boolean |  |
| `isSystem` | boolean |  |
| `labelIdentifierFieldMetadataId` | string |  |
| `labelPlural` | string |  |
| `labelSingular` | string |  |
| `namePlural` | string |  |
| `nameSingular` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Twenty API, this operation is `PATCH /rest/metadata/objects/:id` (base URL `https://api.twenty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-object-metadata.md) for the provider-specific parameters and requirements.

