# AdPage: Get Agency

Retrieves the current agency from AdPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/adPage/actions/get-agency/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AdPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adPage/actions/get-agency/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adPage/actions/get-agency/run', {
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
      "cnameDomain": "Ava Chen",
      "complianceAccepted": true,
      "complianceAcceptedDate": {},
      "complianceUrl": {
        "url": "https://example.com"
      },
      "connectedEmail": true,
      "connectedStripe": true,
      "copyright": {},
      "darkColor": "string",
      "darkColorRGB": "string",
      "domain": "string",
      "enabledFunnelBuilder": true,
      "enabledRegister": true,
      "enabledWorkspaces": true,
      "enablePopupBuilder": true,
      "fifthColor": "string",
      "fifthColorRGB": "string",
      "fourthColor": "string",
      "fourthColorRGB": "string",
      "hero": "string",
      "icon": "string",
      "id": "string",
      "logo": "string",
      "name": "Ava Chen",
      "primaryColor": "string",
      "primaryColorRGB": "string",
      "projectDomain": "string",
      "secondaryColor": "string",
      "secondaryColorRGB": "string",
      "tagManagerId": "string",
      "takenSeats": 1,
      "usersNumber": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cnameDomain` | string |  |
| `complianceAccepted` | boolean |  |
| `complianceAcceptedDate` | object |  |
| `complianceUrl.url` | string |  |
| `connectedEmail` | boolean |  |
| `connectedStripe` | boolean |  |
| `copyright` | object |  |
| `darkColor` | string |  |
| `darkColorRGB` | string |  |
| `domain` | string |  |
| `enabledFunnelBuilder` | boolean |  |
| `enabledRegister` | boolean |  |
| `enabledWorkspaces` | boolean |  |
| `enablePopupBuilder` | boolean |  |
| `fifthColor` | string |  |
| `fifthColorRGB` | string |  |
| `fourthColor` | string |  |
| `fourthColorRGB` | string |  |
| `hero` | string |  |
| `icon` | string |  |
| `id` | string |  |
| `logo` | string |  |
| `name` | string |  |
| `primaryColor` | string |  |
| `primaryColorRGB` | string |  |
| `projectDomain` | string |  |
| `secondaryColor` | string |  |
| `secondaryColorRGB` | string |  |
| `tagManagerId` | string |  |
| `takenSeats` | number |  |
| `usersNumber` | number |  |

## Native endpoint

Through the native AdPage API, this operation is `GET /api/agency/` (base URL `https://whitelabel.adpage.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agency.md) for the provider-specific parameters and requirements.

