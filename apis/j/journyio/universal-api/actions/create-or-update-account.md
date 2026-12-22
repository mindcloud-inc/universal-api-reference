# Journy.io: Create or Update Account



```
POST https://connect.mindcloud.co/v2/universal/apps/journyio/actions/create-or-update-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Journy.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/journyio/actions/create-or-update-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/journyio/actions/create-or-update-account/run', {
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
| `identification.accountId` | string | no | Unique identifier for the account in your database. |
| `identification.domain` | string | no | The domain associated with the account. |
| `properties` | object | no | Account properties to create or update. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "meta": {
        "requestId": "string",
        "status": 1
      },
      "rejected": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `meta.requestId` | string |  |
| `meta.status` | number |  |
| `rejected` | object |  |

## Native endpoint

Through the native Journy.io API, this operation is `POST /accounts/upsert` (base URL `https://api.journy.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-account.md) for the provider-specific parameters and requirements.

