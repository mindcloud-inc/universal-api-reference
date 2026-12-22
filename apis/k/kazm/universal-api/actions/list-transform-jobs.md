# Kazm: List Transform Jobs

Retrieves transform jobs from Kazm.

```
POST https://connect.mindcloud.co/v2/universal/apps/kazm/actions/list-transform-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kazm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kazm/actions/list-transform-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kazm/actions/list-transform-jobs/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Cursor for the next page of transform jobs. |
| `limit` | string | no | Maximum number of transform jobs to return. |
| `status` | string | no | Filter transform jobs by status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "has_more": true,
      "jobs": [
        {}
      ],
      "next_cursor": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `has_more` | boolean |  |
| `jobs` | array<object> |  |
| `next_cursor` | string |  |
| `total` | number |  |

## Native endpoint

Through the native Kazm API, this operation is `GET /transform-jobs` (base URL `https://api.lightningrod.ai/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transform-jobs.md) for the provider-specific parameters and requirements.

