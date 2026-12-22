# Favro: Get All Columns

Retrieves columns from Favro.

```
POST https://connect.mindcloud.co/v2/universal/apps/favro/actions/get-all-columns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Favro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/favro/actions/get-all-columns/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/favro/actions/get-all-columns/run', {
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
| `widgetCommonId` | string | yes | The widget common ID whose columns should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cardCount": 1,
      "columnId": "string",
      "estimationSum": 1,
      "name": "Ava Chen",
      "organizationId": "string",
      "position": 1,
      "timeSum": 1,
      "widgetCommonId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cardCount` | number |  |
| `columnId` | string |  |
| `estimationSum` | number |  |
| `name` | string |  |
| `organizationId` | string |  |
| `position` | number |  |
| `timeSum` | number |  |
| `widgetCommonId` | string |  |

## Native endpoint

Through the native Favro API, this operation is `GET /columns` (base URL `https://favro.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-columns.md) for the provider-specific parameters and requirements.

