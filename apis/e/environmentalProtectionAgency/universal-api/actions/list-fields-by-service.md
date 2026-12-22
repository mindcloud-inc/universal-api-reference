# Environmental Protection Agency: List Fields By Service

Retrieves field definitions for a selected EPA AQS service.

```
POST https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-fields-by-service/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Environmental Protection Agency `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-fields-by-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "service": "sampleData"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-fields-by-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "service": "sampleData"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `service` | string | yes | EPA AQS service name to return field definitions for, such as sampleData or list. Example: `sampleData`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "field_description": "string",
      "field_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `field_description` | string | EPA field definition. |
| `field_name` | string | Response field name. |

## Native endpoint

Through the native Environmental Protection Agency API, this operation is `GET /metaData/fieldsByService` (base URL `https://aqs.epa.gov/data/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fields-by-service.md) for the provider-specific parameters and requirements.

