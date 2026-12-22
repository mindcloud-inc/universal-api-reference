# Listrak Email: List Messages



```
POST https://connect.mindcloud.co/v2/universal/apps/listrakEmail/actions/list-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Listrak Email `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/listrakEmail/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listID": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/listrakEmail/actions/list-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listID": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | no |  |
| `endDate` | string | no |  |
| `listID` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeTestMessages` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounceDomainAlias": "string",
      "bounceHandling": "string",
      "bounceUnsubscribeCount": 1,
      "createDate": "string",
      "enableBrowserLink": true,
      "enableDoubleOptIn": true,
      "enableDynamicContent": true,
      "enableGoogleAnalytics": true,
      "enableInternationalization": true,
      "enableListHygiene": true,
      "enableListrakAnalytics": true,
      "enableListRemovalHeader": true,
      "enableListRemovalLink": true,
      "enableSpamScorePersonalization": true,
      "enableToNamePersonalization": true,
      "enableUniversalEmailKeySetting": true,
      "folderId": 1,
      "fromEmail": "ava@example.com",
      "fromName": "Ava Chen",
      "ipPoolId": 1,
      "linkDomainAlias": "https://example.com",
      "listId": 1,
      "listName": "Ava Chen",
      "mediaDomainAlias": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounceDomainAlias` | string |  |
| `bounceHandling` | string |  |
| `bounceUnsubscribeCount` | number |  |
| `createDate` | string |  |
| `enableBrowserLink` | boolean |  |
| `enableDoubleOptIn` | boolean |  |
| `enableDynamicContent` | boolean |  |
| `enableGoogleAnalytics` | boolean |  |
| `enableInternationalization` | boolean |  |
| `enableListHygiene` | boolean |  |
| `enableListrakAnalytics` | boolean |  |
| `enableListRemovalHeader` | boolean |  |
| `enableListRemovalLink` | boolean |  |
| `enableSpamScorePersonalization` | boolean |  |
| `enableToNamePersonalization` | boolean |  |
| `enableUniversalEmailKeySetting` | boolean |  |
| `folderId` | number |  |
| `fromEmail` | string |  |
| `fromName` | string |  |
| `ipPoolId` | number |  |
| `linkDomainAlias` | string |  |
| `listId` | number |  |
| `listName` | string |  |
| `mediaDomainAlias` | string |  |

## Native endpoint

Through the native Listrak Email API, this operation is `GET /v1/List/:listID/Message` (base URL `https://api.listrak.com/email`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-messages.md) for the provider-specific parameters and requirements.

