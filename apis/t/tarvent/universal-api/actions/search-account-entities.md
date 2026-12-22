# Tarvent: Search Account Entities

Finds account entities in Tarvent by search text.

```
POST https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/search-account-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tarvent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/search-account-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.searchValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/search-account-entities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.searchValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.searchValue` | string | yes | The text to search across account entities. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entityId": "string",
      "entityName": "Ava Chen",
      "entityType": "string",
      "entityTypeName": "Ava Chen",
      "modifiedUtc": "2026-05-07T12:00:00.000Z",
      "parentEntityId": "string",
      "parentEntityName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entityId` | string |  |
| `entityName` | string |  |
| `entityType` | string |  |
| `entityTypeName` | string |  |
| `modifiedUtc` | date |  |
| `parentEntityId` | string |  |
| `parentEntityName` | string |  |

## Native endpoint

Through the native Tarvent API, this operation is `POST /graphql` (base URL `https://api.tarvent.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-account-entities.md) for the provider-specific parameters and requirements.

