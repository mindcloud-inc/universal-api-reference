# elmah.io: List Deployments

Retrieves deployments from elmah.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/list-deployments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a elmah.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/list-deployments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/elmahio/actions/list-deployments/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "description": "string",
      "id": "string",
      "logId": "string",
      "userEmail": "ava@example.com",
      "userName": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date | When this deployment was created. |
| `createdBy` | string | The elmah.io user ID that created this deployment. |
| `description` | string | Description of this deployment in markdown or plain text. |
| `id` | string | The ID of this deployment. |
| `logId` | string | The log ID when the deployment is attached to a single log. |
| `userEmail` | string | The email of the person responsible for creating this deployment. |
| `userName` | string | The name of the person responsible for creating this deployment. |
| `version` | string | The version number of this deployment. |

## Native endpoint

Through the native elmah.io API, this operation is `GET /v3/deployments` (base URL `https://api.elmah.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deployments.md) for the provider-specific parameters and requirements.

