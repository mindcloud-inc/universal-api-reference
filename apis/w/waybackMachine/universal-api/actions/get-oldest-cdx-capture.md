# Wayback Machine: Get Oldest CDX Capture

Retrieves the oldest archived capture from the Wayback Machine CDX index.

```
POST https://connect.mindcloud.co/v2/universal/apps/waybackMachine/actions/get-oldest-cdx-capture/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wayback Machine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waybackMachine/actions/get-oldest-cdx-capture/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waybackMachine/actions/get-oldest-cdx-capture/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL to find the oldest public CDX capture for. Example: `example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capture": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capture` | array<array> | CDX JSON array containing the header row and oldest capture row. |

## Native endpoint

Through the native Wayback Machine API, this operation is `GET https://web.archive.org/cdx/search/cdx` (base URL `https://archive.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-oldest-cdx-capture.md) for the provider-specific parameters and requirements.

