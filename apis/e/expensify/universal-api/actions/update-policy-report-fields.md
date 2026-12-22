# Expensify: Update Policy Report Fields

Updates policy report fields in Expensify.

```
POST https://connect.mindcloud.co/v2/universal/apps/expensify/actions/update-policy-report-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expensify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expensify/actions/update-policy-report-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "policyId": "string",
    "mode": "merge",
    "reportFieldsJson": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expensify/actions/update-policy-report-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "policyId": "string",
      "mode": "merge",
      "reportFieldsJson": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `policyId` | string | yes | The Expensify policy ID to update. |
| `mode` | string | yes | Whether to merge or replace report fields. One of: `0`, `1`. Default: `merge`. |
| `reportFieldsJson` | string | yes | JSON array of report field objects, for example [{"name":"Cost Center","type":"dropdown","values":["A","B"]}]. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "responseCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `responseCode` | number |  |

## Native endpoint

Through the native Expensify API, this operation is `POST ExpensifyIntegrations` (base URL `https://integrations.expensify.com/Integration-Server/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-policy-report-fields.md) for the provider-specific parameters and requirements.

