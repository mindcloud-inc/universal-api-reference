# Zoho FSM: Get Request

Retrieves request details from Zoho FSM.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoFSM/actions/get-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho FSM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoFSM/actions/get-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoFSM/actions/get-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordId` | string | yes | The Zoho FSM record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingAddress": {
        "billingCity": "string",
        "billingCountry": "string",
        "billingState": "string",
        "billingStreet1": "string",
        "billingZipCode": "string",
        "id": "string",
        "name": "Ava Chen"
      },
      "cancelledOrTerminatedTime": "2026-05-07T12:00:00.000Z",
      "closedTime": "2026-05-07T12:00:00.000Z",
      "company": {
        "id": "string",
        "name": "Ava Chen"
      },
      "completedTime": "2026-05-07T12:00:00.000Z",
      "contact": {
        "id": "string",
        "name": "Ava Chen"
      },
      "createdBy": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "createdTime": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "estimateRequired": true,
      "exchangeRate": 1,
      "id": "string",
      "modifiedBy": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "modifiedTime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "owner": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "phone": "string",
      "serviceAddress": {
        "id": "string",
        "name": "Ava Chen",
        "serviceCity": "string",
        "serviceCountry": "string",
        "serviceState": "string",
        "serviceStreet1": "string",
        "serviceZipCode": "string"
      },
      "status": "string",
      "summary": "string",
      "territory": {
        "id": "string",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingAddress.billingCity` | string |  |
| `billingAddress.billingCountry` | string |  |
| `billingAddress.billingState` | string |  |
| `billingAddress.billingStreet1` | string |  |
| `billingAddress.billingZipCode` | string |  |
| `billingAddress.id` | string |  |
| `billingAddress.name` | string |  |
| `cancelledOrTerminatedTime` | date |  |
| `closedTime` | date |  |
| `company.id` | string |  |
| `company.name` | string |  |
| `completedTime` | date |  |
| `contact.id` | string |  |
| `contact.name` | string |  |
| `createdBy.email` | string |  |
| `createdBy.id` | string |  |
| `createdBy.name` | string |  |
| `createdTime` | date |  |
| `currency` | string |  |
| `dueDate` | date |  |
| `email` | string |  |
| `estimateRequired` | boolean |  |
| `exchangeRate` | number |  |
| `id` | string |  |
| `modifiedBy.email` | string |  |
| `modifiedBy.id` | string |  |
| `modifiedBy.name` | string |  |
| `modifiedTime` | date |  |
| `name` | string |  |
| `owner.email` | string |  |
| `owner.id` | string |  |
| `owner.name` | string |  |
| `phone` | string |  |
| `serviceAddress.id` | string |  |
| `serviceAddress.name` | string |  |
| `serviceAddress.serviceCity` | string |  |
| `serviceAddress.serviceCountry` | string |  |
| `serviceAddress.serviceState` | string |  |
| `serviceAddress.serviceStreet1` | string |  |
| `serviceAddress.serviceZipCode` | string |  |
| `status` | string |  |
| `summary` | string |  |
| `territory.id` | string |  |
| `territory.name` | string |  |

## Native endpoint

Through the native Zoho FSM API, this operation is `GET /Requests/:recordId` (base URL `{{credentials.accessTokenRequest.api_domain}}/fsm/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-request.md) for the provider-specific parameters and requirements.

