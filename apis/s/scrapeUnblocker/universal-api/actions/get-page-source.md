# ScrapeUnblocker: Get Page Source

Retrieves page source from ScrapeUnblocker.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeUnblocker/actions/get-page-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapeUnblocker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeUnblocker/actions/get-page-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeUnblocker/actions/get-page-source/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | The webpage URL to fetch. Example: `https://example.com`. |
| `proxyCountry` | string | no | Optional proxy country code. One of: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | UTF-8 HTML bytes returned for the requested page. |
| `type` | string | Buffer wrapper type returned by the current RapidAPI runtime. |

## Native endpoint

Through the native ScrapeUnblocker API, this operation is `POST /getPageSource` (base URL `https://scrapeunblocker.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-source.md) for the provider-specific parameters and requirements.

