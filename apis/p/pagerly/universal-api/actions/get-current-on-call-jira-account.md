# Pagerly: Get Current On-Call Jira Account

Retrieves the current on-call Jira account from Pagerly.

```
POST https://connect.mindcloud.co/v2/universal/apps/pagerly/actions/get-current-on-call-jira-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pagerly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagerly/actions/get-current-on-call-jira-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamName": "Select a Pagerly team"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagerly/actions/get-current-on-call-jira-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamName": "Select a Pagerly team"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamName` | string | yes | Exact Pagerly team name to resolve to a Jira accountId. Example: `Select a Pagerly team`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | Jira account id for the current on-call user. |

## Native endpoint

Through the native Pagerly API, this operation is `GET /o/currentusersforjira` (base URL `https://api.pagerly.io/pagerly`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-on-call-jira-account.md) for the provider-specific parameters and requirements.

