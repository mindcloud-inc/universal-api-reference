# Favro: Get Widget

Retrieves a widget from Favro by widget ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/favro/actions/get-widget/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Favro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/favro/actions/get-widget/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "widgetCommonId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/favro/actions/get-widget/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "widgetCommonId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `widgetCommonId` | string | yes | The Favro widget common ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "collectionIds": [
        "string"
      ],
      "color": "string",
      "columns": [
        {}
      ],
      "editRole": "string",
      "name": "Ava Chen",
      "organizationId": "string",
      "ownerRole": "string",
      "type": "string",
      "widgetCommonId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `collectionIds` | array<string> |  |
| `color` | string |  |
| `columns` | array<object> |  |
| `editRole` | string |  |
| `name` | string |  |
| `organizationId` | string |  |
| `ownerRole` | string |  |
| `type` | string |  |
| `widgetCommonId` | string |  |

## Native endpoint

Through the native Favro API, this operation is `GET /widgets/:widgetCommonId` (base URL `https://favro.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-widget.md) for the provider-specific parameters and requirements.

