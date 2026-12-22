# Coresignal: List Data Request Files

Retrieves files for a bulk data request from Coresignal.

```
POST https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/list-data-request-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coresignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/list-data-request-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataRequestId": "51110be1-5d6b-456d-9bb1-538915259c39"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/list-data-request-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataRequestId": "51110be1-5d6b-456d-9bb1-538915259c39"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataRequestId` | string | yes | Data request identifier returned by a bulk collect action. Example: `51110be1-5d6b-456d-9bb1-538915259c39`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data_request_files": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data_request_files` | array<string> |  |

## Native endpoint

Through the native Coresignal API, this operation is `GET /data_requests/:dataRequestId/files` (base URL `https://api.coresignal.com/cdapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-data-request-files.md) for the provider-specific parameters and requirements.

