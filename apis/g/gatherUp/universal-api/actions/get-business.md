# GatherUp: Get Business

Retrieves detailed business information from GatherUp.

```
POST https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/get-business/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GatherUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/get-business/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/get-business/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessId` | number | yes | Business id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "added": "string",
      "city": "string",
      "communicationMethod": "string",
      "communicationSendEmail": "ava@example.com",
      "country": "string",
      "customersNotSent": "string",
      "customField": "string",
      "emailImage": "ava@example.com",
      "emailLogo": "ava@example.com",
      "errorCode": 1,
      "errorMessage": "string",
      "extraField": "string",
      "feedbackBanner": "string",
      "feedbacksReceived": "string",
      "id": 1,
      "name": "Ava Chen",
      "nps": "string",
      "organisationType": "string",
      "package": "string",
      "phone": "string",
      "shortFeedbackUrl": "https://example.com",
      "state": "string",
      "streetAddress": "string",
      "timezone": "string",
      "type": "string",
      "websiteURL": "https://example.com",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `added` | string |  |
| `city` | string |  |
| `communicationMethod` | string |  |
| `communicationSendEmail` | string |  |
| `country` | string |  |
| `customersNotSent` | string |  |
| `customField` | string |  |
| `emailImage` | string |  |
| `emailLogo` | string |  |
| `errorCode` | number |  |
| `errorMessage` | string |  |
| `extraField` | string |  |
| `feedbackBanner` | string |  |
| `feedbacksReceived` | string |  |
| `id` | number |  |
| `name` | string |  |
| `nps` | string |  |
| `organisationType` | string |  |
| `package` | string |  |
| `phone` | string |  |
| `shortFeedbackUrl` | string |  |
| `state` | string |  |
| `streetAddress` | string |  |
| `timezone` | string |  |
| `type` | string |  |
| `websiteURL` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native GatherUp API, this operation is `POST /business/get` (base URL `https://app.gatherup.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-business.md) for the provider-specific parameters and requirements.

