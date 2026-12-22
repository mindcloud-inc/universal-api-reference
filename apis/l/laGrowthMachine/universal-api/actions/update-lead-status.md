# LaGrowthMachine: Update Lead Status

Updates a lead's status in LaGrowthMachine.

```
POST https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/update-lead-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaGrowthMachine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/update-lead-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign[]": [
      "string"
    ],
    "status": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laGrowthMachine/actions/update-lead-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaign[]": ["string"],
      "status": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaign[]` | array<string> | yes | Campaign name list to scope the status update to. |
| `from` | string | no | Optional status update source. |
| `memberEmail` | string | no | Optional member email used with the `from` field. |
| `persoEmail` | string | no | Lead personal email used to identify the lead. |
| `proEmail` | string | no | Lead professional email used to identify the lead. |
| `status` | string | yes | New lead status value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "logs": [
        {
          "campaign": "string",
          "leadStatus": "string",
          "leadUpdated": true,
          "reason": "string"
        }
      ],
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `logs[].campaign` | string | Campaign name processed by the status update request. |
| `logs[].leadStatus` | string | Final lead status after the update. |
| `logs[].leadUpdated` | boolean | Whether the lead status was changed for that campaign. |
| `logs[].reason` | string | Reason returned when the provider does not change the lead status. |
| `statusCode` | number | Provider status code returned after the lead status update. |

## Native endpoint

Through the native LaGrowthMachine API, this operation is `POST /leads/status` (base URL `https://apiv2.lagrowthmachine.com/flow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-lead-status.md) for the provider-specific parameters and requirements.

