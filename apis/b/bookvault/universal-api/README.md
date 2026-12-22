# <img src="https://images.mindcloud.co/apps/icons/group-15771_1780950979520.png" alt="Bookvault logo" width="28" height="28"> Bookvault: Universal API

Manage titles, orders, fulfillment, and shipping with Bookvault

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bookvault/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bookvault.app/
- **Vendor API docs:** https://api.bookvault.app/v3/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves your account details from Bookvault. |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Address](actions/create-address.md) | create | Creates a new address in Bookvault. |
| [Delete Address](actions/delete-address.md) | delete | Deletes an existing address from Bookvault. |
| [List Addresses](actions/list-addresses.md) | read | Retrieves saved addresses from your Bookvault account. |
| [Update Address](actions/update-address.md) | update | Updates an existing address in Bookvault. |

### Address Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Address Groups](actions/list-address-groups.md) | read | Retrieves address groups from your Bookvault account. |

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [List Connected Apps](actions/list-connected-apps.md) | read | Retrieves connected apps from your Bookvault account. |

### Binding

| Action | Operation | Description |
| --- | --- | --- |
| [List Bindings](actions/list-bindings.md) | read | Retrieves available bindings from Bookvault. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read | Retrieves available collections from Bookvault. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves available countries from Bookvault. |

### Ecologi Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ecologi Statistics](actions/get-ecologi-statistics.md) | read | Retrieves current Ecologi statistics from Bookvault. |

### Imprint

| Action | Operation | Description |
| --- | --- | --- |
| [List Imprints](actions/list-imprints.md) | read | Retrieves imprints from your Bookvault account. |

### Ioss Code

| Action | Operation | Description |
| --- | --- | --- |
| [List IOSS Codes](actions/list-ioss-codes.md) | read | Retrieves IOSS codes from your Bookvault account. |

### Promo Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Promo Codes](actions/list-promo-codes.md) | read | Retrieves promotional codes from Bookvault. |

### Publisher

| Action | Operation | Description |
| --- | --- | --- |
| [List Publishers](actions/list-publishers.md) | read | Retrieves publishers from your Bookvault account. |

### Reporting Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Reporting Types](actions/list-reporting-types.md) | read | Retrieves available reporting types from Bookvault. |

### Retailer

| Action | Operation | Description |
| --- | --- | --- |
| [List Retailers](actions/list-retailers.md) | read | Retrieves available retailers from Bookvault. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read | Retrieves active roles from your Bookvault account. |

### Size

| Action | Operation | Description |
| --- | --- | --- |
| [List Sizes](actions/list-sizes.md) | read | Retrieves available book sizes from Bookvault. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from your Bookvault account. |

