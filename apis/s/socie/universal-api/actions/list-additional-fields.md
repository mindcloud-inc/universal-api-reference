# Socie: List Additional Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-additional-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socie `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-additional-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socie/actions/list-additional-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of additional fields to return. |
| `skip` | number | no | Number of additional fields to skip before returning results. |
| `sort` | string | no | Sort fields in Socie format, for example orderNumber:asc. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isEditableByMember": true,
      "isMandatoryForMember": true,
      "isVisibleInApp": true,
      "name": "Ava Chen",
      "orderNumber": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the additional field was created in Socie. |
| `id` | string | The Socie additional field id. |
| `isEditableByMember` | boolean | Whether members can edit the field. |
| `isMandatoryForMember` | boolean | Whether members must fill in the field. |
| `isVisibleInApp` | boolean | Whether the field is visible in the Socie app. |
| `name` | string | The additional field name. |
| `orderNumber` | number | The display order for the field. |
| `type` | string | The Socie additional field type. |

## Native endpoint

Through the native Socie API, this operation is `GET /api/v1/additional_fields` (base URL `https://api.socie.nl`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-additional-fields.md) for the provider-specific parameters and requirements.

