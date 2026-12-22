# Postmark: Get Bounce

Retrieves a bounce from Postmark.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-bounce/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-bounce/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bounceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmark/actions/get-bounce/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bounceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bounceId` | string | yes | The Postmark bounce ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BouncedAt": "2026-05-07T12:00:00.000Z",
      "CanActivate": true,
      "Description": "string",
      "Email": "ava@example.com",
      "ID": "string",
      "Inactive": true,
      "MessageID": "string",
      "Subject": "string",
      "Type": "string",
      "TypeCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BouncedAt` | date |  |
| `CanActivate` | boolean |  |
| `Description` | string |  |
| `Email` | string |  |
| `ID` | string |  |
| `Inactive` | boolean |  |
| `MessageID` | string |  |
| `Subject` | string |  |
| `Type` | string |  |
| `TypeCode` | number |  |

## Native endpoint

Through the native Postmark API, this operation is `GET /bounces/:bounceId` (base URL `https://api.postmarkapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bounce.md) for the provider-specific parameters and requirements.

