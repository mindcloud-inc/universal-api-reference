# RD Station Marketing: List Segmentations



```
POST https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-segmentations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RD Station Marketing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-segmentations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rDStationMarketing/actions/list-segmentations/run', {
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
      "segmentations": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": 1,
          "links": [
            {
              "href": "https://example.com"
            }
          ],
          "name": "Ava Chen",
          "processStatus": "string",
          "standard": true,
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `segmentations[].createdAt` | date |  |
| `segmentations[].id` | number |  |
| `segmentations[].links[].href` | string |  |
| `segmentations[].name` | string |  |
| `segmentations[].processStatus` | string |  |
| `segmentations[].standard` | boolean |  |
| `segmentations[].updatedAt` | date |  |

## Native endpoint

Through the native RD Station Marketing API, this operation is `GET /platform/segmentations` (base URL `https://api.rd.services`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-segmentations.md) for the provider-specific parameters and requirements.

