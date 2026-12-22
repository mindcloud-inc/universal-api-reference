# Universe: Get Membership

Retrieves a specific membership from Universe.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-membership/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-membership/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query GetMembership($membershipId: ID!) {\n  membership(id: $membershipId) {\n    id\n    organizationName\n    state\n    allEvents\n    eventIds\n    listingIds\n    owner {\n      id\n      name\n      slug\n    }\n  }\n}",
    "variables": {
      "membershipId": "69bd3f0c22b4d6003c5b58f6"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-membership/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query GetMembership($membershipId: ID!) {\n  membership(id: $membershipId) {\n    id\n    organizationName\n    state\n    allEvents\n    eventIds\n    listingIds\n    owner {\n      id\n      name\n      slug\n    }\n  }\n}",
      "variables": {"membershipId":"69bd3f0c22b4d6003c5b58f6"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query document to execute for this action. Default: `query GetMembership($membershipId: ID!) {\n  membership(id: $membershipId) {\n    id\n    organizationName\n    state\n    allEvents\n    eventIds\n    listingIds\n    owner {\n      id\n      name\n      slug\n    }\n  }\n}`. |
| `variables` | object | yes | Optional GraphQL variables object for the membership query. Default: `{"membershipId":"69bd3f0c22b4d6003c5b58f6"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-membership.md) for the provider-specific parameters and requirements.

