# jo4.io: Verify Domain



```
POST https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/verify-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a jo4.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/verify-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jo4io/actions/verify-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cnameTarget": "Ava Chen",
      "createdTime": 1,
      "dnsTxtRecordName": "Ava Chen",
      "dnsTxtRecordValue": "string",
      "domain": "string",
      "hostnameStatus": "Ava Chen",
      "id": 1,
      "modifiedTime": 1,
      "ready": true,
      "slug": "string",
      "sslProvisionedAt": 1,
      "sslStatus": "string",
      "sslTxtName": "Ava Chen",
      "sslTxtValue": "string",
      "userId": 1,
      "verified": true,
      "verifiedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cnameTarget` | string |  |
| `createdTime` | number |  |
| `dnsTxtRecordName` | string |  |
| `dnsTxtRecordValue` | string |  |
| `domain` | string |  |
| `hostnameStatus` | string |  |
| `id` | number |  |
| `modifiedTime` | number |  |
| `ready` | boolean |  |
| `slug` | string |  |
| `sslProvisionedAt` | number |  |
| `sslStatus` | string |  |
| `sslTxtName` | string |  |
| `sslTxtValue` | string |  |
| `userId` | number |  |
| `verified` | boolean |  |
| `verifiedAt` | number |  |

## Native endpoint

Through the native jo4.io API, this operation is `POST /protected/domains/:id/verify` (base URL `https://jo4-api.jo4.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-domain.md) for the provider-specific parameters and requirements.

