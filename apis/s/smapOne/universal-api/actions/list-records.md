# smapOne: List records

Retrieves data records from smapOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smapOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "smap_id": "string",
    "version": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/list-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "smap_id": "string",
      "version": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `format` | string | no | Optional output format such as json or xml. |
| `smap_id` | string | yes | The smap id. |
| `state` | string | no | Optional record state filter: new, exported, or incomplete. |
| `version` | string | yes | The smap version in major or major.minor format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "id": "string",
      "recordType": "string",
      "userEmail": "ava@example.com",
      "userName": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `id` | string |  |
| `recordType` | string |  |
| `userEmail` | string |  |
| `userName` | string |  |
| `version` | string |  |

## Native endpoint

Through the native smapOne API, this operation is `GET /v1/Smaps/{smapId}/Versions/{version}/Data` (base URL `https://platform.smapone.com/Backend`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-records.md) for the provider-specific parameters and requirements.

