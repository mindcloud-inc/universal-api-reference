# ServiceTitan: Mark AP Credits as Exported

Marks the specified AP credits as exported in ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/mark-ap-credits-as-exported/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/mark-ap-credits-as-exported/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apCredits[].apCreditId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/mark-ap-credits-as-exported/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "apCredits[].apCreditId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apCredits[]` | array<object> | no |  |
| `apCredits[].apCreditId` | list<number> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apCreditId": 1,
      "errorMessage": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apCreditId` | number |  |
| `errorMessage` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `POST accounting/v2/tenant/{{credentials.tenant}}/ap-credits/markasexported` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/mark-ap-credits-as-exported.md) for the provider-specific parameters and requirements.

