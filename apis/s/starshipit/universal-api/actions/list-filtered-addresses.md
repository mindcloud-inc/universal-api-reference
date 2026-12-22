# Starshipit: List Filtered Addresses



```
POST https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-filtered-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Starshipit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-filtered-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starshipit/actions/list-filtered-addresses/run', {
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
| `page` | number | no | Which page of the address book to return |
| `pageSize` | number | no | Number of records per page |
| `sort` | string | no | Sort by column. Available values: None, Name, Company, Street, Suburb, PostCode, City, State, Country, Code, Phone, Email |
| `sortDirection` | string | no | Sort direction for the sort column. Available values: None, Ascending, Descending |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {
          "building": "string",
          "city": "string",
          "code": "string",
          "company": "string",
          "country": "string",
          "email": "ava@example.com",
          "id": 1,
          "name": "Ava Chen",
          "postCode": "string",
          "state": "string",
          "street": "string",
          "suburb": "string",
          "telephone": "string"
        }
      ],
      "success": true,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses` | array<object> |  |
| `addresses[].building` | string |  |
| `addresses[].city` | string |  |
| `addresses[].code` | string |  |
| `addresses[].company` | string |  |
| `addresses[].country` | string |  |
| `addresses[].email` | string |  |
| `addresses[].id` | number |  |
| `addresses[].name` | string |  |
| `addresses[].postCode` | string |  |
| `addresses[].state` | string |  |
| `addresses[].street` | string |  |
| `addresses[].suburb` | string |  |
| `addresses[].telephone` | string |  |
| `success` | boolean |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Starshipit API, this operation is `GET /addressbook/filtered` (base URL `https://api.starshipit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-filtered-addresses.md) for the provider-specific parameters and requirements.

