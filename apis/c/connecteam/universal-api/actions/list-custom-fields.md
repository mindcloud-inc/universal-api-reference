# Connecteam: List Custom Fields

Retrieves all custom fields associated with the account. Optionally, filter the results by categories, names, types, or custom field IDs.

```
POST https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-custom-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Connecteam `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-custom-fields/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-custom-fields/run', {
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
| `customFieldIds` | array<number> | no | Accepts multiple values as an array. |
| `categoryIds` | array<number> | no | Accepts multiple values as an array. |
| `customFieldTypes` | array<string> | no | Accepts multiple values as an array. |
| `customFieldNames` | array<string> | no | Accepts multiple values as an array. |
| `limit` | number | no | Default: `10`. |
| `offset` | number | no | Default: `0`. |
| `sort` | string | no |  |
| `order` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryId": 1,
      "dropdownOptions": [
        {
          "id": 1,
          "isDeleted": true,
          "isDisabled": true,
          "value": "string"
        }
      ],
      "id": 1,
      "isEditableForAllAdmins": true,
      "isEditableForUsers": true,
      "isMultiSelect": true,
      "isRequired": true,
      "isVisibleToAllAdmins": true,
      "isVisibleToUsers": true,
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryId` | number |  |
| `dropdownOptions[].id` | number |  |
| `dropdownOptions[].isDeleted` | boolean |  |
| `dropdownOptions[].isDisabled` | boolean |  |
| `dropdownOptions[].value` | string |  |
| `id` | number |  |
| `isEditableForAllAdmins` | boolean |  |
| `isEditableForUsers` | boolean |  |
| `isMultiSelect` | boolean |  |
| `isRequired` | boolean |  |
| `isVisibleToAllAdmins` | boolean |  |
| `isVisibleToUsers` | boolean |  |
| `name` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Connecteam API, this operation is `GET /users/v1/custom-fields` (base URL `https://api.connecteam.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-custom-fields.md) for the provider-specific parameters and requirements.

