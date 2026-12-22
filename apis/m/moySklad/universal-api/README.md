# <img src="https://images.mindcloud.co/apps/icons/moysklad-icon-square_1776778861417.png" alt="MoySklad logo" width="28" height="28"> MoySklad: Universal API

MoySklad is a cloud inventory, sales, purchasing, warehouse, and document management platform. This app connects to the MoySklad JSON API 1.2 for managing catalog entities, counterparties, documents, reports, audit events, notifications, and related business records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moySklad/latest
- **Category:** Commerce / ERP
- **Actions:** 156
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.moysklad.ru/
- **Vendor API docs:** https://dev.moysklad.ru/doc/api/remap/1.2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moySklad/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (156)

### Assortment

| Action | Operation | Description |
| --- | --- | --- |
| [List assortment](actions/list-assortment.md) | read | Retrieves assortment from MoySklad. |

### Audit Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get audit event](actions/get-audit-event.md) | read | Retrieves the audit event from MoySklad. |
| [List audit events](actions/list-audit-events.md) | read | Retrieves audit events from MoySklad. |

### Audit Event Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List audit event details](actions/list-audit-event-details.md) | read | Retrieves audit event details from MoySklad. |

### Audit Filter Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [List audit filters metadata](actions/list-audit-filters-metadata.md) | read | Retrieves audit filters metadata from MoySklad. |

### Bonus Program

| Action | Operation | Description |
| --- | --- | --- |
| [List bonus programs](actions/list-bonus-programs.md) | read | Retrieves bonus programs from MoySklad. |

### Bundle

| Action | Operation | Description |
| --- | --- | --- |
| [Get bundle](actions/get-bundle.md) | read | Retrieves the bundle from MoySklad. |
| [List bundles](actions/list-bundles.md) | read | Retrieves bundles from MoySklad. |

### Cash In

| Action | Operation | Description |
| --- | --- | --- |
| [List cash ins](actions/list-cash-ins.md) | read | Retrieves cash ins from MoySklad. |

### Cash Out

| Action | Operation | Description |
| --- | --- | --- |
| [List cash outs](actions/list-cash-outs.md) | read | Retrieves cash outs from MoySklad. |

### Cashier

| Action | Operation | Description |
| --- | --- | --- |
| [List cashier retail store cashiers](actions/list-retail-store-cashiers.md) | read | Retrieves cashier retail store cashiers from MoySklad. |

### Commission Report In

| Action | Operation | Description |
| --- | --- | --- |
| [List commission reports in](actions/list-commission-reports-in.md) | read | Retrieves commission reports in from MoySklad. |

### Commission Report Out

| Action | Operation | Description |
| --- | --- | --- |
| [List commission reports out](actions/list-commission-reports-out.md) | read | Retrieves commission reports out from MoySklad. |

### Company Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get company settings](actions/get-company-settings.md) | read | Retrieves the company settings from MoySklad. |

### Consignment

| Action | Operation | Description |
| --- | --- | --- |
| [List consignments](actions/list-consignments.md) | read | Retrieves consignments from MoySklad. |

### Content Card

| Action | Operation | Description |
| --- | --- | --- |
| [List content cards](actions/list-content-cards.md) | read | Retrieves content cards from MoySklad. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [List contracts](actions/list-contracts.md) | read | Retrieves contracts from MoySklad. |

### Counterparty

| Action | Operation | Description |
| --- | --- | --- |
| [Create counterparty](actions/create-counterparty.md) | create | Creates a counterparty in MoySklad. |
| [Delete counterparty](actions/delete-counterparty.md) | delete | Deletes a counterparty from MoySklad. |
| [Get counterparty](actions/get-counterparty.md) | read | Retrieves the counterparty from MoySklad. |
| [List counterparties](actions/list-counterparties.md) | read | Retrieves counterparties from MoySklad. |
| [Update counterparty](actions/update-counterparty.md) | update | Updates a counterparty in MoySklad. |

### Counterparty Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [List counterparty adjustments](actions/list-counterparty-adjustments.md) | read | Retrieves counterparty adjustments from MoySklad. |

### Counterparty Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get counterparty report](actions/get-counterparty-report.md) | read | Retrieves the counterparty report from MoySklad. |
| [Get counterparty report by ID](actions/get-counterparty-report-by-id.md) | read | Retrieves the counterparty report from MoySklad by ID. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List countries](actions/list-countries.md) | read | Retrieves countries from MoySklad. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Get currency](actions/get-currency.md) | read | Retrieves the currency from MoySklad. |
| [List currencies](actions/list-currencies.md) | read | Retrieves currencies from MoySklad. |

### Current Stock By Store Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get current stock by store report](actions/get-current-stock-by-store-report.md) | read | Retrieves the current stock by store report from MoySklad. |

### Current Stock Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get current stock report](actions/get-current-stock-report.md) | read | Retrieves the current stock report from MoySklad. |

### Custom Role

| Action | Operation | Description |
| --- | --- | --- |
| [List custom roles](actions/list-custom-roles.md) | read | Retrieves custom roles from MoySklad. |

### Custom Template

| Action | Operation | Description |
| --- | --- | --- |
| [List custom templates](actions/list-custom-templates.md) | read | Retrieves custom templates from MoySklad. |

### Customer Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create customer order](actions/create-customer-order.md) | create | Creates a customer order in MoySklad. |
| [Delete customer order](actions/delete-customer-order.md) | delete | Deletes a customer order from MoySklad. |
| [Get customer order](actions/get-customer-order.md) | read | Retrieves the customer order from MoySklad. |
| [List customer orders](actions/list-customer-orders.md) | read | Retrieves customer orders from MoySklad. |
| [Update customer order](actions/update-customer-order.md) | update | Updates a customer order in MoySklad. |

### Dashboard Day

| Action | Operation | Description |
| --- | --- | --- |
| [Get dashboard day](actions/get-dashboard-day.md) | read | Retrieves the dashboard day from MoySklad. |

### Dashboard Month

| Action | Operation | Description |
| --- | --- | --- |
| [Get dashboard month](actions/get-dashboard-month.md) | read | Retrieves the dashboard month from MoySklad. |

### Dashboard Week

| Action | Operation | Description |
| --- | --- | --- |
| [Get dashboard week](actions/get-dashboard-week.md) | read | Retrieves the dashboard week from MoySklad. |

### Demand

| Action | Operation | Description |
| --- | --- | --- |
| [List demands](actions/list-demands.md) | read | Retrieves demands from MoySklad. |

### Discount

| Action | Operation | Description |
| --- | --- | --- |
| [List discounts](actions/list-discounts.md) | read | Retrieves discounts from MoySklad. |

### Document Position

| Action | Operation | Description |
| --- | --- | --- |
| [Create document position](actions/create-document-position.md) | create | Creates a document position in MoySklad. |
| [Delete document position](actions/delete-document-position.md) | delete | Deletes a document position from MoySklad. |
| [List document positions](actions/list-document-positions.md) | read | Retrieves document positions from MoySklad. |
| [Update document position](actions/update-document-position.md) | update | Updates a document position in MoySklad. |

### Document Publication

| Action | Operation | Description |
| --- | --- | --- |
| [Create document publication](actions/create-document-publication.md) | create | Creates a document publication in MoySklad. |
| [Get document publication](actions/get-document-publication.md) | read | Retrieves the document publication from MoySklad. |

### Embedded Template

| Action | Operation | Description |
| --- | --- | --- |
| [List embedded templates](actions/list-embedded-templates.md) | read | Retrieves embedded templates from MoySklad. |

### Emission Order

| Action | Operation | Description |
| --- | --- | --- |
| [List emission orders](actions/list-emission-orders.md) | read | Retrieves emission orders from MoySklad. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Get employee](actions/get-employee.md) | read | Retrieves the employee from MoySklad. |
| [List employees](actions/list-employees.md) | read | Retrieves employees from MoySklad. |

### Enter

| Action | Operation | Description |
| --- | --- | --- |
| [List enters](actions/list-enters.md) | read | Retrieves enters from MoySklad. |

### Entity Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Create entity attribute](actions/create-entity-attribute.md) | create | Creates an entity attribute in MoySklad. |
| [Delete entity attribute](actions/delete-entity-attribute.md) | delete | Deletes an entity attribute from MoySklad. |
| [List entity attributes](actions/list-entity-attributes.md) | read | Retrieves entity attributes from MoySklad. |
| [Update entity attribute](actions/update-entity-attribute.md) | update | Updates an entity attribute in MoySklad. |

### Entity File

| Action | Operation | Description |
| --- | --- | --- |
| [List entity files](actions/list-entity-files.md) | read | Retrieves entity files from MoySklad. |

### Entity Image

| Action | Operation | Description |
| --- | --- | --- |
| [List entity images](actions/list-entity-images.md) | read | Retrieves entity images from MoySklad. |

### Entity Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get entity metadata](actions/get-entity-metadata.md) | read | Retrieves the entity metadata from MoySklad. |

### Expense Item

| Action | Operation | Description |
| --- | --- | --- |
| [List expense items](actions/list-expense-items.md) | read | Retrieves expense items from MoySklad. |

### Facture In

| Action | Operation | Description |
| --- | --- | --- |
| [List facture ins](actions/list-facture-ins.md) | read | Retrieves facture ins from MoySklad. |

### Facture Out

| Action | Operation | Description |
| --- | --- | --- |
| [List facture outs](actions/list-facture-outs.md) | read | Retrieves facture outs from MoySklad. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get group](actions/get-group.md) | read | Retrieves the group from MoySklad. |
| [List groups](actions/list-groups.md) | read | Retrieves groups from MoySklad. |

### Internal Order

| Action | Operation | Description |
| --- | --- | --- |
| [List internal orders](actions/list-internal-orders.md) | read | Retrieves internal orders from MoySklad. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [List inventories](actions/list-inventories.md) | read | Retrieves inventories from MoySklad. |

### Invoice In

| Action | Operation | Description |
| --- | --- | --- |
| [List invoices in](actions/list-invoices-in.md) | read | Retrieves invoices in from MoySklad. |

### Invoice Out

| Action | Operation | Description |
| --- | --- | --- |
| [List invoices out](actions/list-invoices-out.md) | read | Retrieves invoices out from MoySklad. |

### Loss

| Action | Operation | Description |
| --- | --- | --- |
| [List losses](actions/list-losses.md) | read | Retrieves losses from MoySklad. |

### Money By Account Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get money by account report](actions/get-money-by-account-report.md) | read | Retrieves the money by account report from MoySklad. |

### Money Plot Series Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get money plot series report](actions/get-money-plot-series-report.md) | read | Retrieves the money plot series report from MoySklad. |

### Move

| Action | Operation | Description |
| --- | --- | --- |
| [List moves](actions/list-moves.md) | read | Retrieves moves from MoySklad. |

### Named Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List product named filters](actions/list-product-named-filters.md) | read | Retrieves product named filters from MoySklad. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get notification](actions/get-notification.md) | read | Retrieves the notification from MoySklad. |
| [List notifications](actions/list-notifications.md) | read | Retrieves notifications from MoySklad. |
| [Mark all notifications as read](actions/mark-all-notifications-as-read.md) | update | Marks all notifications as read in MoySklad. |
| [Mark notification as read](actions/mark-notification-as-read.md) | update | Marks a notification as read in MoySklad. |

### Notification Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get notification settings](actions/get-notification-settings.md) | read | Retrieves the notification settings from MoySklad. |
| [Update notification settings](actions/update-notification-settings.md) | update | Updates notification settings in MoySklad. |

### Operations In Transit Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get operations in transit report](actions/get-operations-in-transit-report.md) | read | Retrieves the operations in transit report from MoySklad. |

### Operations Reserve Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get operations reserve report](actions/get-operations-reserve-report.md) | read | Retrieves the operations reserve report from MoySklad. |

### Operations Stock Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get operations stock report](actions/get-operations-stock-report.md) | read | Retrieves the operations stock report from MoySklad. |

### Orders Plot Series Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get orders plot series report](actions/get-orders-plot-series-report.md) | read | Retrieves the orders plot series report from MoySklad. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create organization](actions/create-organization.md) | create | Creates an organization in MoySklad. |
| [Delete organization](actions/delete-organization.md) | delete | Deletes an organization from MoySklad. |
| [Get organization](actions/get-organization.md) | read | Retrieves the organization from MoySklad. |
| [List organizations](actions/list-organizations.md) | read | Retrieves organizations from MoySklad. |
| [Update organization](actions/update-organization.md) | update | Updates an organization in MoySklad. |

### Payment In

| Action | Operation | Description |
| --- | --- | --- |
| [List payments in](actions/list-payments-in.md) | read | Retrieves payments in from MoySklad. |

### Payment Out

| Action | Operation | Description |
| --- | --- | --- |
| [List payments out](actions/list-payments-out.md) | read | Retrieves payments out from MoySklad. |

### Prepayment

| Action | Operation | Description |
| --- | --- | --- |
| [List prepayments](actions/list-prepayments.md) | read | Retrieves prepayments from MoySklad. |

### Prepayment Return

| Action | Operation | Description |
| --- | --- | --- |
| [List prepayment returns](actions/list-prepayment-returns.md) | read | Retrieves prepayment returns from MoySklad. |

### Price List

| Action | Operation | Description |
| --- | --- | --- |
| [List price lists](actions/list-price-lists.md) | read | Retrieves price lists from MoySklad. |

### Price Type

| Action | Operation | Description |
| --- | --- | --- |
| [List price types](actions/list-price-types.md) | read | Retrieves price types from MoySklad. |

### Processing

| Action | Operation | Description |
| --- | --- | --- |
| [List processings](actions/list-processings.md) | read | Retrieves processings from MoySklad. |

### Processing Order

| Action | Operation | Description |
| --- | --- | --- |
| [List processing orders](actions/list-processing-orders.md) | read | Retrieves processing orders from MoySklad. |

### Processing Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List processing plans](actions/list-processing-plans.md) | read | Retrieves processing plans from MoySklad. |

### Processing Plan Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List processing plan folders](actions/list-processing-plan-folders.md) | read | Retrieves processing plan folders from MoySklad. |

### Processing Process

| Action | Operation | Description |
| --- | --- | --- |
| [List processing processes](actions/list-processing-processes.md) | read | Retrieves processing processes from MoySklad. |

### Processing Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List processing stages](actions/list-processing-stages.md) | read | Retrieves processing stages from MoySklad. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create product](actions/create-product.md) | create | Creates a product in MoySklad. |
| [Delete product](actions/delete-product.md) | delete | Deletes a product from MoySklad. |
| [Get product](actions/get-product.md) | read | Retrieves the product from MoySklad. |
| [List products](actions/list-products.md) | read | Retrieves products from MoySklad. |
| [Update product](actions/update-product.md) | update | Updates a product in MoySklad. |

### Product Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get product folder](actions/get-product-folder.md) | read | Retrieves the product folder from MoySklad. |
| [List product folders](actions/list-product-folders.md) | read | Retrieves product folders from MoySklad. |

### Production Stage Completion

| Action | Operation | Description |
| --- | --- | --- |
| [List production stage completions](actions/list-production-stage-completions.md) | read | Retrieves production stage completions from MoySklad. |

### Production Task

| Action | Operation | Description |
| --- | --- | --- |
| [List production tasks](actions/list-production-tasks.md) | read | Retrieves production tasks from MoySklad. |

### Profit By Counterparty Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get profit by counterparty report](actions/get-profit-by-counterparty-report.md) | read | Retrieves the profit by counterparty report from MoySklad. |

### Profit By Employee Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get profit by employee report](actions/get-profit-by-employee-report.md) | read | Retrieves the profit by employee report from MoySklad. |

### Profit By Product Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get profit by product report](actions/get-profit-by-product-report.md) | read | Retrieves the profit by product report from MoySklad. |

### Profit By Sales Channel Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get profit by sales channel report](actions/get-profit-by-sales-channel-report.md) | read | Retrieves the profit by sales channel report from MoySklad. |

### Profit By Variant Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get profit by variant report](actions/get-profit-by-variant-report.md) | read | Retrieves the profit by variant report from MoySklad. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List projects](actions/list-projects.md) | read | Retrieves projects from MoySklad. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [List purchase orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from MoySklad. |

### Purchase Return

| Action | Operation | Description |
| --- | --- | --- |
| [List purchase returns](actions/list-purchase-returns.md) | read | Retrieves purchase returns from MoySklad. |

### Region

| Action | Operation | Description |
| --- | --- | --- |
| [List regions](actions/list-regions.md) | read | Retrieves regions from MoySklad. |

### Retail Demand

| Action | Operation | Description |
| --- | --- | --- |
| [List retail demands](actions/list-retail-demands.md) | read | Retrieves retail demands from MoySklad. |

### Retail Drawer Cash In

| Action | Operation | Description |
| --- | --- | --- |
| [List retail drawer cash ins](actions/list-retail-drawer-cash-ins.md) | read | Retrieves retail drawer cash ins from MoySklad. |

### Retail Drawer Cash Out

| Action | Operation | Description |
| --- | --- | --- |
| [List retail drawer cash outs](actions/list-retail-drawer-cash-outs.md) | read | Retrieves retail drawer cash outs from MoySklad. |

### Retail Sales Return

| Action | Operation | Description |
| --- | --- | --- |
| [List retail sales returns](actions/list-retail-sales-returns.md) | read | Retrieves retail sales returns from MoySklad. |

### Retail Shift

| Action | Operation | Description |
| --- | --- | --- |
| [List retail shifts](actions/list-retail-shifts.md) | read | Retrieves retail shifts from MoySklad. |

### Retail Store

| Action | Operation | Description |
| --- | --- | --- |
| [List retail stores](actions/list-retail-stores.md) | read | Retrieves retail stores from MoySklad. |

### Retire Order

| Action | Operation | Description |
| --- | --- | --- |
| [List retire orders](actions/list-retire-orders.md) | read | Retrieves retire orders from MoySklad. |

### Sale Platform

| Action | Operation | Description |
| --- | --- | --- |
| [List sale platforms](actions/list-sale-platforms.md) | read | Retrieves sale platforms from MoySklad. |

### Sales Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List sales channels](actions/list-sales-channels.md) | read | Retrieves sales channels from MoySklad. |

### Sales Plot Series Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get sales plot series report](actions/get-sales-plot-series-report.md) | read | Retrieves the sales plot series report from MoySklad. |

### Sales Return

| Action | Operation | Description |
| --- | --- | --- |
| [List sales returns](actions/list-sales-returns.md) | read | Retrieves sales returns from MoySklad. |

### Serial Number

| Action | Operation | Description |
| --- | --- | --- |
| [List serial numbers](actions/list-serial-numbers.md) | read | Retrieves serial numbers from MoySklad. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create service](actions/create-service.md) | create | Creates a service in MoySklad. |
| [Delete service](actions/delete-service.md) | delete | Deletes a service from MoySklad. |
| [Get service](actions/get-service.md) | read | Retrieves the service from MoySklad. |
| [List services](actions/list-services.md) | read | Retrieves services from MoySklad. |
| [Update service](actions/update-service.md) | update | Updates a service in MoySklad. |

### Stock By Store Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get stock by store report](actions/get-stock-by-store-report.md) | read | Retrieves the stock by store report from MoySklad. |

### Stock Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get stock report](actions/get-stock-report.md) | read | Retrieves the stock report from MoySklad. |

### Stock Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List stock webhooks](actions/list-stock-webhooks.md) | read | Retrieves stock webhooks from MoySklad. |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [Create store](actions/create-store.md) | create | Creates a store in MoySklad. |
| [Delete store](actions/delete-store.md) | delete | Deletes a store from MoySklad. |
| [Get store](actions/get-store.md) | read | Retrieves the store from MoySklad. |
| [List stores](actions/list-stores.md) | read | Retrieves stores from MoySklad. |
| [Update store](actions/update-store.md) | update | Updates a store in MoySklad. |

### Supply

| Action | Operation | Description |
| --- | --- | --- |
| [List supplies](actions/list-supplies.md) | read | Retrieves supplies from MoySklad. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List tasks](actions/list-tasks.md) | read | Retrieves tasks from MoySklad. |

### Tax Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List tax rates](actions/list-tax-rates.md) | read | Retrieves tax rates from MoySklad. |

### Turnover By Operations Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get turnover by operations report](actions/get-turnover-by-operations-report.md) | read | Retrieves the turnover by operations report from MoySklad. |

### Turnover By Store Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get turnover by store report](actions/get-turnover-by-store-report.md) | read | Retrieves the turnover by store report from MoySklad. |

### Turnover Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get turnover report](actions/get-turnover-report.md) | read | Retrieves the turnover report from MoySklad. |

### Uom

| Action | Operation | Description |
| --- | --- | --- |
| [List UOMs](actions/list-uoms.md) | read | Retrieves UOMs from MoySklad. |

### User Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get user settings](actions/get-user-settings.md) | read | Retrieves the user settings from MoySklad. |

### Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Get variant](actions/get-variant.md) | read | Retrieves the variant from MoySklad. |
| [List variants](actions/list-variants.md) | read | Retrieves variants from MoySklad. |

### Variant Characteristic

| Action | Operation | Description |
| --- | --- | --- |
| [List variant characteristics](actions/list-variant-characteristics.md) | read | Retrieves variant characteristics from MoySklad. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from MoySklad. |

