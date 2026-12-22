# Referral Factory: Retrieve Campaign

Retrieves a campaign from Referral Factory.

```
POST https://connect.mindcloud.co/v2/universal/apps/referralFactory/actions/retrieve-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Referral Factory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralFactory/actions/retrieve-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "cp0fYnuj"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralFactory/actions/retrieve-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "cp0fYnuj"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | Unique identifier [ code or id ] of the campaign. Example: `cp0fYnuj`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assets": {},
      "code": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "ends_at": "2026-05-07T12:00:00.000Z",
      "fields": {},
      "id": 1,
      "lang": "string",
      "name": "Ava Chen",
      "starts_at": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assets` | object | Campaign visual assets such as logo, favicon, and QR code. |
| `code` | string | Campaign code. |
| `created_at` | date | Campaign creation date. |
| `ends_at` | date | Campaign end date. |
| `fields` | object | Campaign referrer and invitee field definitions. |
| `id` | number | Referral Factory campaign identifier. |
| `lang` | string | Campaign language. |
| `name` | string | Campaign name. |
| `starts_at` | date | Campaign start date. |
| `status` | string | Campaign status. |
| `url` | string | Public campaign URL. |

## Native endpoint

Through the native Referral Factory API, this operation is `GET /campaigns/:identifier` (base URL `https://referral-factory.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-campaign.md) for the provider-specific parameters and requirements.

