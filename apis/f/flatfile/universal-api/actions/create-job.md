# Flatfile: Create Job

Creates a new job in Flatfile.

```
POST https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/create-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flatfile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/create-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "operation": "submitActionFg",
    "source": {
      "spaceId": "us_spc_mindcloud_flatfile"
    },
    "type": "workbook"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flatfile/actions/create-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "operation": "submitActionFg",
      "source": {"spaceId":"us_spc_mindcloud_flatfile"},
      "type": "workbook"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `operation` | string | yes | Job operation. Default: `submitActionFg`. |
| `source` | string | yes | Job source descriptor. Default: `{"spaceId":"us_spc_mindcloud_flatfile"}`. |
| `type` | string | yes | Job type. Default: `workbook`. |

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
| `data` | object | Created job payload. |

## Native endpoint

Through the native Flatfile API, this operation is `POST /jobs` (base URL `https://api.x.flatfile.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-job.md) for the provider-specific parameters and requirements.

