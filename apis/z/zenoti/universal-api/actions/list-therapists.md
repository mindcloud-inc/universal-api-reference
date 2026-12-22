# Zenoti: List Therapists



```
POST https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-therapists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenoti `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-therapists/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-therapists/run', {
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
| `centerId` | list | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "catalogInfo": {
        "displayName": "Ava Chen",
        "isCatalogEnabled": true
      },
      "code": "string",
      "id": "string",
      "jobInfo": {
        "id": "string",
        "name": "Ava Chen"
      },
      "personalInfo": {
        "firstName": "Ava",
        "gender": 1,
        "lastName": "Chen",
        "name": "Ava Chen",
        "nickName": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `catalogInfo.displayName` | string |  |
| `catalogInfo.isCatalogEnabled` | boolean |  |
| `code` | string |  |
| `id` | string |  |
| `jobInfo.id` | string |  |
| `jobInfo.name` | string |  |
| `personalInfo.firstName` | string |  |
| `personalInfo.gender` | number |  |
| `personalInfo.lastName` | string |  |
| `personalInfo.name` | string |  |
| `personalInfo.nickName` | string |  |

## Native endpoint

Through the native Zenoti API, this operation is `GET centers/:centerId/therapists` (base URL `https://api.zenoti.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-therapists.md) for the provider-specific parameters and requirements.

