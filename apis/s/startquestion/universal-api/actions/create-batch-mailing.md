# Startquestion: Create Batch Mailing

Creates a survey mailing from a respondent batch in Startquestion.

```
POST https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/create-batch-mailing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Startquestion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/create-batch-mailing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "string",
    "templateId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/startquestion/actions/create-batch-mailing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": "string",
      "templateId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | string | yes | Batch ID. |
| `templateId` | number | yes | Template ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mailing_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mailing_id` | string | Created batch mailing ID. |

## Native endpoint

Through the native Startquestion API, this operation is `POST /mailing/batch` (base URL `https://www.startquestion.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-batch-mailing.md) for the provider-specific parameters and requirements.

