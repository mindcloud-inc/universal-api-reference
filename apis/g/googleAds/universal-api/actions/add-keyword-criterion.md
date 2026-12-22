# Google Ads: Add Keyword Criterion

Creates a keyword criterion in Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/add-keyword-criterion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/add-keyword-criterion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "operations[].create.adGroup": "string",
    "operations[].create.keyword.matchType": "BROAD",
    "operations[].create.keyword.text": "string",
    "operations[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/add-keyword-criterion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "operations[].create.adGroup": "string",
      "operations[].create.keyword.matchType": "BROAD",
      "operations[].create.keyword.text": "string",
      "operations[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list | yes | Example: `1234567890`. |
| `operations[].create.adGroup` | string | yes |  |
| `operations[].create.cpcBidMicros` | number | no |  |
| `operations[].create.keyword.matchType` | list | yes | One of: `BROAD`, `EXACT`, `PHRASE`, `UNKNOWN`, `UNSPECIFIED`. |
| `operations[].create.keyword.text` | string | yes |  |
| `operations[].create.status` | list | no | One of: `ENABLED`, `PAUSED`, `REMOVED`, `UNKNOWN`, `UNSPECIFIED`. |
| `operations[]` | array<object> | yes |  |
| `operations[].create` | object | no |  |
| `operations[].create.keyword` | object | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `partialFailure` | boolean | no | Default: `false`. |
| `responseContentType` | list | no | One of: `MUTABLE_RESOURCE`, `RESOURCE_NAME_ONLY`, `UNSPECIFIED`. Default: `RESOURCE_NAME_ONLY`. |
| `validateOnly` | boolean | no | Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "resourceName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `resourceName` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/adGroupCriteria:mutate` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-keyword-criterion.md) for the provider-specific parameters and requirements.

