# OneSuite: Connect Person to Opportunity

Connects a person to an opportunity in OneSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/connect-person-to-opportunity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneSuite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/connect-person-to-opportunity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "peopleId": "cmo7gy9qu02s8bo05g4fdcwqw",
    "opportunityId": "cmo7gu3hd02rqbo05597qfnpk"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/connect-person-to-opportunity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "peopleId": "cmo7gy9qu02s8bo05g4fdcwqw",
      "opportunityId": "cmo7gu3hd02rqbo05597qfnpk"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `peopleId` | string | yes | People ID from the connect-people-to-opportunity docs. Example: `cmo7gy9qu02s8bo05g4fdcwqw`. |
| `opportunityId` | string | yes | Opportunity ID to connect to the person. Example: `cmo7gu3hd02rqbo05597qfnpk`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OneSuite API returns.

## Native endpoint

Through the native OneSuite API, this operation is `POST /v1/people/:people_id/opportunity` (base URL `https://api.onesuite.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/connect-person-to-opportunity.md) for the provider-specific parameters and requirements.

