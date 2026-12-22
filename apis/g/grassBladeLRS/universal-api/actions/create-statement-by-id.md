# GrassBlade LRS: Create Statement By ID

Stores a statement by ID in GrassBlade LRS.

```
POST https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/create-statement-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrassBlade LRS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/create-statement-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "statementId": "string",
    "actor.mbox": "string",
    "verb.id": "string",
    "object.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/create-statement-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "statementId": "string",
      "actor.mbox": "string",
      "verb.id": "string",
      "object.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `statementId` | string | yes | Statement ID to store. |
| `actor.mbox` | string | yes | Actor mailbox IRI. |
| `actor.name` | string | no | Actor display name. |
| `verb.id` | string | yes | Verb ID IRI. |
| `object.id` | string | yes | Statement object activity ID. |
| `object.objectType` | string | no | Statement object type when required. |
| `context.registration` | string | no | Registration UUID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GrassBlade LRS API returns.

## Native endpoint

Through the native GrassBlade LRS API, this operation is `PUT /statements` (base URL `https://test.gblrs.com/xAPI`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-statement-by-id.md) for the provider-specific parameters and requirements.

