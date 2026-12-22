# RAYNET CRM: List Deals



```
POST https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-deals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RAYNET CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-deals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/list-deals/run', {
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
        "createdAt": "string"
      },
      "securityLevel": {
        "name": "Ava Chen"
      },
      "status": "string",
      "totalAmount": 1,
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
| `securityLevel.name` | string | Assigned security level name. |
| `status` | string | Deal lifecycle status. |
| `totalAmount` | number | Deal total amount. |
| `validFrom` | date | Deal validity start date. |

## Native endpoint

Through the native RAYNET CRM API, this operation is `GET businessCase/` (base URL `https://app.raynetcrm.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deals.md) for the provider-specific parameters and requirements.

