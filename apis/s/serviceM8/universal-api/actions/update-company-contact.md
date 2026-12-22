# ServiceM8: Update Company Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/update-company-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceM8 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/update-company-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "550e8400-e29b-41d4-a716-446655440000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceM8/actions/update-company-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "550e8400-e29b-41d4-a716-446655440000"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | Example: `550e8400-e29b-41d4-a716-446655440000`. |
| `companyUuid` | string | no | Example: `550e8400-e29b-41d4-a716-446655440000`. |
| `first` | string | no |  |
| `last` | string | no |  |
| `phone` | string | no | Example: `+1 555 123 4567`. |
| `mobile` | string | no | Example: `+1 555 123 4567`. |
| `email` | string | no | Example: `name@example.com`. |
| `type` | string | no |  |
| `isPrimaryContact` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "recordUuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `recordUuid` | string | UUID of the updated company contact. |

## Native endpoint

Through the native ServiceM8 API, this operation is `POST /api_1.0/companycontact/:uuid.json` (base URL `https://api.servicem8.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-company-contact.md) for the provider-specific parameters and requirements.

