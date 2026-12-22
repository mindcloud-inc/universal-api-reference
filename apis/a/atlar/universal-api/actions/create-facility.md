# Atlar: Create facility

Creates a facility in Atlar.

```
POST https://connect.mindcloud.co/v2/universal/apps/atlar/actions/create-facility/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Atlar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atlar/actions/create-facility/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lender": "string",
    "borrowers[]": [
      "string"
    ],
    "commitmentAmount": {},
    "terms[]": [
      {}
    ],
    "timezone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/atlar/actions/create-facility/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lender": "string",
      "borrowers[]": ["string"],
      "commitmentAmount": {},
      "terms[]": [{}],
      "timezone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lender` | string<string> | yes |  |
| `borrowers[]` | array<string> | yes |  |
| `commitmentAmount` | object<string> | yes |  |
| `terms[]` | array<object> | yes |  |
| `timezone` | string<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "allowRollover": true,
      "borrowers": [
        {}
      ],
      "closed": true,
      "commitmentAmount": {},
      "created": "2026-05-07T12:00:00.000Z",
      "documents": [
        {}
      ],
      "drawdownAccountId": "string",
      "expiryDate": "2026-05-07T12:00:00.000Z",
      "externalId": "string",
      "feeSettlement": {},
      "feeTerms": {},
      "id": "string",
      "lender": "string",
      "organizationId": "string",
      "recalculatingSince": "2026-05-07T12:00:00.000Z",
      "terms": [
        {}
      ],
      "timezone": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string |  |
| `allowRollover` | boolean |  |
| `borrowers` | array<object> |  |
| `closed` | boolean |  |
| `commitmentAmount` | object |  |
| `created` | date |  |
| `documents` | array<object> |  |
| `drawdownAccountId` | string |  |
| `expiryDate` | date |  |
| `externalId` | string |  |
| `feeSettlement` | object |  |
| `feeTerms` | object |  |
| `id` | string |  |
| `lender` | string |  |
| `organizationId` | string |  |
| `recalculatingSince` | date |  |
| `terms` | array<object> |  |
| `timezone` | string |  |
| `updated` | date |  |
| `version` | number |  |

## Native endpoint

Through the native Atlar API, this operation is `POST /financial-data/v2beta/facilities` (base URL `https://api.atlar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-facility.md) for the provider-specific parameters and requirements.

