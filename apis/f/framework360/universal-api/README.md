# <img src="https://images.mindcloud.co/apps/icons/framework360_1775826508289.png" alt="Framework360 logo" width="28" height="28"> Framework360: Universal API

Manage customers, orders, content, and campaigns in Framework360

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/framework360/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 86
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mindcloudstage0.framework360.site/
- **Vendor API docs:** https://mindcloudstage0.myframework360.com/modules/integrazione/developer/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Profile](actions/get-user-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/framework360/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (86)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Login User](actions/login-user.md) | create |  |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Install Plugin](actions/plugins-install.md) | create |  |
| [Get Plugin Settings](actions/plugins-settings.md) | read |  |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Media](actions/media-add.md) | create |  |
| [Delete Media](actions/media-delete.md) | delete |  |
| [List Media](actions/media-directories.md) | read |  |
| [Format Media](actions/media-format.md) | update |  |
| [List Media](actions/media-list.md) | read |  |
| [Update Media](actions/media-update.md) | update |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Action Stats](actions/marketing-campaigns-action-stats.md) | read |  |
| [Get Campaign Action Summary](actions/marketing-campaigns-action-summary.md) | read |  |
| [List Campaign Contacts](actions/marketing-campaigns-contacts.md) | read |  |
| [Get Campaign Flow](actions/marketing-campaigns-flow.md) | read |  |
| [List Campaign Statuses](actions/marketing-campaigns-statuses.md) | read |  |
| [List Campaign Types](actions/marketing-campaigns-types.md) | read |  |
| [Update Campaign Status](actions/marketing-campaigns-updatestatus.md) | update |  |

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Checkout](actions/checkouts-get.md) | read |  |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Check Connection](actions/check-connection.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Customer](actions/customers-delete.md) | delete |  |
| [Get Customer](actions/customers-get.md) | read |  |
| [Create Customer History](actions/customers-history-create.md) | create |  |
| [List Customer History](actions/customers-history-list.md) | read |  |
| [Update Customer History](actions/customers-history-update.md) | update |  |
| [List Customer](actions/customers-list.md) | read |  |
| [Login Customer](actions/customers-login.md) | create |  |
| [List Customer Notification](actions/customers-notifications-list.md) | read |  |
| [Mark Customer Notification](actions/customers-notifications-mark.md) | update |  |
| [Register Customer Notification](actions/customers-notifications-register.md) | create |  |
| [Get Customer Notification](actions/customers-notifications-status.md) | read |  |
| [Unregister Customer Notification](actions/customers-notifications-unregister.md) | update |  |
| [Get Customer Profile](actions/customers-profile.md) | read |  |
| [Register Customer](actions/customers-registration.md) | create |  |
| [Search Customer](actions/customers-search.md) | read |  |
| [List Customer Sources](actions/customers-sources.md) | read |  |
| [Update Customer](actions/customers-update.md) | update |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/payments-list.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Report Categories](actions/reports-categories.md) | read |  |
| [Get Report](actions/reports-get.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Order](actions/orders-applycoupon.md) | create |  |
| [Cancel Order](actions/orders-cancel.md) | delete |  |
| [List Order Coupons](actions/orders-coupons.md) | read |  |
| [Create Order](actions/orders-create.md) | create |  |
| [Delete Order](actions/orders-delete.md) | delete |  |
| [Get Order](actions/orders-get.md) | read |  |
| [List Order Labels](actions/orders-labels.md) | read |  |
| [List Order](actions/orders-list.md) | read |  |
| [Prepare Order](actions/orders-preparecart.md) | create |  |
| [Repeat Order](actions/orders-repeat.md) | create |  |
| [Resend Order](actions/orders-resendnotifications.md) | update |  |
| [Calculate Order](actions/orders-shippings.md) | update |  |
| [List Order Statuses](actions/orders-statuses.md) | read |  |
| [Update Order](actions/orders-updatestatus.md) | update |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscription](actions/subscriptions-addsubscription.md) | create |  |
| [Get Subscription Status](actions/subscriptions-getsubscriptionstatus.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Marketing Tags](actions/marketing-tags.md) | read |  |

### Tax Rates

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Taxes](actions/payments-taxes.md) | read |  |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat](actions/chat-create.md) | create |  |
| [Get Chat](actions/chat-get.md) | read |  |
| [List Chat](actions/chat-list.md) | read |  |
| [Mark Chat](actions/chat-markas.md) | update |  |
| [List Chat Messages](actions/chat-messages.md) | read |  |
| [Reply Chat](actions/chat-reply.md) | update |  |
| [List Chat Types](actions/chat-types.md) | read |  |
| [Update Chat](actions/chat-updatestatus.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content Slider](actions/content-sliders-get.md) | read |  |
| [Get Dashboard](actions/dashboard-get.md) | read |  |
| [Get Datatable](actions/datatables-get.md) | read |  |
| [Submit Form](actions/forms-submit.md) | create |  |
| [List Search](actions/search-list.md) | read |  |
| [List Site Assets](actions/site-assets.md) | read |  |
| [Get Site Data](actions/site-data.md) | read |  |
| [List Site Plugins](actions/site-plugins.md) | read |  |
| [Get Site Settings](actions/site-settings.md) | read |  |
| [Get Site Theme](actions/site-theme.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read |  |
| [Delete User](actions/users-delete.md) | delete |  |
| [Get User](actions/users-get.md) | read |  |
| [List User](actions/users-list.md) | read |  |
| [Register User Notification](actions/users-notifications-register.md) | create |  |
| [Unregister User Notification](actions/users-notifications-unregister.md) | update |  |
| [Register User](actions/users-registration.md) | create |  |
| [Reset User](actions/users-reset.md) | update |  |
| [Update User](actions/users-update.md) | update |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/webhooks-create.md) | create |  |
| [Delete Webhook](actions/webhooks-delete.md) | delete |  |
| [Test Webhook](actions/webhooks-test.md) | update |  |

