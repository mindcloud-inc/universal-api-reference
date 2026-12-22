# RAYNET CRM: Get Deal



```
POST https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-deal/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RAYNET CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-deal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessCaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-deal/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessCaseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessCaseId` | string | yes | Raynet deal identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "businessCasePhase": {
        "value": "string"
      },
      "businessCaseType": {
        "value": "string"
      },
      "code": "string",
      "company": {
        "id": 1,
        "name": "Ava Chen"
      },
      "currency": {
        "value": "string"
      },
      "description": "string",
      "estimatedValue": 1,
      "id": 1,
      "name": "Ava Chen",
      "owner": {
        "fullName": "Ava Chen",
        "id": 1
      },
      "probability": 1,
      "rowInfo": {
        "createdAt": "string",
        "createdBy": "string"
      },
      "securityLevel": {
        "name": "Ava Chen"
      },
      "status": "string",
      "totalAmount": 1,
      "totalAmountWithTax": 1,
      "validFrom": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessCasePhase.value` | string | Current deal phase. |
| `businessCaseType.value` | string | Deal type. |
| `code` | string | Deal code. |
| `company.id` | number | Linked company identifier. |
| `company.name` | string | Linked company name. |
| `currency.value` | string | Deal currency symbol. |
| `description` | string | Deal description. |
| `estimatedValue` | number | Estimated deal value. |
| `id` | number | Raynet deal identifier. |
| `name` | string | Deal name. |
| `owner.fullName` | string | Assigned owner full name. |
| `owner.id` | number | Assigned owner identifier. |
| `probability` | number | Winning probability percentage. |
| `rowInfo.createdAt` | string | Record creation timestamp. |
| `rowInfo.createdBy` | string | Record creator label. |
| `securityLevel.name` | string | Assigned security level name. |
| `status` | string | Deal lifecycle status. |
| `totalAmount` | number | Deal total amount. |
| `totalAmountWithTax` | number | Deal total amount including tax. |
| `validFrom` | date | Deal validity start date. |

## Native endpoint

Through the native RAYNET CRM API, this operation is `GET businessCase/:businessCaseId/` (base URL `https://app.raynetcrm.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-deal.md) for the provider-specific parameters and requirements.

