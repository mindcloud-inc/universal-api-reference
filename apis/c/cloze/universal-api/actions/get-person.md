# Cloze: Get Person

Retrieves a person from Cloze.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloze/actions/get-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloze/actions/get-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uniqueid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloze/actions/get-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uniqueid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `team` | boolean | no | Retrieve the team relation instead of the local relation. |
| `uniqueid` | string | yes | Person unique identifier such as email address, mobile phone number, or social identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorcode": 1,
      "person": {
        "assignee": "string",
        "direct": "string",
        "first": "string",
        "last": "string",
        "name": "Ava Chen",
        "segment": "string",
        "stage": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorcode` | number | Error code. 0 means success |
| `person` | object | Returned person record |
| `person.assignee` | string | Assignee email |
| `person.direct` | string | Direct identifier |
| `person.first` | string | First name |
| `person.last` | string | Last name |
| `person.name` | string | Full name |
| `person.segment` | string | Segment |
| `person.stage` | string | Stage |

## Native endpoint

Through the native Cloze API, this operation is `GET /v1/people/get` (base URL `https://api.cloze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person.md) for the provider-specific parameters and requirements.

