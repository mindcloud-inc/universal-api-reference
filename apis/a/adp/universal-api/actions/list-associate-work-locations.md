# ADP: List Associate Work Locations

Associate Work Locations

```
POST https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-associate-work-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ADP `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-associate-work-locations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adp/actions/list-associate-work-locations/run', {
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
| `filter` | string | no | **Examples:** - /mobileUserAccounts/associateOID eq 'G4O73G9Z62SL2NFM' - /mobileUserAccounts/organizationOID eq 'ABCDEFGH' - /mobileUserAccounts/accountStatusCode eq 'STATCODE' - /mobileUserAccounts/personName/givenName eq 'John' - /mobileUserAccounts/personName/familyName1 eq 'Smith' - /mobileUserAccounts/birthDate eq '01-01-1970' |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ADP API returns.

## Native endpoint

Through the native ADP API, this operation is `GET /hcm/v1/validation-tables/associate-work-locations` (base URL `https://api.adp.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-associate-work-locations.md) for the provider-specific parameters and requirements.

