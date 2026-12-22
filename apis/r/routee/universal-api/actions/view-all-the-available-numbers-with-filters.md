# Routee: View all the available numbers with filters

Retrieves all the available numbers with filters from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-all-the-available-numbers-with-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-all-the-available-numbers-with-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fieldName": "Ava Chen",
    "searchTerm": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-all-the-available-numbers-with-filters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fieldName": "Ava Chen",
      "searchTerm": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | The page number to retrieve, default value is 0 (meaning the first page) |
| `size` | number | no | The number of items to retrieve, default value is 20. |
| `sort` | string | no | The field name that will be used to sort the results. |
| `fieldName` | string | yes | The name of the field to filter. Available values are: **country** (required), **msisdn**, **service**, **areaCode** *(Works for the countries US and Canada only)* and **type** ("VLN" or "TOLL_FREE", *Works for the countries US and Canada only).* |
| `searchTerm` | string | yes | The exact value that the specified field must match. |
| `searchOperator` | string | no | Optional: The operator upon which the search operation will be executed. Possible values: 'is', 'contains', 'starts_with', 'ends_with'. If missing defaults to 'is'. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        [
          {}
        ]
      ],
      "first": true,
      "last": true,
      "number": 1,
      "numberOfElements": 1,
      "size": 1,
      "totalElements": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content[]` | array<object> |  |
| `content[].activationCosts` | object |  |
| `content[].activationCosts.currency` | string |  |
| `content[].activationCosts.price` | number |  |
| `content[].chargeInterval` | number |  |
| `content[].country` | string |  |
| `content[].inboundCosts[]` | array<object> |  |
| `content[].inboundCosts[].currency` | string |  |
| `content[].inboundCosts[].price` | number |  |
| `content[].inboundCosts[].service` | string |  |
| `content[].monthlyCosts` | object |  |
| `content[].monthlyCosts.currency` | string |  |
| `content[].monthlyCosts.price` | number |  |
| `content[].msisdn` | string |  |
| `content[].services[]` | array<string> |  |
| `content[].tollFree` | boolean |  |
| `first` | boolean |  |
| `last` | boolean |  |
| `number` | number |  |
| `numberOfElements` | number |  |
| `size` | number |  |
| `totalElements` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Routee API, this operation is `POST /numbers/available/search` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-all-the-available-numbers-with-filters.md) for the provider-specific parameters and requirements.

