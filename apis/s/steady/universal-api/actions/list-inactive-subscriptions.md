# Steady: List Inactive Subscriptions

Retrieves inactive subscriptions for a Steady publication.

```
POST https://connect.mindcloud.co/v2/universal/apps/steady/actions/list-inactive-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Steady `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/steady/actions/list-inactive-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/steady/actions/list-inactive-subscriptions/run', {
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
| `subscriberEmails` | string | no | A URL-encoded comma-separated list of subscriber email addresses to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "attributes": {
            "currency": "string",
            "period": "string",
            "state": "string"
          },
          "id": "string",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].attributes.currency` | string |  |
| `data[].attributes.period` | string |  |
| `data[].attributes.state` | string |  |
| `data[].id` | string |  |
| `data[].type` | string |  |

## Native endpoint

Through the native Steady API, this operation is `GET /subscriptions/inactive` (base URL `https://steadyhq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inactive-subscriptions.md) for the provider-specific parameters and requirements.

