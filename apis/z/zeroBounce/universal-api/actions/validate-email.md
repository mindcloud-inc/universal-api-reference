# ZeroBounce: Validate Email

Retrieves email validation details from ZeroBounce.

```
POST https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/validate-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZeroBounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/validate-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zeroBounce/actions/validate-email/run', {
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
| `email` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ipAddress` | string | no |  |
| `timeout` | number | no |  |
| `activityData` | boolean | no |  |
| `verifyPlus` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": "string",
      "address": "string",
      "city": "string",
      "country": "string",
      "didYouMean": "string",
      "domain": "string",
      "domainAgeDays": "string",
      "firstname": "Ava",
      "freeEmail": true,
      "gender": "string",
      "lastname": "Chen",
      "mxFound": "string",
      "mxRecord": "string",
      "processedAt": "string",
      "region": "string",
      "smtpProvider": "string",
      "status": "string",
      "subStatus": "string",
      "zipcode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | string |  |
| `address` | string |  |
| `city` | string |  |
| `country` | string |  |
| `didYouMean` | string |  |
| `domain` | string |  |
| `domainAgeDays` | string |  |
| `firstname` | string |  |
| `freeEmail` | boolean |  |
| `gender` | string |  |
| `lastname` | string |  |
| `mxFound` | string |  |
| `mxRecord` | string |  |
| `processedAt` | string |  |
| `region` | string |  |
| `smtpProvider` | string |  |
| `status` | string |  |
| `subStatus` | string |  |
| `zipcode` | string |  |

## Native endpoint

Through the native ZeroBounce API, this operation is `GET /v2/validate` (base URL `https://api.zerobounce.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-email.md) for the provider-specific parameters and requirements.

