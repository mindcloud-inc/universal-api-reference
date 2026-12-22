# Ritekit: Get Company Logo

Retrieves a company logo from Ritekit.

```
POST https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/get-company-logo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ritekit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/get-company-logo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/get-company-logo/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Company domain to fetch a logo for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brandColors": [
        "string"
      ],
      "code": 1,
      "domain": "string",
      "isGenerated": true,
      "message": "string",
      "originalLogo": {},
      "permanentUrl": "https://example.com",
      "result": true,
      "squareLogo": {},
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brandColors` | array<string> |  |
| `code` | number |  |
| `domain` | string |  |
| `isGenerated` | boolean |  |
| `message` | string |  |
| `originalLogo` | object |  |
| `permanentUrl` | string |  |
| `result` | boolean |  |
| `squareLogo` | object |  |
| `url` | string |  |

## Native endpoint

Through the native Ritekit API, this operation is `GET /v2/company-insights/logo` (base URL `https://api.ritekit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-logo.md) for the provider-specific parameters and requirements.

