# Airzone Cloud: Get Installation

Retrieves a user's installation relation from Airzone Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/get-installation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airzone Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/get-installation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "installationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airzoneCloud/actions/get-installation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "installationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `installationId` | string | yes | The Airzone installation identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "access_type": "string",
      "confirmation_date": "string",
      "groups": [
        {}
      ],
      "installation_id": "string",
      "location_id": "string",
      "name": "Ava Chen",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | Installation relation ID. |
| `access_type` | string | User access type for the installation. |
| `confirmation_date` | string | Invitation confirmation timestamp. |
| `groups` | array<object> | Installation groups visible to the user. |
| `installation_id` | string | Installation ID. |
| `location_id` | string | Location ID for the installation. |
| `name` | string | Installation name. |
| `user_id` | string | User ID for the installation relation. |

## Native endpoint

Through the native Airzone Cloud API, this operation is `GET /installations/{installationId}` (base URL `https://m.airzonecloud.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-installation.md) for the provider-specific parameters and requirements.

