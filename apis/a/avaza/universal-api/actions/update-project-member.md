# Avaza: Update Project Member

Updates an existing project member in Avaza.

```
POST https://connect.mindcloud.co/v2/universal/apps/avaza/actions/update-project-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avaza `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avaza/actions/update-project-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectidfk": 1,
    "useridfk": 1,
    "fieldstoupdate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avaza/actions/update-project-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectidfk": 1,
      "useridfk": 1,
      "fieldstoupdate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `istimesheetallowed` | boolean | no |  |
| `istimesheetapprover` | boolean | no |  |
| `isexpenseapprover` | boolean | no |  |
| `istimesheetapprovalrequired` | boolean | no |  |
| `cancreatetasks` | boolean | no |  |
| `candeletetasks` | boolean | no |  |
| `cancommentontasks` | boolean | no |  |
| `canupdatetasks` | boolean | no |  |
| `projectidfk` | number | yes | Required. The ProjectID |
| `useridfk` | number | yes | Required. The UserID |
| `fieldstoupdate` | list<string> | yes | A string array of field names to be updated. |
| `costamount` | number | no | A new Cost Amount. Defaults to null. |
| `rateamount` | number | no | A new Rate Amount. Defaults to null. |
| `budgetamount` | number | no | A new Budget Amount. Defaults to null. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Avaza API returns.

## Native endpoint

Through the native Avaza API, this operation is `PUT /api/ProjectMember` (base URL `https://api.avaza.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-project-member.md) for the provider-specific parameters and requirements.

