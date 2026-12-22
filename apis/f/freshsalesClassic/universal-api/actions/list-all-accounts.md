# Freshsales Classic: List All Accounts

Retrieves accounts from a Freshsales Classic view.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "viewId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-all-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "viewId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number to return for the selected account view. |
| `viewId` | number | yes | The account view ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annualRevenue": 1,
      "city": "string",
      "country": "string",
      "id": 1,
      "name": "Ava Chen",
      "numberOfEmployees": 1,
      "openDealsAmount": "string",
      "openDealsCount": 1,
      "phone": "string",
      "state": "string",
      "tags": [
        "string"
      ],
      "website": "string",
      "wonDealsAmount": "string",
      "wonDealsCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annualRevenue` | number |  |
| `city` | string |  |
| `country` | string |  |
| `id` | number |  |
| `name` | string |  |
| `numberOfEmployees` | number |  |
| `openDealsAmount` | string |  |
| `openDealsCount` | number |  |
| `phone` | string |  |
| `state` | string |  |
| `tags` | array<string> |  |
| `website` | string |  |
| `wonDealsAmount` | string |  |
| `wonDealsCount` | number |  |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /sales_accounts/view/:viewId` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-accounts.md) for the provider-specific parameters and requirements.

