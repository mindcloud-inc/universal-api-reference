# Tomba: Email Count

Retrieves the email count for a company in Tomba.

```
POST https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tomba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tomba/actions/email-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain to count email coverage for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "department": {
        "marketing": 1,
        "sales": 1
      },
      "generic_emails": 1,
      "personal_emails": 1,
      "seniority": {
        "executive": 1
      },
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `department.marketing` | number |  |
| `department.sales` | number |  |
| `generic_emails` | number |  |
| `personal_emails` | number |  |
| `seniority.executive` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Tomba API, this operation is `GET /email-count` (base URL `https://api.tomba.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/email-count.md) for the provider-specific parameters and requirements.

