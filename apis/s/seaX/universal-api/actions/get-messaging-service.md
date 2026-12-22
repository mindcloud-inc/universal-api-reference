# SeaX: Get Messaging Service

Retrieves a messaging service from SeaX.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaX/actions/get-messaging-service/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaX/actions/get-messaging-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messagingServiceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaX/actions/get-messaging-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messagingServiceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messagingServiceId` | string | yes | Messaging service identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign_usecases": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "phones": [
        {}
      ],
      "us_app_to_person_registered": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign_usecases` | array<object> |  |
| `id` | string |  |
| `name` | string |  |
| `phones` | array<object> |  |
| `us_app_to_person_registered` | boolean |  |

## Native endpoint

Through the native SeaX API, this operation is `GET /messaging_services/{messaging_service_id}` (base URL `https://seax.seasalt.ai/seax-api/api/v1/workspace/{{credentials.workspaceId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-messaging-service.md) for the provider-specific parameters and requirements.

