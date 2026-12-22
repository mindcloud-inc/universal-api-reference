# <img src="https://images.mindcloud.co/apps/icons/sharetribe_1773688999969.png" alt="Sharetribe logo" width="28" height="28"> Sharetribe: Universal API

Sharetribe: Manage marketplace users, listings, and transactions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sharetribe/latest
- **Category:** Commerce
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sharetribe.com/
- **Vendor API docs:** https://www.sharetribe.com/api-reference/integration.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query Users](actions/query-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sharetribe/actions/query-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Availability Exception

| Action | Operation | Description |
| --- | --- | --- |
| [Create Availability Exceptions](actions/create-availability-exceptions.md) | create | Creates new availability exceptions in Sharetribe. |
| [Delete Availability Exceptions](actions/delete-availability-exceptions.md) | delete | Deletes existing availability exceptions from Sharetribe. |
| [Query Availability Exceptions](actions/query-availability-exceptions.md) | read | Retrieves availability exceptions from Sharetribe. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Query Events](actions/query-events.md) | read | Retrieves events from Sharetribe. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Image](actions/upload-image.md) | create | Uploads an image to Sharetribe. |

### Listing

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Listing](actions/approve-listing.md) | update | Approves an existing listing in Sharetribe. |
| [Close Listing](actions/close-listing.md) | update | Closes an existing listing in Sharetribe. |
| [Create Listing](actions/create-listing.md) | create | Creates a new listing in Sharetribe. |
| [Open Listing](actions/open-listing.md) | update | Opens an existing listing in Sharetribe. |
| [Query Listings](actions/query-listings.md) | read | Retrieves listings from Sharetribe. |
| [Show Listing](actions/show-listing.md) | read | Retrieves a listing from Sharetribe. |
| [Update Listing](actions/update-listing.md) | update | Updates an existing listing in Sharetribe. |

### Stock Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stock Adjustment](actions/create-stock-adjustment.md) | create | Creates a new stock adjustment in Sharetribe. |
| [Query Stock Adjustments](actions/query-stock-adjustments.md) | read | Retrieves stock adjustments from Sharetribe. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Query Transactions](actions/query-transactions.md) | read | Retrieves transactions from Sharetribe. |
| [Show Transaction](actions/show-transaction.md) | read | Retrieves a transaction from Sharetribe. |
| [Speculatively Transition Transaction](actions/speculatively-transition-transaction.md) | update | Speculatively transitions a transaction in Sharetribe. |
| [Transition Transaction](actions/transition-transaction.md) | update | Transitions an existing transaction in Sharetribe. |
| [Update Transaction Metadata](actions/update-transaction-metadata.md) | update | Updates existing transaction metadata in Sharetribe. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Approve User](actions/approve-user.md) | update | Approves an existing user in Sharetribe. |
| [Query Users](actions/query-users.md) | read | Retrieves users from Sharetribe. |
| [Show User](actions/show-user.md) | read | Retrieves a user from Sharetribe. |
| [Update User Profile](actions/update-user-profile.md) | update | Updates an existing user profile in Sharetribe. |

