# Sendloop: List Subscribers



```
POST https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/list-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendloop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/list-subscribers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/list-subscribers/run', {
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
| `listId` | number | yes | ID of the target list to get subscribers |
| `segmentId` | number | no | ID of the segment in the target list to get subscribers |
| `startIndex` | number | no | Page index to get subscribers from; each call returns 100 records Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bounceType": "string",
      "customField1": "string",
      "emailAddress": "ava@example.com",
      "optInDate": "2026-05-07T12:00:00.000Z",
      "subscriberID": 1,
      "subscriptionDate": "2026-05-07T12:00:00.000Z",
      "subscriptionIP": "string",
      "subscriptionStatus": "string",
      "unsubscriptionDate": "2026-05-07T12:00:00.000Z",
      "unsubscriptionIP": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bounceType` | string |  |
| `customField1` | string |  |
| `emailAddress` | string |  |
| `optInDate` | date |  |
| `subscriberID` | number |  |
| `subscriptionDate` | date |  |
| `subscriptionIP` | string |  |
| `subscriptionStatus` | string |  |
| `unsubscriptionDate` | date |  |
| `unsubscriptionIP` | string |  |

## Native endpoint

Through the native Sendloop API, this operation is `POST /subscriber.browse/json` (base URL `https://{{credentials.subdomain}}.sendloop.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscribers.md) for the provider-specific parameters and requirements.

