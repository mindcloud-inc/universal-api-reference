# Checkout Page: Get Ticket Group

Retrieves a ticket group from Checkout Page.

```
POST https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/get-ticket-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Checkout Page `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/get-ticket-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageId": "string",
    "ticketGroupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/get-ticket-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageId": "string",
      "ticketGroupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageId` | string | yes | The unique identifier of the event page. |
| `ticketGroupId` | string | yes | The unique identifier of the ticket group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availabilityBehavior": "string",
      "availabilityStatus": "string",
      "bulkDiscounts": [
        {}
      ],
      "capacity": 1,
      "description": "string",
      "hidden": true,
      "hideWhenNotOnSale": true,
      "hideWhenScheduled": true,
      "hideWhenSoldOut": true,
      "hideWhenUnavailable": true,
      "id": "string",
      "layout": {},
      "name": "Ava Chen",
      "preselect": {},
      "reference": "string",
      "saleEndOn": "string",
      "saleStartOn": "string",
      "status": "string",
      "ticketSelectionType": "string",
      "ticketTypeIds": [
        "string"
      ],
      "triggerTicketGroupId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availabilityBehavior` | string | Controls when the ticket group becomes available. |
| `availabilityStatus` | string | Current availability status of the ticket group. |
| `bulkDiscounts` | array<object> | Bulk discount tiers. |
| `capacity` | number | Maximum tickets sold across all types in this group. Null means unlimited. |
| `description` | string | Description of the ticket group. |
| `hidden` | boolean | Whether the ticket group is hidden from customers. |
| `hideWhenNotOnSale` | boolean | Whether hidden when not on sale. |
| `hideWhenScheduled` | boolean | Whether hidden when scheduled for future sale. |
| `hideWhenSoldOut` | boolean | Whether hidden when sold out. |
| `hideWhenUnavailable` | boolean | Whether hidden when unavailable. |
| `id` | string | Unique identifier for the ticket group. |
| `layout` | object | Display layout configuration. |
| `name` | string | Name of the ticket group. |
| `preselect` | object | Preselection configuration. |
| `reference` | string | External reference ID. |
| `saleEndOn` | string | Sale end date in ISO 8601 format. |
| `saleStartOn` | string | Sale start date in ISO 8601 format. |
| `status` | string | Status of the ticket group. |
| `ticketSelectionType` | string | How customers can select tickets. |
| `ticketTypeIds` | array<string> |  |
| `triggerTicketGroupId` | string | ID of the ticket group that triggers this group to become available. |

## Native endpoint

Through the native Checkout Page API, this operation is `GET /v1/events/:pageId/ticket-groups/:ticketGroupId` (base URL `https://api.checkoutpage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket-group.md) for the provider-specific parameters and requirements.

