# Fillout Forms: Delete Database

Deletes a database from Fillout.

```
POST https://connect.mindcloud.co/v2/universal/apps/filloutForms/actions/delete-database/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fillout Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filloutForms/actions/delete-database/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "bad4b276-f604-47ad-86e5-d2ae4f60968f"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filloutForms/actions/delete-database/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "bad4b276-f604-47ad-86e5-d2ae4f60968f"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | The unique identifier of the database Example: `bad4b276-f604-47ad-86e5-d2ae4f60968f`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the database was deleted. |

## Native endpoint

Through the native Fillout Forms API, this operation is `DELETE https://tables.fillout.com/api/v1/bases/:databaseId` (base URL `https://api.fillout.com/v1/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-database.md) for the provider-specific parameters and requirements.

