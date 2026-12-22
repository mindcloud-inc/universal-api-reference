# HelpDesk: Get Failed Outgoing Emails Report

Retrieves the failed outgoing emails report from HelpDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/get-failed-outgoing-emails-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HelpDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/get-failed-outgoing-emails-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/get-failed-outgoing-emails-report/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "licenseID": 1,
      "ticketID": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `email` | string |  |
| `licenseID` | number |  |
| `ticketID` | string |  |
| `type` | string |  |

## Native endpoint

Through the native HelpDesk API, this operation is `GET /v1/reports/failedEmails` (base URL `https://api.helpdesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-failed-outgoing-emails-report.md) for the provider-specific parameters and requirements.

