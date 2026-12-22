# Qntrl: List Deleted Cards

Retrieves deleted cards from Qntrl.

```
POST https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/list-deleted-cards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qntrl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/list-deleted-cards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/list-deleted-cards/run', {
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
| `deleted_time` | string | no | Fetch cards deleted after this epoch-milliseconds timestamp. |
| `layout_id` | string | no | Qntrl layout ID. |
| `org_id` | string | no | Qntrl organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobList": [
        {
          "deletedTime": "string",
          "jobId": "string",
          "title": "string"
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
| `jobList[].deletedTime` | string |  |
| `jobList[].jobId` | string |  |
| `jobList[].title` | string |  |

## Native endpoint

Through the native Qntrl API, this operation is `GET /[:org_id]/job/deletedjobs` (base URL `https://coreapi.qntrl.com/blueprint/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deleted-cards.md) for the provider-specific parameters and requirements.

