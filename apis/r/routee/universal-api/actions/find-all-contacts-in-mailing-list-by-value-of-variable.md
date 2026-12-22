# Routee: Find all contacts in mailing list by value of variable

Finds all contacts in mailing list by value of variable in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/find-all-contacts-in-mailing-list-by-value-of-variable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/find-all-contacts-in-mailing-list-by-value-of-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "variableName": "Ava Chen",
    "searchValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/find-all-contacts-in-mailing-list-by-value-of-variable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "variableName": "Ava Chen",
      "searchValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | the ID of the mailing list |
| `variableName` | string | yes | name of variable |
| `searchValue` | string | yes | value of variable |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Routee API returns.

## Native endpoint

Through the native Routee API, this operation is `GET /addressbooks/:id/variables/:variableName/:searchValue` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-all-contacts-in-mailing-list-by-value-of-variable.md) for the provider-specific parameters and requirements.

