# Agilite: Assign BPM Role

Assigns a role to a BPM record in Agilite.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilite/actions/assign-bpm-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agilite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilite/actions/assign-bpm-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bpmRecordId": "string",
    "currentUser": "string",
    "roleName": "Ava Chen",
    "responsibleUsers": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilite/actions/assign-bpm-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bpmRecordId": "string",
      "currentUser": "string",
      "roleName": "Ava Chen",
      "responsibleUsers": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bpmRecordId` | string | yes | BPM record identifier. |
| `currentUser` | string | yes | Name, email, or ID of the user assigning the BPM role. |
| `roleName` | string | yes | BPM role to assign. |
| `responsibleUsers` | string | yes | Users responsible for the role assignment. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Agilite API returns.

## Native endpoint

Through the native Agilite API, this operation is `GET /bpm/assignRole` (base URL `https://api.agilite.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/assign-bpm-role.md) for the provider-specific parameters and requirements.

