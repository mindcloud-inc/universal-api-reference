# LoginRadius: Delete Custom Object by ID

Deletes an existing custom object from LoginRadius by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/delete-custom-object-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/delete-custom-object-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectRecordId": "record-1",
    "accessToken": "seeded-access-token",
    "objectName": "profileNote"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/delete-custom-object-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectRecordId": "record-1",
      "accessToken": "seeded-access-token",
      "objectName": "profileNote"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectRecordId` | string | yes | Record identifier of the custom object entry to delete. Example: `record-1`. |
| `accessToken` | string | yes | Access Token of the user owning the custom object record. Example: `seeded-access-token`. |
| `objectName` | string | yes | Custom object name configured in LoginRadius. Example: `profileNote`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customObjectId` | string | no | Custom object schema identifier when required by the tenant. Example: `profileNote-1`. |
| `preventWebhook` | boolean | no | Whether to suppress LoginRadius webhook processing for the delete operation. Example: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LoginRadius API returns.

## Native endpoint

Through the native LoginRadius API, this operation is `DELETE /identity/v2/auth/customobject/:objectrecordid` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-custom-object-by-id.md) for the provider-specific parameters and requirements.

