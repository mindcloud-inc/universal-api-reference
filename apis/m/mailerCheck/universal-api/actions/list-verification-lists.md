# MailerCheck: List Verification Lists

Retrieves all verification lists from MailerCheck.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/list-verification-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailerCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/list-verification-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailerCheck/actions/list-verification-lists/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number to request from MailerCheck. The provider did not honor limit during live verification, so page is the only published pagination control. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "count": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "source": "string",
      "statistics": {},
      "status": {},
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1,
      "verificationEnded": "2026-05-07T12:00:00.000Z",
      "verificationStarted": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `count` | number |  |
| `createdAt` | date |  |
| `id` | number |  |
| `name` | string |  |
| `source` | string |  |
| `statistics` | object |  |
| `status` | object |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `userId` | number |  |
| `verificationEnded` | date |  |
| `verificationStarted` | date |  |

## Native endpoint

Through the native MailerCheck API, this operation is `GET /lists` (base URL `https://app.mailercheck.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-verification-lists.md) for the provider-specific parameters and requirements.

