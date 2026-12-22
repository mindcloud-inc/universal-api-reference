# Countly: Get Segmentation

Retrieves all segmentation data from Countly.

```
POST https://connect.mindcloud.co/v2/universal/apps/countly/actions/get-segmentation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Countly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/countly/actions/get-segmentation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "event": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/countly/actions/get-segmentation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "event": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Countly app ID to query segmentation for. |
| `period` | string | no | Countly reporting period, such as month, 60days, 30days, 7days, yesterday, or today. |
| `event` | string | yes | Event key to query segmentation for. |
| `bucket` | string | no | Breakdown period for segmentation, such as hourly, daily, weekly, or monthly. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectionKey` | string | no | Show top results by a specific segment value. |
| `queryObject` | string | no | JSON string encoded MongoDB query for segmentation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Segmentation analytics response for the requested event and bucket. |

## Native endpoint

Through the native Countly API, this operation is `GET /o` (base URL `https://mindcloud-fe49f15890040.flex.countly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-segmentation.md) for the provider-specific parameters and requirements.

