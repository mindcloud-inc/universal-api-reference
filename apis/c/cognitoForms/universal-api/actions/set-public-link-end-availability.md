# Cognito Forms: Set Public Link End Availability



```
POST https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/set-public-link-end-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cognito Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/set-public-link-end-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "end": "2026-12-31T23:59:59Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/set-public-link-end-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "end": "2026-12-31T23:59:59Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The Form ID |
| `end` | date | yes | Availability end date Example: `2026-12-31T23:59:59Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availabilityEnd": "2026-05-07T12:00:00.000Z",
      "availabilityStart": "2026-05-07T12:00:00.000Z",
      "notAvailableMessage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availabilityEnd` | date | Form availability end |
| `availabilityStart` | date | Form availability start |
| `notAvailableMessage` | string | Not available message |

## Native endpoint

Through the native Cognito Forms API, this operation is `POST /forms/:formId/public-link-availability` (base URL `https://www.cognitoforms.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-public-link-end-availability.md) for the provider-specific parameters and requirements.

