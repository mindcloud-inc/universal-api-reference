# Trint: Delete Translation

Deletes an existing translation from Trint.

```
POST https://connect.mindcloud.co/v2/universal/apps/trint/actions/delete-translation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/delete-translation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trint/actions/delete-translation/run', {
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
| `transcriptId` | string | no | Trint transcript identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "source": {},
      "translations": [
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
| `source` | object | Source transcript translation reference after deletion. |
| `translations` | array<object> | Remaining translated transcript references linked to the source file. |

## Native endpoint

Through the native Trint API, this operation is `DELETE https://translation.api.trint.com/` (base URL `https://api.trint.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-translation.md) for the provider-specific parameters and requirements.

