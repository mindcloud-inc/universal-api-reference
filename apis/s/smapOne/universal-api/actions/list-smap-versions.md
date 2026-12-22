# smapOne: List smap versions

Retrieves smap versions from smapOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-smap-versions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smapOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-smap-versions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "smap_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-smap-versions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "smap_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `smap_id` | string | yes | The smap id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataCount": 1,
      "lastChanged": "2026-05-07T12:00:00.000Z",
      "lastRecordReceived": "2026-05-07T12:00:00.000Z",
      "smapVersionId": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataCount` | number |  |
| `lastChanged` | date |  |
| `lastRecordReceived` | date |  |
| `smapVersionId` | string |  |
| `version` | string |  |

## Native endpoint

Through the native smapOne API, this operation is `GET /v1/Smaps/{smapId}/Versions` (base URL `https://platform.smapone.com/Backend`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-smap-versions.md) for the provider-specific parameters and requirements.

