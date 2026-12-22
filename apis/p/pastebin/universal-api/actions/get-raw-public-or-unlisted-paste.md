# Pastebin: Get Raw Public Or Unlisted Paste

Retrieves raw content for a public or unlisted Pastebin paste.

```
POST https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/get-raw-public-or-unlisted-paste/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pastebin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/get-raw-public-or-unlisted-paste/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pasteKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/get-raw-public-or-unlisted-paste/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pasteKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pasteKey` | string | yes | The Pastebin key for the public or unlisted paste. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Raw text content of the public or unlisted Pastebin paste. |

## Native endpoint

Through the native Pastebin API, this operation is `GET https://pastebin.com/raw/:pasteKey` (base URL `https://pastebin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-raw-public-or-unlisted-paste.md) for the provider-specific parameters and requirements.

