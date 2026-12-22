# Twilio: List Messages

Retrieves messages from Twilio.

```
POST https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twilio `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twilio/actions/list-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `to` | string | no | Filter by recipient phone number in E.164 format. |
| `from` | string | no | Filter by sender phone number or sender address. |
| `dateSent` | string | no | Filter messages sent on this GMT date (YYYY-MM-DD). Example: `YYYY-MM-DD`. |
| `dateSentBefore` | string | no | Return messages sent on or before this GMT date (YYYY-MM-DD). Example: `YYYY-MM-DD`. |
| `dateSentAfter` | string | no | Return messages sent on or after this GMT date (YYYY-MM-DD). Example: `YYYY-MM-DD`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountSid": "string",
      "apiVersion": "string",
      "body": "string",
      "dateCreated": "string",
      "dateSent": "string",
      "dateUpdated": "string",
      "direction": "string",
      "errorCode": 1,
      "errorMessage": "string",
      "from": "string",
      "messagingServiceSid": "string",
      "numMedia": "string",
      "numSegments": "string",
      "price": "string",
      "priceUnit": "string",
      "sid": "string",
      "status": "string",
      "subresourceUris": {},
      "to": "string",
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountSid` | string | Twilio account SID associated with the message. |
| `apiVersion` | string | Twilio API version used to process the message. |
| `body` | string | Message text content. |
| `dateCreated` | string | Timestamp when the message was created. |
| `dateSent` | string | Timestamp when the message was sent or received. |
| `dateUpdated` | string | Timestamp when the message was last updated. |
| `direction` | string | Message direction. |
| `errorCode` | number | Twilio error code when delivery fails. |
| `errorMessage` | string | Twilio error description when delivery fails. |
| `from` | string | Sender phone number or sender address. |
| `messagingServiceSid` | string | Twilio Messaging Service SID, when used. |
| `numMedia` | string | Number of media attachments. |
| `numSegments` | string | Number of SMS segments. |
| `price` | string | Message price, when available. |
| `priceUnit` | string | Currency for the message price. |
| `sid` | string | Twilio Message SID. |
| `status` | string | Current message delivery status. |
| `subresourceUris` | object | URIs for related Twilio message resources. |
| `to` | string | Recipient phone number or channel address. |
| `uri` | string | Twilio message resource URI. |

## Native endpoint

Through the native Twilio API, this operation is `GET /Accounts/:AccountSid/Messages.json` (base URL `https://api.twilio.com/2010-04-01`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-messages.md) for the provider-specific parameters and requirements.

