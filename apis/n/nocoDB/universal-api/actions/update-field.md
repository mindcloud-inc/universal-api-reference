# NocoDB: Update Field

Updates details for a field in NocoDB.

```
POST https://connect.mindcloud.co/v2/universal/apps/nocoDB/actions/update-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NocoDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nocoDB/actions/update-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "baseId": "string",
    "fieldId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nocoDB/actions/update-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "baseId": "string",
      "fieldId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `baseId` | string | yes | Base identifier. |
| `fieldId` | string | yes | Field identifier. |
| `title` | string | no | Title of the field. |
| `type` | string | no | Field data type. |
| `description` | string | no | Description of the field. |
| `unique` | boolean | no | Whether the field should enforce unique values. |
| `options` | object | no | Field-type-specific options. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "default_value": "string",
      "description": "string",
      "id": "string",
      "options": {},
      "title": "string",
      "type": "string",
      "unique": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `default_value` | string |  |
| `description` | string |  |
| `id` | string |  |
| `options` | object |  |
| `title` | string |  |
| `type` | string |  |
| `unique` | boolean |  |

## Native endpoint

Through the native NocoDB API, this operation is `PATCH /api/v3/meta/bases/:baseId/fields/:fieldId` (base URL `https://app.nocodb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-field.md) for the provider-specific parameters and requirements.

