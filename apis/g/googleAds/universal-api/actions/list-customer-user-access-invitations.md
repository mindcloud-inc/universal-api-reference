# Google Ads: List Customer User Access Invitations

Retrieves customer user access invitations from Google Ads.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-user-access-invitations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Ads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-user-access-invitations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "1234567890",
    "query": "SELECT customer_user_access_invitation.invitation_id, customer_user_access_invitation.email_address FROM customer_user_access_invitation"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleAds/actions/list-customer-user-access-invitations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "1234567890",
      "query": "SELECT customer_user_access_invitation.invitation_id, customer_user_access_invitation.email_address FROM customer_user_access_invitation"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | list<string> | yes | Customer ID to query (without dashes). Example: `1234567890`. |
| `query` | string | yes | GAQL query for customer_user_access_invitation visibility. Default: `SELECT customer_user_access_invitation.invitation_id, customer_user_access_invitation.email_address, customer_user_access_invitation.access_role, customer_user_access_invitation.creation_date_time FROM customer_user_access_invitation`. Example: `SELECT customer_user_access_invitation.invitation_id, customer_user_access_invitation.email_address FROM customer_user_access_invitation`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fieldMask": "string",
      "queryResourceConsumption": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldMask` | string |  |
| `queryResourceConsumption` | string |  |

## Native endpoint

Through the native Google Ads API, this operation is `POST v23/customers/:customerId/googleAds:search` (base URL `https://googleads.googleapis.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-user-access-invitations.md) for the provider-specific parameters and requirements.

