# Sprinklr: List Custom Entity Fields

Retrieves custom entity fields from Sprinklr.

```
POST https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/list-custom-entity-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sprinklr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/list-custom-entity-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityDefinitionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/list-custom-entity-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityDefinitionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityDefinitionId` | string | yes |  |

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

Through the native Sprinklr API, this operation is `GET api/v2/custom-entity/fields/{entityDefinitionId}` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-entity-fields.md) for the provider-specific parameters and requirements.

