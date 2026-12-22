# Survicate: List Respondent Attributes

Retrieves attributes for a specific Survicate respondent.

```
POST https://connect.mindcloud.co/v2/universal/apps/survicate/actions/list-respondent-attributes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Survicate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survicate/actions/list-respondent-attributes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "respondentUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/survicate/actions/list-respondent-attributes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "respondentUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `respondentUuid` | string | yes | The unique UUID of the respondent. |
| `start` | string | no | The attribute identifier used for paginated results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Name of the respondent attribute. |
| `value` | string | Value of the respondent attribute. |

## Native endpoint

Through the native Survicate API, this operation is `GET /respondents/:respondent_uuid/attributes` (base URL `https://data-api.survicate.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-respondent-attributes.md) for the provider-specific parameters and requirements.

