# Rentman: Get Crew



```
POST https://connect.mindcloud.co/v2/universal/apps/rentman/actions/get-crew/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rentman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/get-crew/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentman/actions/get-crew/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric Rentman crew identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "avatar": "string",
      "bank": "string",
      "city": "string",
      "coc_code": "string",
      "company_name": "Ava Chen",
      "contract": 1,
      "contract_date": "2026-05-07T12:00:00.000Z",
      "country": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "custom": {},
      "default_warehouse": "string",
      "displayname": "Ava Chen",
      "email": "ava@example.com",
      "external_reference": "string",
      "firstname": "Ava",
      "folder": "string",
      "housenumber": "string",
      "id": 1,
      "lastname": "Chen",
      "middle_name": "Ava Chen",
      "modified": "2026-05-07T12:00:00.000Z",
      "phone": "string",
      "postal_code": "string",
      "street": "string",
      "tags": "string",
      "updateHash": "string",
      "vat_code": "string",
      "vt_fullname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `avatar` | string |  |
| `bank` | string |  |
| `city` | string |  |
| `coc_code` | string |  |
| `company_name` | string |  |
| `contract` | number |  |
| `contract_date` | date |  |
| `country` | string |  |
| `created` | date |  |
| `custom` | object |  |
| `default_warehouse` | string |  |
| `displayname` | string |  |
| `email` | string |  |
| `external_reference` | string |  |
| `firstname` | string |  |
| `folder` | string |  |
| `housenumber` | string |  |
| `id` | number |  |
| `lastname` | string |  |
| `middle_name` | string |  |
| `modified` | date |  |
| `phone` | string |  |
| `postal_code` | string |  |
| `street` | string |  |
| `tags` | string |  |
| `updateHash` | string |  |
| `vat_code` | string |  |
| `vt_fullname` | string |  |

## Native endpoint

Through the native Rentman API, this operation is `GET /crew/:id` (base URL `https://api.rentman.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-crew.md) for the provider-specific parameters and requirements.

