# Routee: Retrieve information for a specific email address from a specific campaign

Retrieves information for a specific email address from a specific campaign in Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-information-for-a-specific-email-address-from-a-specific-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-information-for-a-specific-email-address-from-a-specific-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-information-for-a-specific-email-address-from-a-specific-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Campaign id |
| `email` | string | yes | Email address to retrieve the information |

## Response

```json
{
  "success": true,
  "data": [
    {
      "detail_status": 1,
      "detail_status_explain": "string",
      "global_status": 1,
      "global_status_explain": "string",
      "sent_date": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `detail_status` | number |  |
| `detail_status_explain` | string |  |
| `global_status` | number |  |
| `global_status_explain` | string |  |
| `sent_date` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /campaigns/:id/email/:email` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-information-for-a-specific-email-address-from-a-specific-campaign.md) for the provider-specific parameters and requirements.

