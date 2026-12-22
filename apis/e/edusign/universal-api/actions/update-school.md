# Edusign: Update School

Updates your school details in Edusign.

```
POST https://connect.mindcloud.co/v2/universal/apps/edusign/actions/update-school/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Edusign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edusign/actions/update-school/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "school": {},
    "school.name": "Ava Chen",
    "school.logo": "string",
    "school.streetAddress": "string",
    "school.city": "string",
    "school.postalcode": "string",
    "school.country": "string",
    "school.phone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edusign/actions/update-school/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "school": {},
      "school.name": "Ava Chen",
      "school.logo": "string",
      "school.streetAddress": "string",
      "school.city": "string",
      "school.postalcode": "string",
      "school.country": "string",
      "school.phone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `school` | object | yes |  |
| `school.name` | string | yes | School name |
| `school.logo` | string | yes | School logo |
| `school.streetAddress` | string | yes | School street address |
| `school.city` | string | yes | School city |
| `school.postalcode` | string | yes | School postal code |
| `school.country` | string | yes | School country |
| `school.phone` | string | yes | School phone |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `school.logos[]` | array<object> | no |  |
| `school.logos[]` | array<object> | no |  |
| `school.logos[]` | array<object> | no |  |
| `school.webhooks[]` | array<object> | no |  |
| `school.webhooks[]` | array<object> | no |  |
| `school.webhooks[]` | array<object> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native Edusign API, this operation is `PATCH /v1/school` (base URL `https://ext.edusign.fr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-school.md) for the provider-specific parameters and requirements.

