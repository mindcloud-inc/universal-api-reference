# Canny: Create Category

Creates a new category in Canny.

```
POST https://connect.mindcloud.co/v2/universal/apps/canny/actions/create-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Canny `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canny/actions/create-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "boardID": "string",
    "name": "Ava Chen",
    "subscribeAdmins": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/canny/actions/create-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "boardID": "string",
      "name": "Ava Chen",
      "subscribeAdmins": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `boardID` | string | yes |  |
| `name` | string | yes |  |
| `parentID` | string | no |  |
| `subscribeAdmins` | boolean | yes |  |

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
| `id` | string |  |

## Native endpoint

Through the native Canny API, this operation is `POST /v1/categories/create` (base URL `https://canny.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-category.md) for the provider-specific parameters and requirements.

