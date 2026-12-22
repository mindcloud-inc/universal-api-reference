# Next Cloud OCS: Delete User Preferences

Deletes user preferences from Next Cloud OCS.

```
POST https://connect.mindcloud.co/v2/universal/apps/nextCloudOCS/actions/delete-user-preferences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Next Cloud OCS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextCloudOCS/actions/delete-user-preferences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "configKeys": "string",
    "preferenceAppId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextCloudOCS/actions/delete-user-preferences/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "configKeys": "string",
      "preferenceAppId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `configKeys` | list<string> | yes | List of preference keys to delete. |
| `preferenceAppId` | string | yes | Nextcloud preference namespace app ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string",
      "status": "string",
      "statuscode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `message` | string |  |
| `status` | string |  |
| `statuscode` | number |  |

## Native endpoint

Through the native Next Cloud OCS API, this operation is `DELETE /ocs/v2.php/apps/provisioning_api/api/v1/config/users/{{preferenceAppId}}` (base URL `https://demo2.nextcloud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-user-preferences.md) for the provider-specific parameters and requirements.

