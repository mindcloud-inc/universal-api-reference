# Control D: Modify Rule Folder

Updates a rule folder in Control D.

```
POST https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-rule-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Control D `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-rule-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string",
    "folder": "string",
    "do": 1,
    "status": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/controlD/actions/modify-rule-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string",
      "folder": "string",
      "do": 1,
      "status": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileId` | string | yes | Primary key (PK) of the profile |
| `folder` | string | yes | Folder ID |
| `name` | string | no | Rename the folder to this name |
| `do` | number | yes | Add a rule type to a folder. All rules inside will inherit rule type |
| `via` | string | no | Add spoof IP or hostname, or proxy identifer if do=2 or do=3 |
| `status` | number | yes | Status of the folder and all rules inside |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Control D API returns.

## Native endpoint

Through the native Control D API, this operation is `PUT /profiles/:profileId/groups/:folder` (base URL `https://api.controld.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/modify-rule-folder.md) for the provider-specific parameters and requirements.

