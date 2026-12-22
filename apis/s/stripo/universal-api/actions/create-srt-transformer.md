# Stripo: Create SRT Transformer

Creates an SRT transformer in Stripo.

```
POST https://connect.mindcloud.co/v2/universal/apps/stripo/actions/create-srt-transformer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripo/actions/create-srt-transformer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "config": {},
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripo/actions/create-srt-transformer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "config": {},
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `config` | object | yes | Transformer configuration body. |
| `name` | string | yes | SRT rule name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {},
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config` | object | Saved SRT transformer configuration. |
| `name` | string | SRT transformer name. |

## Native endpoint

Through the native Stripo API, this operation is `POST /srt` (base URL `https://my.stripo.email/emailgeneration/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-srt-transformer.md) for the provider-specific parameters and requirements.

