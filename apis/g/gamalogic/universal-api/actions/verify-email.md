# Gamalogic: Verify Email



```
POST https://connect.mindcloud.co/v2/universal/apps/gamalogic/actions/verify-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gamalogic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gamalogic/actions/verify-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailId": "person@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gamalogic/actions/verify-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailId": "person@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailId` | string | yes | Email address to validate. Example: `person@example.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `speedRank` | number | no | Optional speed and accuracy setting. Defaults to 0; higher values are slower and more accurate. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "gamalogicEmailidVrfy": [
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
| `gamalogicEmailidVrfy` | array<object> | Email verification result rows returned by Gamalogic. |

## Native endpoint

Through the native Gamalogic API, this operation is `GET /emailvrf` (base URL `https://gamalogic.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-email.md) for the provider-specific parameters and requirements.

