# Survicate: Delete Personal Data By Email

Deletes personal data by email from Survicate.

```
POST https://connect.mindcloud.co/v2/universal/apps/survicate/actions/delete-personal-data-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Survicate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survicate/actions/delete-personal-data-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/survicate/actions/delete-personal-data-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The email address for which to delete all associated data. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "result": {
        "deleted_insights_hub": 1,
        "deleted_respondents": 1,
        "total_deleted": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Confirmation message about the deletion result. |
| `result.deleted_insights_hub` | number | Number of deleted Insights Hub records. |
| `result.deleted_respondents` | number | Number of deleted Survicate respondent-related records. |
| `result.total_deleted` | number | Total number of deleted records across services. |

## Native endpoint

Through the native Survicate API, this operation is `DELETE /personal-data` (base URL `https://data-api.survicate.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-personal-data-by-email.md) for the provider-specific parameters and requirements.

