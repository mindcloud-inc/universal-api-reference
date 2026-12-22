# Qntrl: Get Form Details

Retrieves form details from Qntrl.

```
POST https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-form-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qntrl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-form-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qntrl/actions/get-form-details/run', {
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
| `layout_id` | string | no | Qntrl form ID. |
| `org_id` | string | no | Qntrl organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "layoutId": "string",
      "layoutJobSingularName": "Ava Chen",
      "layoutName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `layoutId` | string |  |
| `layoutJobSingularName` | string |  |
| `layoutName` | string |  |

## Native endpoint

Through the native Qntrl API, this operation is `GET /[:org_id]/layout/[:layout_id]` (base URL `https://coreapi.qntrl.com/blueprint/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-details.md) for the provider-specific parameters and requirements.

