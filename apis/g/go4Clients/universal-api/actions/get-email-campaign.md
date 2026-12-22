# Go4Clients: Get Email Campaign

Retrieves an email campaign from Go4Clients.

```
POST https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-email-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Go4Clients `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-email-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "69dd2653841fc80008eba9e1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-email-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "69dd2653841fc80008eba9e1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | Email campaign identifier. Example: `69dd2653841fc80008eba9e1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body": "string",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen",
      "starDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body` | string | Email body content. |
| `creationDate` | date | Campaign creation date. |
| `id` | string | Identifier of the email campaign. |
| `name` | string | Name of the email campaign. |
| `starDate` | date | Campaign start date. |

## Native endpoint

Through the native Go4Clients API, this operation is `GET /api/campaigns/email/v1.0/{{campaignId}}` (base URL `https://cloud.go4clients.com:8580`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-campaign.md) for the provider-specific parameters and requirements.

