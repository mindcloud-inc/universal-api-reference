# WaiverForever: Get Waiver Request Tracking Info

Retrieves waiver request tracking info from WaiverForever.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-waiver-request-tracking-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverForever `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-waiver-request-tracking-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-waiver-request-tracking-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | Waiver request group to inspect. |
| `page` | number | no | Results page number. |
| `perPage` | number | no | Results returned per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "page": 1,
      "perPage": 1,
      "trackings": [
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
| `count` | number | Number of tracking records matching the query. |
| `page` | number | Current tracking results page. |
| `perPage` | number | Tracking records returned per page. |
| `trackings` | array<object> | Tracking rows for recipients in the waiver request group. |

## Native endpoint

Through the native WaiverForever API, this operation is `GET /openapi/v2/waiverRequests/groupTrackings` (base URL `https://api.waiverforever.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-waiver-request-tracking-info.md) for the provider-specific parameters and requirements.

