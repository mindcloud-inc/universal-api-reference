# Weberlo: List Persons

Retrieves a list of persons from Weberlo.

```
POST https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/list-persons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weberlo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/list-persons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2026-04-01T00:00:00Z",
    "endDate": "2026-04-03T00:00:00Z",
    "type": "lead"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/list-persons/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "2026-04-01T00:00:00Z",
      "endDate": "2026-04-03T00:00:00Z",
      "type": "lead"
    },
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
| `startDate` | string | yes | Start of the person search window. Example: `2026-04-01T00:00:00Z`. |
| `endDate` | string | yes | End of the person search window. Example: `2026-04-03T00:00:00Z`. |
| `type` | string | yes | Person type, for example lead. Example: `lead`. |
| `email` | string | no | Filter by email. Example: `wizard-stage3+lead@example.com`. |
| `firstName` | string | no | Filter by first name. Example: `Avery`. |
| `lastName` | string | no | Filter by last name. Example: `Lopez`. |
| `name` | string | no | Filter by full name. Example: `Avery Lopez`. |
| `phone` | string | no | Filter by phone. Example: `928002271555`. |
| `countryCode` | string | no | Filter by country code. Example: `US`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Weberlo API returns.

## Native endpoint

Through the native Weberlo API, this operation is `POST /person/list` (base URL `https://connect.weberlo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-persons.md) for the provider-specific parameters and requirements.

