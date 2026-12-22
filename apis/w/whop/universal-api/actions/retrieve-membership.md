# Whop: Retrieve Membership

Retrieves membership details from the Whop platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-membership/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-membership/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-membership/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The unique identifier of the membership. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelAtPeriodEnd": true,
      "canceledAt": "2026-05-07T12:00:00.000Z",
      "cancellationReason": "string",
      "cancelOption": "string",
      "company": {
        "id": "string",
        "title": "string"
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "customFieldResponses": [
        {
          "answer": "string",
          "id": "string",
          "question": "string"
        }
      ],
      "id": "string",
      "joinedAt": "2026-05-07T12:00:00.000Z",
      "licenseKey": "string",
      "manageUrl": "https://example.com",
      "member": {
        "id": "string"
      },
      "paymentCollectionPaused": true,
      "plan": {
        "id": "string"
      },
      "product": {
        "id": "string",
        "title": "string"
      },
      "promoCode": {
        "id": "string"
      },
      "renewalPeriodEnd": "2026-05-07T12:00:00.000Z",
      "renewalPeriodStart": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen",
        "username": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelAtPeriodEnd` | boolean |  |
| `canceledAt` | date |  |
| `cancellationReason` | string |  |
| `cancelOption` | string |  |
| `company` | object |  |
| `company.id` | string |  |
| `company.title` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `customFieldResponses` | array<object> |  |
| `customFieldResponses[].answer` | string |  |
| `customFieldResponses[].id` | string |  |
| `customFieldResponses[].question` | string |  |
| `id` | string |  |
| `joinedAt` | date |  |
| `licenseKey` | string |  |
| `manageUrl` | string |  |
| `member` | object |  |
| `member.id` | string |  |
| `paymentCollectionPaused` | boolean |  |
| `plan` | object |  |
| `plan.id` | string |  |
| `product` | object |  |
| `product.id` | string |  |
| `product.title` | string |  |
| `promoCode` | object |  |
| `promoCode.id` | string |  |
| `renewalPeriodEnd` | date |  |
| `renewalPeriodStart` | date |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `user` | object |  |
| `user.email` | string |  |
| `user.id` | string |  |
| `user.name` | string |  |
| `user.username` | string |  |

## Native endpoint

Through the native Whop API, this operation is `GET /api/v1/memberships/:id` (base URL `https://api.whop.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-membership.md) for the provider-specific parameters and requirements.

