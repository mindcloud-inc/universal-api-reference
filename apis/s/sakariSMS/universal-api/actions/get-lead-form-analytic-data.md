# Sakari SMS: Get Lead Form Analytic Data

Retrieves lead form analytics from Sakari SMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/get-lead-form-analytic-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sakari SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/get-lead-form-analytic-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sakariSMS/actions/get-lead-form-analytic-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes |  |
| `start` | string | no | General search term that specifies start date |
| `end` | string | no | General search term that specifies end date |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversions": 1,
      "data": {
        "data": [
          {
            "conversions": 1,
            "date": "string",
            "impressions": 1
          }
        ]
      },
      "impressions": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversions` | number |  |
| `data` | array<object> |  |
| `data.data[].conversions` | number |  |
| `data.data[].date` | string |  |
| `data.data[].impressions` | number |  |
| `impressions` | number |  |

## Native endpoint

Through the native Sakari SMS API, this operation is `GET /v1/accounts/:accountId/forms/:formId/analytics` (base URL `https://api.sakari.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead-form-analytic-data.md) for the provider-specific parameters and requirements.

