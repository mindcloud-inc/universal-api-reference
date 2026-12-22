# BlackBaud: Search For A Constituent



```
POST https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/search-for-a-constituent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlackBaud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/search-for-a-constituent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/search-for-a-constituent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyName` | string | no | Last name for individuals or organization name for organizations. Example: `Last name or organization name`. |
| `firstName` | string | no | The constituent first name. Example: `First name`. |
| `lookupId` | string | no | The constituent lookup ID. Example: `Lookup ID`. |
| `emailAddress` | string | no | The constituent email address. Example: `name@example.org`. |
| `phoneNumber` | string | no | The constituent phone number. Example: `5551234567`. |
| `includeIndividuals` | boolean | no | Include individual constituents. Example: `true`. |
| `includeOrganizations` | boolean | no | Include organization constituents. Example: `true`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exactMatchOnly` | boolean | no | Match all criteria exactly. Example: `false`. |
| `includeDeceased` | boolean | no | Include deceased constituents. Example: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BlackBaud API returns.

## Native endpoint

Through the native BlackBaud API, this operation is `GET alt-conmg/constituents/search` (base URL `https://api.sky.blackbaud.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-for-a-constituent.md) for the provider-specific parameters and requirements.

