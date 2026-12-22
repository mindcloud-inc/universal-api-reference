# Ugosign: Get Organization

Retrieves an organization summary from Ugosign.

```
POST https://connect.mindcloud.co/v2/universal/apps/ugosign/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ugosign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ugosign/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ugosign/actions/get-organization/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "extraStorageGb": 1,
      "id": "string",
      "identityTokens": 1,
      "locale": "string",
      "overrunProtection": true,
      "slug": "string",
      "smsTokens": 1,
      "taxPercentage": "string",
      "title": "string",
      "trialEndsAt": "2026-05-07T12:00:00.000Z",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `createdAt` | date |  |
| `extraStorageGb` | number |  |
| `id` | string |  |
| `identityTokens` | number |  |
| `locale` | string |  |
| `overrunProtection` | boolean |  |
| `slug` | string |  |
| `smsTokens` | number |  |
| `taxPercentage` | string |  |
| `title` | string |  |
| `trialEndsAt` | date |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Ugosign API, this operation is `GET /v1/organization` (base URL `https://app.ugosign.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

