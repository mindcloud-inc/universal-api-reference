# ZeroBounce: Validate Email Batch

Finds email validation results in ZeroBounce by batch request.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/validate-email-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZeroBounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/validate-email-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailBatch[]": [
      {}
    ],
    "emailBatch[].emailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/validate-email-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailBatch[]": [{}],
      "emailBatch[].emailAddress": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailBatch[]` | array<object> | yes |  |
| `emailBatch[].emailAddress` | string | yes | Email address for one batch validation item. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timeout` | number | no |  |
| `activityData` | boolean | no |  |
| `verifyPlus` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emailBatch": [
        {}
      ],
      "errors": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailBatch` | array<object> | Validated email results returned by ZeroBounce for the submitted batch. |
| `errors` | array<object> | Errors encountered during batch validation, if any. |

## Native endpoint

Through the native ZeroBounce API, this operation is `POST /v2/validatebatch` (base URL `https://api.zerobounce.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-email-batch.md) for the provider-specific parameters and requirements.

