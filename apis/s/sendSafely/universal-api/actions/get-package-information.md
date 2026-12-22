# SendSafely: Get Package Information



```
POST https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-package-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendSafely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-package-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendSafely/actions/get-package-information/run', {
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
      "approverList": [
        {}
      ],
      "contactGroups": [
        {}
      ],
      "directories": [
        {}
      ],
      "files": [
        {}
      ],
      "isArchived": true,
      "isVDR": true,
      "life": 1,
      "needsApproval": true,
      "packageCode": "string",
      "packageId": "string",
      "packageSender": "string",
      "packageTimestamp": "string",
      "passwordRequired": true,
      "recipients": [
        {}
      ],
      "response": "string",
      "rootDirectoryId": "string",
      "serverSecret": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approverList` | array<object> |  |
| `contactGroups` | array<object> |  |
| `directories` | array<object> |  |
| `files` | array<object> |  |
| `isArchived` | boolean |  |
| `isVDR` | boolean |  |
| `life` | number |  |
| `needsApproval` | boolean |  |
| `packageCode` | string |  |
| `packageId` | string |  |
| `packageSender` | string |  |
| `packageTimestamp` | string |  |
| `passwordRequired` | boolean |  |
| `recipients` | array<object> |  |
| `response` | string |  |
| `rootDirectoryId` | string |  |
| `serverSecret` | string |  |
| `state` | string |  |

## Native endpoint

Through the native SendSafely API, this operation is `GET /package/:packageId/` (base URL `https://app.sendsafely.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-package-information.md) for the provider-specific parameters and requirements.

