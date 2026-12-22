# Host.io: Get Domain Web Metadata

Retrieves web metadata for a domain from Host.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-web-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Host.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-web-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "facebook.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-web-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "facebook.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain to retrieve homepage metadata for. Default: `facebook.com`. Example: `facebook.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "copyright": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "domain": "string",
      "encoding": "string",
      "ip": "string",
      "length": 1,
      "links": [
        "https://example.com"
      ],
      "rank": 1,
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `copyright` | string | Scraped copyright notice. |
| `date` | date | Date metadata was scraped. |
| `description` | string | HTML meta description. |
| `domain` | string | Domain name. |
| `encoding` | string | Detected page encoding. |
| `ip` | string | Scraped IP address. |
| `length` | number | HTML content length. |
| `links` | array<string> | Domains linked from the homepage. |
| `rank` | number | Host.io rank. |
| `title` | string | HTML title. |
| `url` | string | Homepage URL. |

## Native endpoint

Through the native Host.io API, this operation is `GET /web/:domain` (base URL `https://host.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-web-metadata.md) for the provider-specific parameters and requirements.

