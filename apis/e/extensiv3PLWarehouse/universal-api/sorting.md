# Extensiv 3PL Warehouse Universal API Sorting

Sortable list actions accept a `sort` body field containing a comma-separated list of fields. Prefix a field with `-` for descending order.

`"sort": "-createdAt,name"` sorts by newest first, then by name in ascending order. MindCloud translates this into the sorting format Extensiv 3PL Warehouse expects, and each action page lists the fields available to sort.

## Extensiv 3PL Warehouse actions that support sorting

- [List Adjustments](actions/list-adjustments.md)
- [List Customers](actions/list-customers.md)
- [List Facilities](actions/list-facilities.md)
- [List Inventory](actions/list-inventory.md)
- [List Items](actions/list-items.md)
- [List Order Items](actions/list-order-items.md)
- [List Orders](actions/list-orders.md)
- [List Purchase Orders](actions/list-purchase-orders.md)
- [List Receivers](actions/list-receivers.md)
- [List Returns](actions/list-returns.md)
- [List Stock Details](actions/list-stock-details.md)
