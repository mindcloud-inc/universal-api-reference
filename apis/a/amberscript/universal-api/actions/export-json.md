# Amberscript: Export JSON

Retrieves JSON export for an Amberscript job.

```
POST https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/export-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amberscript `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/export-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/export-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The finished job to export. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filename": "Ava Chen",
      "id": "string",
      "recordId": "string",
      "segments": [
        {
          "speaker": "string",
          "words": [
            {
              "conf": 1,
              "duration": 1,
              "end": 1,
              "pristine": true,
              "start": 1,
              "text": "string"
            }
          ]
        }
      ],
      "speakers": [
        {
          "name": "Ava Chen",
          "spkid": "string"
        }
      ],
      "startTimeOffset": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filename` | string |  |
| `id` | string |  |
| `recordId` | string |  |
| `segments[].speaker` | string |  |
| `segments[].words[].conf` | number |  |
| `segments[].words[].duration` | number |  |
| `segments[].words[].end` | number |  |
| `segments[].words[].pristine` | boolean |  |
| `segments[].words[].start` | number |  |
| `segments[].words[].text` | string |  |
| `speakers[].name` | string |  |
| `speakers[].spkid` | string |  |
| `startTimeOffset` | number |  |

## Native endpoint

Through the native Amberscript API, this operation is `GET /jobs/export-json` (base URL `https://api.amberscript.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-json.md) for the provider-specific parameters and requirements.

