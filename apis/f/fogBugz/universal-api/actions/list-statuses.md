# FogBugz: List Statuses

Retrieves statuses from FogBugz.

```
POST https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FogBugz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-statuses/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ixCategory` | number | no | Return statuses for a specific category. |
| `fResolved` | boolean | no | Set to true to return only resolved statuses. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fDeleted": true,
      "fDuplicate": true,
      "fReactivate": true,
      "fResolved": true,
      "fWorkDone": true,
      "iOrder": 1,
      "ixCategory": 1,
      "ixStatus": 1,
      "sStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fDeleted` | boolean | Whether the status is deleted. |
| `fDuplicate` | boolean | Whether the status marks duplicates. |
| `fReactivate` | boolean | Whether the status allows reactivation. |
| `fResolved` | boolean | Whether the status is resolved. |
| `fWorkDone` | boolean | Whether the status counts as work done. |
| `iOrder` | number | Display order. |
| `ixCategory` | number | Category ID. |
| `ixStatus` | number | Status ID. |
| `sStatus` | string | Status name. |

## Native endpoint

Through the native FogBugz API, this operation is `POST /listStatuses` (base URL `{{credentials.siteUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-statuses.md) for the provider-specific parameters and requirements.

