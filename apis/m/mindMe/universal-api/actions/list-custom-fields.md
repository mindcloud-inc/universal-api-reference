# MindMe: List Custom Fields

Retrieves custom fields from MindMe.

```
POST https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/list-custom-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MindMe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/list-custom-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/list-custom-fields/run', {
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
| `customFieldGroupFilter` | string | no |  |
| `customFieldGroupId` | string | no |  |
| `customFieldSearch` | string | no |  |
| `parentAccountId` | string | no |  |
| `sortColumnName` | string | no |  |
| `sortingDirection` | string | no |  |
| `subAccountId` | string | no |  |
| `userId` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MindMe API returns.

## Native endpoint

Through the native MindMe API, this operation is `GET /api/CustomFields/GetCustomFields` (base URL `https://prodapi.mindmemobile.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-fields.md) for the provider-specific parameters and requirements.

