# Sprinklr: Get Standard Entity Definition

Retrieves a standard entity definition from Sprinklr.

```
POST https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/get-standard-entity-definition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sprinklr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/get-standard-entity-definition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sprinklr/actions/get-standard-entity-definition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityType": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": 1,
      "id": "string",
      "modifiedTime": 1,
      "name": "Ava Chen",
      "pluralName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | number |  |
| `id` | string |  |
| `modifiedTime` | number |  |
| `name` | string |  |
| `pluralName` | string |  |

## Native endpoint

Through the native Sprinklr API, this operation is `GET api/v2/standard-entity/definition/{entityType}` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-standard-entity-definition.md) for the provider-specific parameters and requirements.

