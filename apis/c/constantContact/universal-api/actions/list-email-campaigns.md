# Constant Contact: List Email Campaigns

Retrieves email campaigns from Constant Contact.

```
POST https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-email-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Constant Contact `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-email-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/constantContact/actions/list-email-campaigns/run', {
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
| `beforeDate` | date | no | Return campaigns updated before this ISO-8601 datetime. Example: `2026-01-10T11:42:57.000Z`. |
| `afterDate` | date | no | Return campaigns updated after this ISO-8601 datetime. Example: `2026-03-10T11:42:57.000Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaigns": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaigns` | array<object> | Collection of email campaigns. |

## Native endpoint

Through the native Constant Contact API, this operation is `GET /emails` (base URL `https://api.cc.email/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-email-campaigns.md) for the provider-specific parameters and requirements.

