# SigParser: Get Contact-to-Company Interaction Graph



```
POST https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/get-contact-to-company-interaction-graph/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigParser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/get-contact-to-company-interaction-graph/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactEmail": "ava@example.com",
    "relatedCompanyDomain": "string",
    "startDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/get-contact-to-company-interaction-graph/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactEmail": "ava@example.com",
      "relatedCompanyDomain": "string",
      "startDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactEmail` | string | yes | Email address of the primary contact. |
| `relatedCompanyDomain` | string | yes | Domain of the related company. |
| `startDate` | date | yes | Start date of the interactions. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SigParser API returns.

## Native endpoint

Through the native SigParser API, this operation is `POST /api/Contacts/CompaniesGraph` (base URL `https://ipaas.sigparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-to-company-interaction-graph.md) for the provider-specific parameters and requirements.

