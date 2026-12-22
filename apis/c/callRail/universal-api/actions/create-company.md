# CallRail: Create Company

Creates a company in CallRail.

```
POST https://connect.mindcloud.co/v2/universal/apps/callRail/actions/create-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallRail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callRail/actions/create-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "account_id": "string",
    "name": "Ava Chen",
    "time_zone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callRail/actions/create-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "account_id": "string",
      "name": "Ava Chen",
      "time_zone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `account_id` | string | yes |  |
| `name` | string | yes |  |
| `time_zone` | string | yes |  |
| `swap_ppc_override` | boolean | no |  |
| `swap_landing_override` | boolean | no |  |
| `callscribe_enabled` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callscoreEnabled": true,
      "callscribeEnabled": true,
      "createdAt": "string",
      "disabledAt": "string",
      "dniActive": "string",
      "formCapture": true,
      "id": "string",
      "keywordSpottingEnabled": "string",
      "leadScoringEnabled": true,
      "name": "Ava Chen",
      "scriptUrl": "https://example.com",
      "status": "string",
      "swapCookieDuration": 1,
      "swapCookieDurationUnit": "string",
      "swapExcludeJquery": "string",
      "swapLandingOverride": "string",
      "swapPpcOverride": "string",
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callscoreEnabled` | boolean |  |
| `callscribeEnabled` | boolean |  |
| `createdAt` | string |  |
| `disabledAt` | string |  |
| `dniActive` | string |  |
| `formCapture` | boolean |  |
| `id` | string |  |
| `keywordSpottingEnabled` | string |  |
| `leadScoringEnabled` | boolean |  |
| `name` | string |  |
| `scriptUrl` | string |  |
| `status` | string |  |
| `swapCookieDuration` | number |  |
| `swapCookieDurationUnit` | string |  |
| `swapExcludeJquery` | string |  |
| `swapLandingOverride` | string |  |
| `swapPpcOverride` | string |  |
| `timeZone` | string |  |

## Native endpoint

Through the native CallRail API, this operation is `POST /v3/a/:account_id/companies.json` (base URL `https://api.callrail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-company.md) for the provider-specific parameters and requirements.

