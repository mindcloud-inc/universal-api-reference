# <img src="https://images.mindcloud.co/apps/icons/toastlogo-web-color_1769700023917.jpeg" alt="Toast logo" width="28" height="28"> Toast: Universal API

Connect to Toast to retrieve restaurant, menu, order, labor, and configuration data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/toast/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pos.toasttab.com
- **Vendor API docs:** https://doc.toasttab.com/openapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Dining Option](actions/get-dining-option.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toast/actions/get-dining-option/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guid": "string"
  }
}'
```

## Actions (24)

### Dining Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dining Option](actions/get-dining-option.md) | read | Retrieves one dining option by Toast GUID. |
| [List Dining Options](actions/list-dining-options.md) | read | Retrieves dining options configured for the connected restaurant. |

### Discounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discount](actions/get-discount.md) | read | Retrieves one discount by Toast GUID. |
| [List Discounts](actions/list-discounts.md) | read | Retrieves discounts configured for the connected restaurant. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read | Retrieves one employee by Toast GUID or external identifier. |
| [List Employees](actions/list-employees.md) | read | Retrieves employees for the connected restaurant, optionally limited to specific identifiers. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read | Retrieves one labor job by Toast GUID or external identifier. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves labor jobs for the connected restaurant, optionally limited to specific identifiers. |

### Menu

| Action | Operation | Description |
| --- | --- | --- |
| [Get Menus](actions/get-menus.md) | read | Retrieves the fully resolved set of published menus for the connected restaurant. |

### Menu Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Menu Item](actions/get-menu-item.md) | read | Retrieves one menu item or modifier by Toast GUID. |
| [List Menu Items](actions/list-menu-items.md) | read | Retrieves menu items and modifiers configured for the connected restaurant. |

### Menu Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Menu Metadata](actions/get-menu-metadata.md) | read | Retrieves the last-modified timestamp for published menu data. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves one order by its Toast GUID. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders for the connected restaurant using a date selector and paginated results. |

### Restaurant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Restaurant](actions/get-restaurant.md) | read |  |

### Revenue Center

| Action | Operation | Description |
| --- | --- | --- |
| [List Revenue Centers](actions/list-revenue-centers.md) | read | Retrieves revenue centers configured for the connected restaurant. |

### Sales Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Categories](actions/list-sales-categories.md) | read | Retrieves menu-item sales categories configured for the connected restaurant. |

### Service Area

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Areas](actions/list-service-areas.md) | read | Retrieves service areas configured for the connected restaurant. |

### Service Charge

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Charges](actions/list-service-charges.md) | read | Retrieves service charges configured for the connected restaurant. |

### Shift

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shift](actions/get-shift.md) | read | Retrieves one labor shift by Toast GUID or external identifier. |
| [List Shifts](actions/list-shifts.md) | read | Retrieves labor shifts by identifier or by an ISO-8601 date range of up to one month. |

### Tax Rates

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Rates](actions/list-tax-rates.md) | read | Retrieves tax rates configured for the connected restaurant. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves one employee time entry by Toast GUID or external identifier. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves employee time entries using identifiers, date ranges, modification ranges, or business date. |

