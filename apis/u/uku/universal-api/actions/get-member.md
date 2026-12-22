# Uku: Get Member

Retrieves a member from Uku.

```
POST https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uku `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "memberId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uku/actions/get-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "memberId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `memberId` | string | yes | Uku member ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address_city": "string",
      "address_country_code": "string",
      "avatar": "string",
      "avatar_fullsize": "string",
      "birthday": "string",
      "created_at": "string",
      "email": "ava@example.com",
      "group_ids": [
        1
      ],
      "id": 1,
      "initials": "string",
      "locale_code": "string",
      "name": "Ava Chen",
      "phone": "string",
      "region_code": "string",
      "status": "string",
      "surname": "Ava Chen",
      "timezone": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address_city` | string |  |
| `address_country_code` | string |  |
| `avatar` | string |  |
| `avatar_fullsize` | string |  |
| `birthday` | string |  |
| `created_at` | string |  |
| `email` | string |  |
| `group_ids` | array<number> |  |
| `id` | number |  |
| `initials` | string |  |
| `locale_code` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `region_code` | string |  |
| `status` | string |  |
| `surname` | string |  |
| `timezone` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Uku API, this operation is `GET /members/:memberId` (base URL `https://app.getuku.com/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member.md) for the provider-specific parameters and requirements.

