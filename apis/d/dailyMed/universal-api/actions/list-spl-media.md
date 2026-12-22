# DailyMed: List SPL Media

Retrieves SPL media from DailyMed.

```
POST https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-spl-media/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DailyMed `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-spl-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "setid": "4543e156-1deb-666e-e063-6394a90a719c"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-spl-media/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "setid": "4543e156-1deb-666e-e063-6394a90a719c"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `setid` | string | yes | The DailyMed SET ID of the SPL whose media links should be returned. Default: `4543e156-1deb-666e-e063-6394a90a719c`. Example: `4543e156-1deb-666e-e063-6394a90a719c`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mime_type": "string",
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mime_type` | string | Media MIME type. |
| `name` | string | Media file name. |
| `url` | string | DailyMed media URL. |

## Native endpoint

Through the native DailyMed API, this operation is `GET /spls/{setid}/media.json` (base URL `https://dailymed.nlm.nih.gov/dailymed/services/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-spl-media.md) for the provider-specific parameters and requirements.

