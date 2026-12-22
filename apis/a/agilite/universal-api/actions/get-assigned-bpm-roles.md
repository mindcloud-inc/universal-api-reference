# Agilite: Get Assigned BPM Roles

Retrieves assigned BPM roles from Agilite for a BPM record.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-assigned-bpm-roles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agilite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-assigned-bpm-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilite/actions/get-assigned-bpm-roles/run', {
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
| `processKey` | string | no | Optional process key filter for assigned roles. |
| `bpmRecordId` | string | no | Optional BPM record ID filter for assigned roles. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roleNames` | string | no | Optional role name filter; separate multiple role names with commas. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Agilite API returns.

## Native endpoint

Through the native Agilite API, this operation is `GET /bpm/getAssignedRoles` (base URL `https://api.agilite.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-assigned-bpm-roles.md) for the provider-specific parameters and requirements.

