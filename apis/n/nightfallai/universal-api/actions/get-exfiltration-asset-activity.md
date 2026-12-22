# Nightfall.ai: Get Exfiltration Asset Activity

Retrieves activity for an exfiltration asset from Nightfall.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/get-exfiltration-asset-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nightfall.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/get-exfiltration-asset-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assetID": "string",
    "rangeStart": 1,
    "rangeEnd": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/get-exfiltration-asset-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assetID": "string",
      "rangeStart": 1,
      "rangeEnd": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assetID` | string | yes | The asset UUID whose exfiltration activity you want to fetch. |
| `rangeStart` | number | yes | Required Unix timestamp in seconds for the start of the activity window. |
| `rangeEnd` | number | yes | Required Unix timestamp in seconds for the end of the activity window. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activities": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activities` | array<object> | Activity entries for the requested exfiltration asset and time window. |

## Native endpoint

Through the native Nightfall.ai API, this operation is `GET /exfiltration/v1/asset/activity` (base URL `https://api.nightfall.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-exfiltration-asset-activity.md) for the provider-specific parameters and requirements.

