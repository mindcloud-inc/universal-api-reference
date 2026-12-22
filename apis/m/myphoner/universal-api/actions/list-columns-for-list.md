# Myphoner: List Columns for List

Retrieves column information for a list in Myphoner.

```
POST https://connect.mindcloud.co/v2/universal/apps/myphoner/actions/list-columns-for-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Myphoner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myphoner/actions/list-columns-for-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myphoner/actions/list-columns-for-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | number | yes | The Myphoner list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "inputType": "string",
      "key": "string",
      "label": "string",
      "required": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `inputType` | string |  |
| `key` | string |  |
| `label` | string |  |
| `required` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Myphoner API, this operation is `GET /lists/:listId/columns` (base URL `https://{{credentials.subdomain}}.myphoner.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-columns-for-list.md) for the provider-specific parameters and requirements.

