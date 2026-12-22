# Routee: Retrieve statistics for an email address by campaigns

Retrieves statistics for an email address by campaigns from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-statistics-for-an-email-address-by-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-statistics-for-an-email-address-by-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-statistics-for-an-email-address-by-campaigns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `email` | string | yes | email address to retrieve statistics |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blacklist": true,
      "statistic": {
        "link": 1,
        "open": 1,
        "sent": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blacklist` | boolean |  |
| `statistic` | object |  |
| `statistic.link` | number |  |
| `statistic.open` | number |  |
| `statistic.sent` | number |  |

## Native endpoint

Through the native Routee API, this operation is `GET /emails/:email/campaigns` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-statistics-for-an-email-address-by-campaigns.md) for the provider-specific parameters and requirements.

