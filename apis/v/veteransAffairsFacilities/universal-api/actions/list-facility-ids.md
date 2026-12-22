# Veterans Affairs Facilities: List Facility IDs

Retrieves VA facility IDs by facility type.

```
POST https://connect.mindcloud.co/v2/universal/apps/veteransAffairsFacilities/actions/list-facility-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veterans Affairs Facilities `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veteransAffairsFacilities/actions/list-facility-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veteransAffairsFacilities/actions/list-facility-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | list | no | Optional facility type filter. One of: `benefits`, `cemetery`, `health`, `vet_center`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | VA facility ID. |

## Native endpoint

Through the native Veterans Affairs Facilities API, this operation is `GET /ids` (base URL `https://sandbox-api.va.gov/services/va_facilities/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-facility-ids.md) for the provider-specific parameters and requirements.

