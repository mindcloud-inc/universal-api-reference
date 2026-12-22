# Zenoti: List Services



```
POST https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenoti `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "centerId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-services/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "centerId": "string"
    },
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
| `centerId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additionalInfo": "string",
      "addOnsInfo": "string",
      "catalogInfo": "string",
      "code": "string",
      "description": "string",
      "duration": 1,
      "finishingServicesInfo": "string",
      "id": "string",
      "imagePaths": "string",
      "isCoupleService": true,
      "name": "Ava Chen",
      "parallelGroups": "string",
      "parallelServiceGroups": "string",
      "prerequisitesInfo": "string",
      "priceInfo": {
        "currencyId": 1,
        "demandGroupId": "string",
        "includeTax": true,
        "memberPrice": 1,
        "salePrice": 1,
        "ssg": "string",
        "taxId": "string"
      },
      "recoveryTime": 1,
      "variantsInfo": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalInfo` | string |  |
| `addOnsInfo` | string |  |
| `catalogInfo` | string |  |
| `code` | string |  |
| `description` | string |  |
| `duration` | number |  |
| `finishingServicesInfo` | string |  |
| `id` | string |  |
| `imagePaths` | string |  |
| `isCoupleService` | boolean |  |
| `name` | string |  |
| `parallelGroups` | string |  |
| `parallelServiceGroups` | string |  |
| `prerequisitesInfo` | string |  |
| `priceInfo.currencyId` | number |  |
| `priceInfo.demandGroupId` | string |  |
| `priceInfo.includeTax` | boolean |  |
| `priceInfo.memberPrice` | number |  |
| `priceInfo.salePrice` | number |  |
| `priceInfo.ssg` | string |  |
| `priceInfo.taxId` | string |  |
| `recoveryTime` | number |  |
| `variantsInfo` | string |  |

## Native endpoint

Through the native Zenoti API, this operation is `GET Centers/:centerId/services` (base URL `https://api.zenoti.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-services.md) for the provider-specific parameters and requirements.

