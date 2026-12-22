# HelpDesk: List Licenses

Retrieves licenses from HelpDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/list-licenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HelpDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/list-licenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpDesk/actions/list-licenses/run', {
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
      "availableSources": [
        "string"
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "defaultTeamID": "string",
      "defaultTemplateID": "string",
      "detectedLanguages": [
        "string"
      ],
      "flags": {},
      "ID": 1,
      "settings": {
        "companyName": "Ava Chen",
        "externalTickets": true,
        "poweredByFooter": true,
        "ticketThread": true
      },
      "source": {
        "landingPage": "string",
        "referrer": "string",
        "utmMedium": "string",
        "utmSource": "string"
      },
      "subscription": {
        "pastDue": true,
        "state": "string"
      },
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": "string",
      "verifiedAt": "2026-05-07T12:00:00.000Z",
      "verifiedBy": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableSources` | array<string> |  |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `defaultTeamID` | string |  |
| `defaultTemplateID` | string |  |
| `detectedLanguages` | array<string> |  |
| `flags` | object |  |
| `ID` | number |  |
| `settings` | object |  |
| `settings.companyName` | string |  |
| `settings.externalTickets` | boolean |  |
| `settings.poweredByFooter` | boolean |  |
| `settings.ticketThread` | boolean |  |
| `source` | object |  |
| `source.landingPage` | string |  |
| `source.referrer` | string |  |
| `source.utmMedium` | string |  |
| `source.utmSource` | string |  |
| `subscription` | object |  |
| `subscription.pastDue` | boolean |  |
| `subscription.state` | string |  |
| `updatedAt` | date |  |
| `updatedBy` | string |  |
| `verifiedAt` | date |  |
| `verifiedBy` | string |  |

## Native endpoint

Through the native HelpDesk API, this operation is `GET /v1/licenses` (base URL `https://api.helpdesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-licenses.md) for the provider-specific parameters and requirements.

