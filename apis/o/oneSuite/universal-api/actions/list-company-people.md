# OneSuite: List Company People

Retrieves a company's people from OneSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/list-company-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneSuite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/list-company-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "cmo7gu3gq02robo05g27zy4n0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/list-company-people/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "cmo7gu3gq02robo05g27zy4n0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | Company ID from the OneSuite company-people docs. Example: `cmo7gu3gq02robo05g27zy4n0`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OneSuite API returns.

## Native endpoint

Through the native OneSuite API, this operation is `GET /v1/companies/:company_id/people` (base URL `https://api.onesuite.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-people.md) for the provider-specific parameters and requirements.

