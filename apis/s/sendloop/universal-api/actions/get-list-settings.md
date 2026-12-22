# Sendloop: Get List Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/get-list-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendloop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/get-list-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/get-list-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | number | yes | ID number of the target subscriber list |

## Response

```json
{
  "success": true,
  "data": [
    {
      "subscriptionFinalAction": "string",
      "subscriptionFinalFromEmail": "ava@example.com",
      "subscriptionFinalFromName": "Ava Chen",
      "subscriptionFinalHTMLBody": "string",
      "subscriptionFinalPlainBody": "string",
      "subscriptionFinalSubject": "string",
      "subscriptionOptInFromEmail": "ava@example.com",
      "subscriptionOptInFromName": "Ava Chen",
      "subscriptionOptInPlainBody": "string",
      "subscriptionOptInSubject": "string",
      "webServiceSubscriptionURL": "https://example.com",
      "webServiceUnsubscriptionURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `subscriptionFinalAction` | string |  |
| `subscriptionFinalFromEmail` | string |  |
| `subscriptionFinalFromName` | string |  |
| `subscriptionFinalHTMLBody` | string |  |
| `subscriptionFinalPlainBody` | string |  |
| `subscriptionFinalSubject` | string |  |
| `subscriptionOptInFromEmail` | string |  |
| `subscriptionOptInFromName` | string |  |
| `subscriptionOptInPlainBody` | string |  |
| `subscriptionOptInSubject` | string |  |
| `webServiceSubscriptionURL` | string |  |
| `webServiceUnsubscriptionURL` | string |  |

## Native endpoint

Through the native Sendloop API, this operation is `POST /list.settings.get/json` (base URL `https://{{credentials.subdomain}}.sendloop.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list-settings.md) for the provider-specific parameters and requirements.

