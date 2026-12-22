# Dealfront: Get Website Tracking Script

Retrieves a website tracking script from Dealfront.

```
POST https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/get-website-tracking-script/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dealfront `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/get-website-tracking-script/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/get-website-tracking-script/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | ID of the account whose tracking script you want to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "scriptHash": "string",
        "scriptHtml": "string",
        "timezone": "string"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.scriptHash` | string |  |
| `attributes.scriptHtml` | string |  |
| `attributes.timezone` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Dealfront API, this operation is `GET /accounts/:account_id/website-tracking-script` (base URL `https://api.leadfeeder.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-website-tracking-script.md) for the provider-specific parameters and requirements.

