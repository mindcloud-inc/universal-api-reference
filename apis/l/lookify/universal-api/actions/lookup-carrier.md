# Lookify: Lookup Carrier



```
POST https://connect.mindcloud.co/v2/universal/apps/lookify/actions/lookup-carrier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lookify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lookify/actions/lookup-carrier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lookify/actions/lookup-carrier/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nid` | string | yes | The phone number to search. |
| `country` | string | no | Optional country for the phone number search. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingPeriod": "string",
      "billingPeriodUsage": 1,
      "carrier": "string",
      "country": "string",
      "nid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingPeriod` | string | Billing period for the request usage, formatted as YYYY-MM. |
| `billingPeriodUsage` | number | Count of successful carrier lookups recorded for the billing period. |
| `carrier` | string | Carrier name returned for the phone number. |
| `country` | string | Country associated with the lookup result. |
| `nid` | string | Phone number identifier returned by Lookify. |

## Native endpoint

Through the native Lookify API, this operation is `POST /api/enterprise/carrier` (base URL `https://lookify.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-carrier.md) for the provider-specific parameters and requirements.

