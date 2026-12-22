# Coda: Push Button

Pushes a button in a Coda table row.

```
POST https://connect.mindcloud.co/v2/universal/apps/coda/actions/push-button/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/push-button/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableIdOrName": "Ava Chen",
    "rowIdOrName": "Ava Chen",
    "columnIdOrName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coda/actions/push-button/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "tableIdOrName": "Ava Chen",
      "rowIdOrName": "Ava Chen",
      "columnIdOrName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | list | yes |  |
| `tableIdOrName` | list | yes |  |
| `rowIdOrName` | list | yes |  |
| `columnIdOrName` | list | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "columnId": "string",
      "requestId": "string",
      "rowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `columnId` | string |  |
| `requestId` | string |  |
| `rowId` | string |  |

## Native endpoint

Through the native Coda API, this operation is `POST /docs/:docId/tables/:tableIdOrName/rows/:rowIdOrName/buttons/:columnIdOrName` (base URL `https://coda.io/apis/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/push-button.md) for the provider-specific parameters and requirements.

