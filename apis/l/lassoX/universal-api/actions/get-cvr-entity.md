# Lasso X: Get CVR Entity

Retrieves a CVR entity from Lasso X by Lasso ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-cvr-entity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-cvr-entity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lasso_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/get-cvr-entity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lasso_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lasso_id` | string | yes | Lasso ID, for example CVR-1-34580820. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "address1": "string",
        "postalCode": 1,
        "postalDistrict": "string"
      },
      "alternateNames": [
        "Ava Chen"
      ],
      "cvr": 1,
      "email": "ava@example.com",
      "employees": {
        "count": 1
      },
      "form": {
        "code": 1,
        "shortDescription": "string"
      },
      "industry": {
        "code": "string",
        "text": "string"
      },
      "lassoId": "string",
      "lastStatusChange": "2026-05-07T12:00:00.000Z",
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "lifeTime": {
        "from": "2026-05-07T12:00:00.000Z",
        "to": "2026-05-07T12:00:00.000Z"
      },
      "name": "Ava Chen",
      "phone": "string",
      "productionUnits": [
        {
          "lassoId": "string",
          "pNumber": 1
        }
      ],
      "purpose": "string",
      "status": "string",
      "unitNumber": 1,
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.address1` | string |  |
| `address.postalCode` | number |  |
| `address.postalDistrict` | string |  |
| `alternateNames[]` | string |  |
| `cvr` | number |  |
| `email` | string |  |
| `employees.count` | number |  |
| `form.code` | number |  |
| `form.shortDescription` | string |  |
| `industry.code` | string |  |
| `industry.text` | string |  |
| `lassoId` | string |  |
| `lastStatusChange` | date |  |
| `lastUpdated` | date |  |
| `lifeTime.from` | date |  |
| `lifeTime.to` | date |  |
| `name` | string |  |
| `phone` | string |  |
| `productionUnits[].lassoId` | string |  |
| `productionUnits[].pNumber` | number |  |
| `purpose` | string |  |
| `status` | string |  |
| `unitNumber` | number |  |
| `website` | string |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /:lassoId` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cvr-entity.md) for the provider-specific parameters and requirements.

