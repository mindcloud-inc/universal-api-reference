# RollWorks: List Valid and Invalid Segments for Crosschannel LAL Targeting

Retrieves valid and invalid segments for RollWorks crosschannel LAL targeting.

```
POST https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/list-valid-and-invalid-segments-for-crosschannel-lal-targeting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RollWorks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/list-valid-and-invalid-segments-for-crosschannel-lal-targeting/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rollWorks/actions/list-valid-and-invalid-segments-for-crosschannel-lal-targeting/run', {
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
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |

## Native endpoint

Through the native RollWorks API, this operation is `GET /audience/v1/crosschannel_lal_segments/valid-segments` (base URL `https://services.adroll.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-valid-and-invalid-segments-for-crosschannel-lal-targeting.md) for the provider-specific parameters and requirements.

