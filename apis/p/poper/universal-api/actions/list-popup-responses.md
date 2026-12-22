# Poper: List Popup Responses

Retrieves responses for a specific Poper popup.

```
POST https://connect.mindcloud.co/v2/universal/apps/poper/actions/list-popup-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Poper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poper/actions/list-popup-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "popup_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poper/actions/list-popup-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "popup_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `popup_id` | string | yes | The popup identifier whose responses you want to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "responses": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `responses` | array<object> | Array of popup response records for the selected popup. |

## Native endpoint

Through the native Poper API, this operation is `POST /popup/responses` (base URL `https://api.poper.ai/general/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-popup-responses.md) for the provider-specific parameters and requirements.

