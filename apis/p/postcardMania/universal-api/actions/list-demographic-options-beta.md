# PostcardMania: List Demographic Options (Beta)

Retrieves beta demographic options from PostcardMania.

```
POST https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/list-demographic-options-beta/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostcardMania `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/list-demographic-options-beta/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/list-demographic-options-beta/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listType` | string | no | Recipient list type key from Get List Types (BETA). Example: IRL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "key": "string",
      "label": "string",
      "values": [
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
| `key` | string | Provider key for the demographic option. |
| `label` | string | Human-readable label for the demographic option. |
| `values` | array<object> | Selectable values for the demographic option. |

## Native endpoint

Through the native PostcardMania API, this operation is `GET /list/demographics` (base URL `https://v3.pcmintegrations.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-demographic-options-beta.md) for the provider-specific parameters and requirements.

