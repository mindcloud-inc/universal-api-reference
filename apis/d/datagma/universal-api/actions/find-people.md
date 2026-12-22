# Datagma: Find People

Finds people in Datagma by company and job title.

```
POST https://connect.mindcloud.co/v2/universal/apps/datagma/actions/find-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datagma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datagma/actions/find-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datagma/actions/find-people/run', {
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
| `current_job_title` | string | no | Job title or title pattern to search for within the target company. |
| `domain` | string | no | Company domain used as the company input. |
| `countries` | string | no | Country filter in minimal letters, if you want to narrow the result set. |
| `fuzzy` | string | no | Set to true to broaden matching beyond exact job-title matches. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "employees": [
        {}
      ],
      "listOfInvalidDataInput": [
        "string"
      ],
      "listOfValidLinkedInId": [
        "https://example.com"
      ],
      "transferData": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `employees` | array<object> |  |
| `listOfInvalidDataInput` | array<string> |  |
| `listOfValidLinkedInId` | array<string> |  |
| `transferData` | array<object> |  |

## Native endpoint

Through the native Datagma API, this operation is `GET /v1/find_people` (base URL `https://gateway.datagma.net/api/ingress`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-people.md) for the provider-specific parameters and requirements.

