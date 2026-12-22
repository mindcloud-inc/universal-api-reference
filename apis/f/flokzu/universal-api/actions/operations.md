# Flokzu: Operations



```
POST https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/operations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flokzu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/operations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "oper": "string",
    "elem_1": "string",
    "elem_2": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/operations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "oper": "string",
      "elem_1": "string",
      "elem_2": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `oper` | string | yes | Operation code from Flokzu docs: sum, concat, or contains. |
| `elem_1` | string | yes | First input element for the selected operation. |
| `elem_2` | string | yes | Second input element for the selected operation. |
| `elem_N` | string | no | Optional additional input element for the selected operation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | number | Result returned by the Flokzu Operations endpoint for the selected operation and inputs. |

## Native endpoint

Through the native Flokzu API, this operation is `POST /commons/MATH/operations` (base URL `https://app.flokzu.com/flokzuopenapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/operations.md) for the provider-specific parameters and requirements.

