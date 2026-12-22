# Responsr: Get Language



```
POST https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-language/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Responsr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-language/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-language/run', {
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
| `id` | string | no | Responsr language ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cultureName": "Ava Chen",
      "displayName": "Ava Chen",
      "id": 1,
      "nativeName": "Ava Chen",
      "twoLetterCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cultureName` | string |  |
| `displayName` | string |  |
| `id` | number |  |
| `nativeName` | string |  |
| `twoLetterCode` | string |  |

## Native endpoint

Through the native Responsr API, this operation is `GET /api/v1.0/languages/:id` (base URL `https://app.responsr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-language.md) for the provider-specific parameters and requirements.

