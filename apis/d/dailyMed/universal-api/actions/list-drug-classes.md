# DailyMed: List Drug Classes

Retrieves drug classes from DailyMed.

```
POST https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-drug-classes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DailyMed `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-drug-classes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-drug-classes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `className` | string | no | Name of the drug class. |
| `drugClassCode` | string | no | Pharmacologic drug class code. |
| `uniiCode` | string | no | Unique Ingredient Identifier code. Default: `R16CO5Y76E`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `drugClassCodingSystem` | string | no | Coding system for the drug class code. |
| `classCodeType` | string | no | Drug class type: all, epc, moa, pe, or ci. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "codingSystem": "string",
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Drug class code. |
| `codingSystem` | string | Coding system for the drug class code. |
| `name` | string | Drug class name. |
| `type` | string | Drug class type. |

## Native endpoint

Through the native DailyMed API, this operation is `GET /drugclasses.json` (base URL `https://dailymed.nlm.nih.gov/dailymed/services/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-drug-classes.md) for the provider-specific parameters and requirements.

