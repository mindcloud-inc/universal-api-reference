# eSign Genie: Get Envelope Activity History

Retrieves envelope activity history from eSign Genie.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-activity-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-activity-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-envelope-activity-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | number | yes | The Foxit eSign envelope ID whose activity history should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": {
        "activities": [
          {
            "action": "string",
            "activity": "string",
            "time": "string",
            "user": "string"
          }
        ],
        "folderId": 1,
        "latestActivityDate": "string",
        "status": "string"
      },
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details.activities[].action` | string |  |
| `details.activities[].activity` | string |  |
| `details.activities[].time` | string |  |
| `details.activities[].user` | string |  |
| `details.folderId` | number |  |
| `details.latestActivityDate` | string |  |
| `details.status` | string |  |
| `result` | string |  |

## Native endpoint

Through the native eSign Genie API, this operation is `GET /folders/viewActivityHistory` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-envelope-activity-history.md) for the provider-specific parameters and requirements.

