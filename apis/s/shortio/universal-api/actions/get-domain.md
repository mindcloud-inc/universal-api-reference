# Short.io: Get Domain

Retrieves domain details from Short.io by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Short.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shortio/actions/get-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "caseSensitive": true,
      "clientStorage": {},
      "cloaking": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "enableAI": true,
      "enableConversionTracking": true,
      "exportEnabled": true,
      "hasFavicon": true,
      "hideReferer": true,
      "hideVisitorIp": true,
      "hostname": "Ava Chen",
      "httpsLevel": "string",
      "httpsLinks": true,
      "id": 1,
      "incrementCounter": "string",
      "integrationAdroll": "string",
      "integrationFB": "string",
      "integrationGA": "string",
      "integrationGTM": "string",
      "ipExclusions": [
        "string"
      ],
      "linkType": "https://example.com",
      "qrScanTracking": true,
      "robots": "string",
      "segmentKey": "string",
      "sslCertExpirationDate": "2026-05-07T12:00:00.000Z",
      "sslCertInstalledSuccess": true,
      "state": "string",
      "teamId": 1,
      "unicodeHostname": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1,
      "userPlan": "string",
      "webhookURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `caseSensitive` | boolean |  |
| `clientStorage` | object |  |
| `cloaking` | boolean |  |
| `createdAt` | date |  |
| `enableAI` | boolean |  |
| `enableConversionTracking` | boolean |  |
| `exportEnabled` | boolean |  |
| `hasFavicon` | boolean |  |
| `hideReferer` | boolean |  |
| `hideVisitorIp` | boolean |  |
| `hostname` | string |  |
| `httpsLevel` | string |  |
| `httpsLinks` | boolean |  |
| `id` | number |  |
| `incrementCounter` | string |  |
| `integrationAdroll` | string |  |
| `integrationFB` | string |  |
| `integrationGA` | string |  |
| `integrationGTM` | string |  |
| `ipExclusions` | array<string> |  |
| `linkType` | string |  |
| `qrScanTracking` | boolean |  |
| `robots` | string |  |
| `segmentKey` | string |  |
| `sslCertExpirationDate` | date |  |
| `sslCertInstalledSuccess` | boolean |  |
| `state` | string |  |
| `teamId` | number |  |
| `unicodeHostname` | string |  |
| `updatedAt` | date |  |
| `userId` | number |  |
| `userPlan` | string |  |
| `webhookURL` | string |  |

## Native endpoint

Through the native Short.io API, this operation is `GET /domains/:domainId` (base URL `https://api.short.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain.md) for the provider-specific parameters and requirements.

