# Sprinklr: Get Standard Entity Field

Retrieves a standard entity field from Sprinklr.

```
POST https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/get-standard-entity-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sprinklr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/get-standard-entity-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityType": "string",
    "fieldName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/get-standard-entity-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityType": "string",
      "fieldName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityType` | string | yes |  |
| `fieldName` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apiName": "Ava Chen",
      "entityDefinitionId": "string",
      "id": "string",
      "multivalued": true,
      "name": "Ava Chen",
      "picklistValues": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiName` | string |  |
| `entityDefinitionId` | string |  |
| `id` | string |  |
| `multivalued` | boolean |  |
| `name` | string |  |
| `picklistValues` | array |  |
| `type` | string |  |

## Native endpoint

Through the native Sprinklr API, this operation is `GET api/v2/standard-entity/field/{entityType}/{fieldName}` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-standard-entity-field.md) for the provider-specific parameters and requirements.

