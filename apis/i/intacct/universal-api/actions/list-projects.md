# Sage Intacct: List Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/intacct/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sage Intacct `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intacct/actions/list-projects/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intacct/actions/list-projects/run', {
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
| `filter[].filterfield` | string | no |  |
| `options[].caseinsensitive` | boolean | no |  |
| `filter[].filtertype` | list<string> | no |  |
| `filter[]` | array<object> | no |  |
| `filter[].filtervalue` | string | no |  |
| `docparid` | string | no |  |
| `entityID` | string | no |  |
| `options[]` | array | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "DESCRIPTION": {},
      "NAME": "Ava Chen",
      "PROJECTID": "string",
      "RECORDNO": "string",
      "STATUS": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `DESCRIPTION` | object |  |
| `NAME` | string |  |
| `PROJECTID` | string |  |
| `RECORDNO` | string |  |
| `STATUS` | string |  |

## Native endpoint

Through the native Sage Intacct API, this operation is `POST /` (base URL `https://api.intacct.com/ia/xml/xmlgw.phtml`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

