# EHS Insight: List Entity Items



```
POST https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/list-entity-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EHS Insight `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/list-entity-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityName": "Asset"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ehsInsight/actions/list-entity-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityName": "Asset"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityName` | string | yes | Default: `Asset`. |
| `queryParameters[]` | array<object> | no | Optional query parameters. Add one Field/Value row per query parameter. The Field dropdown suggests documented names; custom field names are also accepted. |
| `queryParameters[].field` | list<string> | no | Select a documented query parameter or supply a custom field name. One of: `ChangeTokenAfter`, `ChangeTokenBefore`, `CreatedAfter`, `CreatedBefore`, `Fields`, `UpdatedAfter`, `UpdatedBefore`. |
| `queryParameters[].value` | string | no | Value for the selected query parameter. Use UTC date/time text for date parameters and comma-separated names for Fields. Example: `2016-01-01T00:00:00`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rowUID": "string",
      "createdDtm": "string",
      "updatedDtm": "string",
      "changeToken": "string",
      "title": "string",
      "acquiredDate": "string",
      "businessEntity": "string",
      "isEnabled": 1,
      "assetPhoto": "string",
      "number": "string",
      "type": "string",
      "make": "string",
      "model": "string",
      "year": 1,
      "color": "string",
      "serial": "string",
      "state": "string",
      "plate": "string",
      "marketValue": 1,
      "comments": "string",
      "entityName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rowUID` | string |  |
| `createdDtm` | string |  |
| `updatedDtm` | string |  |
| `changeToken` | string |  |
| `title` | string |  |
| `acquiredDate` | string |  |
| `businessEntity` | string |  |
| `isEnabled` | number |  |
| `assetPhoto` | string |  |
| `number` | string |  |
| `type` | string |  |
| `make` | string |  |
| `model` | string |  |
| `year` | number |  |
| `color` | string |  |
| `serial` | string |  |
| `state` | string |  |
| `plate` | string |  |
| `marketValue` | number |  |
| `comments` | string |  |
| `entityName` | string |  |

## Native endpoint

Through the native EHS Insight API, this operation is `GET /v6/entity/:entityName/list` (base URL `https://{{credentials.companyName}}.ehsinsight.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-entity-items.md) for the provider-specific parameters and requirements.

