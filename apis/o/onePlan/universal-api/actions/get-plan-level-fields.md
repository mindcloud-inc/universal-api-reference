# OnePlan: Get Plan Level Fields

Retrieves plan-level fields from OnePlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-plan-level-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnePlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-plan-level-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-plan-level-fields/run', {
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
| `HideSystem` | string | no | Optional flag to hide system fields. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AIEnabled": true,
      "AllowAdditions": true,
      "Choices": {},
      "ColumnAggregate": 1,
      "ColumnType": 1,
      "Decimals": 1,
      "DefaultValue": "string",
      "Description": "string",
      "DisplayName": "Ava Chen",
      "Function": 1,
      "Hidden": true,
      "Id": "string",
      "InternalName": "Ava Chen",
      "Locked": true,
      "MaxValue": 1,
      "MinValue": 1,
      "MultiLine": true,
      "Order": 1,
      "ParentFilterField": "string",
      "Percentage": true,
      "PlanTypeId": "string",
      "ReadOnly": true,
      "Required": true,
      "RollupAggregate": 1,
      "RollupWorkType": "string",
      "ShowInQuickStart": true,
      "System": true,
      "WriteablePlanTypes": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AIEnabled` | boolean |  |
| `AllowAdditions` | boolean |  |
| `Choices` | object |  |
| `ColumnAggregate` | number |  |
| `ColumnType` | number |  |
| `Decimals` | number |  |
| `DefaultValue` | string |  |
| `Description` | string |  |
| `DisplayName` | string |  |
| `Function` | number |  |
| `Hidden` | boolean |  |
| `Id` | string |  |
| `InternalName` | string |  |
| `Locked` | boolean |  |
| `MaxValue` | number |  |
| `MinValue` | number |  |
| `MultiLine` | boolean |  |
| `Order` | number |  |
| `ParentFilterField` | string |  |
| `Percentage` | boolean |  |
| `PlanTypeId` | string |  |
| `ReadOnly` | boolean |  |
| `Required` | boolean |  |
| `RollupAggregate` | number |  |
| `RollupWorkType` | string |  |
| `ShowInQuickStart` | boolean |  |
| `System` | boolean |  |
| `WriteablePlanTypes` | array<string> |  |

## Native endpoint

Through the native OnePlan API, this operation is `GET /workplan/fields` (base URL `https://my.oneplan.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-plan-level-fields.md) for the provider-specific parameters and requirements.

