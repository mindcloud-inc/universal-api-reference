# Survalyzer: List Opt-Outs



```
POST https://connect.mindcloud.co/v2/universal/apps/survalyzer/actions/list-opt-outs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Survalyzer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survalyzer/actions/list-opt-outs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/survalyzer/actions/list-opt-outs/run', {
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
| `conditionOperator` | string | no | Comparison operator used by the provider filter. |
| `conditionType` | string | no | Provider filter object type to search. |
| `conjunction` | string | no | How multiple filters should be combined. |
| `identifier` | string | no | Field identifier used in the filter. |
| `page` | string | no | 1-based results page number. |
| `pageSize` | string | no | Maximum number of records to return. |
| `panelId` | string | no | Optional panel scope for the opt-out list. |
| `value` | string | no | Filter comparison value. |
| `workspaceId` | string | no | Workspace scope for the opt-out list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorCode": "string",
      "errorMessage": "string",
      "isSuccess": true,
      "optOutItems": [
        {
          "email": "ava@example.com",
          "id": 1,
          "optOutAt": "2026-05-07T12:00:00.000Z",
          "optOutBy": "string",
          "phone": 1
        }
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorCode` | string |  |
| `errorMessage` | string |  |
| `isSuccess` | boolean |  |
| `optOutItems` | array<object> |  |
| `optOutItems[].email` | string |  |
| `optOutItems[].id` | number |  |
| `optOutItems[].optOutAt` | date |  |
| `optOutItems[].optOutBy` | string |  |
| `optOutItems[].phone` | number |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Survalyzer API, this operation is `POST /publicapi/Distribute/v3/ReadOptOutList` (base URL `https://api.survalyzer-eu.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-opt-outs.md) for the provider-specific parameters and requirements.

