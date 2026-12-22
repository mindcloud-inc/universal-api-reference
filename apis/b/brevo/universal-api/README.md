# <img src="https://images.mindcloud.co/apps/icons/brevo_1772485569892.png" alt="Brevo logo" width="28" height="28"> Brevo: Universal API

Manage contacts, automate campaigns, send messages, and grow customer relationships.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/brevo/latest
- **Category:** Marketing
- **Actions:** 285
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.brevo.com
- **Vendor API docs:** https://developers.brevo.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (285)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Campaign](actions/create-sms-campaign.md) | create |  |
| [Create WhatsApp Campaign](actions/create-whats-app-campaign.md) | create |  |
| [Create WhatsApp Template](actions/create-whats-app-template.md) | create |  |
| [Delete Email Campaign](actions/delete-email-campaign.md) | delete |  |
| [Delete SMS Campaign](actions/delete-sms-campaign.md) | delete |  |
| [Delete WhatsApp Campaign](actions/delete-whats-app-campaign.md) | delete |  |
| [Export Email Campaign Recipients](actions/export-email-campaign-recipients.md) | create |  |
| [Export SMS Campaign Recipients](actions/export-sms-campaign-recipients.md) | create |  |
| [Get Email Campaign AB Test Result](actions/get-email-campaign-ab-test-result.md) | read |  |
| [Get Email Campaign Shared URL](actions/get-email-campaign-shared-url.md) | read |  |
| [Get SMS Campaign](actions/get-sms-campaign.md) | read |  |
| [Get WhatsApp Campaign](actions/get-whats-app-campaign.md) | read |  |
| [Get WhatsApp Campaign Config](actions/get-whats-app-campaign-config.md) | read |  |
| [List SMS Campaigns](actions/list-sms-campaigns.md) | read |  |
| [List SMS Templates](actions/list-sms-templates.md) | read |  |
| [List WhatsApp Campaigns](actions/list-whats-app-campaigns.md) | read |  |
| [List WhatsApp Templates](actions/list-whats-app-templates.md) | read |  |
| [Send Async Transactional SMS](actions/send-async-transactional-sms.md) | create |  |
| [Send Email Campaign Now](actions/send-email-campaign-now.md) | create |  |
| [Send Email Campaign Report](actions/send-email-campaign-report.md) | create |  |
| [Send Email Campaign Test](actions/send-email-campaign-test.md) | create |  |
| [Send SMS Campaign Now](actions/send-sms-campaign-now.md) | create |  |
| [Send SMS Campaign Report](actions/send-sms-campaign-report.md) | create |  |
| [Send SMS Campaign Test](actions/send-sms-campaign-test.md) | create |  |
| [Send Transactional SMS](actions/send-transactional-sms.md) | create |  |
| [Send WhatsApp Message](actions/send-whats-app-message.md) | create |  |
| [Send WhatsApp Template Approval](actions/send-whats-app-template-approval.md) | create |  |
| [Update Email Campaign Status](actions/update-email-campaign-status.md) | update |  |
| [Update SMS Campaign](actions/update-sms-campaign.md) | update |  |
| [Update SMS Campaign Status](actions/update-sms-campaign-status.md) | update |  |
| [Update WhatsApp Campaign](actions/update-whats-app-campaign.md) | update |  |
| [Upload Email Campaign Image](actions/upload-email-campaign-image.md) | create |  |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Categories Batch](actions/create-categories-batch.md) | create |  |
| [Create Category](actions/create-category.md) | create |  |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon Collection](actions/create-coupon-collection.md) | create |  |
| [Create Coupons](actions/create-coupons.md) | create |  |
| [Update Coupon Collection](actions/update-coupon-collection.md) | update |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Loyalty Tier](actions/assign-loyalty-tier.md) | create |  |
| [Associate Corporate Sub Account IP](actions/associate-corporate-sub-account-ip.md) | create |  |
| [Cancel Loyalty Transaction](actions/cancel-loyalty-transaction.md) | create |  |
| [Complete Loyalty Redeem Transaction](actions/complete-loyalty-redeem-transaction.md) | create |  |
| [Complete Loyalty Transaction](actions/complete-loyalty-transaction.md) | create |  |
| [Create Company](actions/create-company.md) | create |  |
| [Create Corporate Group](actions/create-corporate-group.md) | create |  |
| [Create Corporate Sub Account](actions/create-corporate-sub-account.md) | create |  |
| [Create Corporate Sub Account API Key](actions/create-corporate-sub-account-api-key.md) | create |  |
| [Create CRM Attribute](actions/create-crm-attribute.md) | create |  |
| [Create Loyalty Balance Definition](actions/create-loyalty-balance-definition.md) | create |  |
| [Create Loyalty Balance Limit](actions/create-loyalty-balance-limit.md) | create |  |
| [Create Loyalty Order](actions/create-loyalty-order.md) | create |  |
| [Create Loyalty Program](actions/create-loyalty-program.md) | create |  |
| [Create Loyalty Reward](actions/create-loyalty-reward.md) | create |  |
| [Create Loyalty Subscription Balances](actions/create-loyalty-subscription-balances.md) | create |  |
| [Create Loyalty Subscription Member](actions/create-loyalty-subscription-member.md) | create |  |
| [Create Loyalty Tier](actions/create-loyalty-tier.md) | create |  |
| [Create Loyalty Tier Group](actions/create-loyalty-tier-group.md) | create |  |
| [Create Loyalty Transaction](actions/create-loyalty-transaction.md) | create |  |
| [Create Loyalty Voucher](actions/create-loyalty-voucher.md) | create |  |
| [Delete Company](actions/delete-company.md) | delete |  |
| [Delete Corporate Group](actions/delete-corporate-group.md) | delete |  |
| [Delete Corporate Sub Account](actions/delete-corporate-sub-account.md) | delete |  |
| [Delete CRM Attribute](actions/delete-crm-attribute.md) | delete |  |
| [Delete Loyalty Balance Definition](actions/delete-loyalty-balance-definition.md) | delete |  |
| [Delete Loyalty Balance Limit](actions/delete-loyalty-balance-limit.md) | delete |  |
| [Delete Loyalty Contact Subscription](actions/delete-loyalty-contact-subscription.md) | delete |  |
| [Delete Loyalty Program](actions/delete-loyalty-program.md) | delete |  |
| [Delete Loyalty Subscription Members](actions/delete-loyalty-subscription-members.md) | delete |  |
| [Delete Loyalty Tier](actions/delete-loyalty-tier.md) | delete |  |
| [Delete Loyalty Tier Group](actions/delete-loyalty-tier-group.md) | delete |  |
| [Dissociate Corporate Sub Account IP](actions/dissociate-corporate-sub-account-ip.md) | update |  |
| [Get Company](actions/get-company.md) | read |  |
| [Get Corporate Group](actions/get-corporate-group.md) | read |  |
| [Get Corporate Sub Account](actions/get-corporate-sub-account.md) | read |  |
| [Get Loyalty Active Balances](actions/get-loyalty-active-balances.md) | read |  |
| [Get Loyalty Balance Definition](actions/get-loyalty-balance-definition.md) | read |  |
| [Get Loyalty Balance Limit](actions/get-loyalty-balance-limit.md) | read |  |
| [Get Loyalty Code Count](actions/get-loyalty-code-count.md) | read |  |
| [Get Loyalty Offers](actions/get-loyalty-offers.md) | read |  |
| [Get Loyalty Program](actions/get-loyalty-program.md) | read |  |
| [Get Loyalty Programs](actions/get-loyalty-programs.md) | read |  |
| [Get Loyalty Reward](actions/get-loyalty-reward.md) | read |  |
| [Get Loyalty Subscription Balances](actions/get-loyalty-subscription-balances.md) | read |  |
| [Get Loyalty Subscription Data](actions/get-loyalty-subscription-data.md) | read |  |
| [Get Loyalty Tier Group](actions/get-loyalty-tier-group.md) | read |  |
| [Get Loyalty Vouchers](actions/get-loyalty-vouchers.md) | read |  |
| [Get Master Account](actions/get-master-account.md) | read |  |
| [Import Companies](actions/import-companies.md) | create |  |
| [Link Unlink Company](actions/link-unlink-company.md) | update |  |
| [List Companies](actions/list-companies.md) | read |  |
| [List Corporate Groups](actions/list-corporate-groups.md) | read |  |
| [List Corporate IPs](actions/list-corporate-i-ps.md) | read |  |
| [List Corporate Sub Accounts](actions/list-corporate-sub-accounts.md) | read |  |
| [List CRM Company Attributes](actions/list-crm-company-attributes.md) | read |  |
| [List Loyalty Balance Definitions](actions/list-loyalty-balance-definitions.md) | read |  |
| [List Loyalty Contact Balances](actions/list-loyalty-contact-balances.md) | read |  |
| [List Loyalty Tier Groups](actions/list-loyalty-tier-groups.md) | read |  |
| [List Loyalty Tiers](actions/list-loyalty-tiers.md) | read |  |
| [List Loyalty Transaction History](actions/list-loyalty-transaction-history.md) | read |  |
| [Partially Update Loyalty Program](actions/partially-update-loyalty-program.md) | update |  |
| [Publish Loyalty Program](actions/publish-loyalty-program.md) | create |  |
| [Redeem Loyalty Voucher](actions/redeem-loyalty-voucher.md) | create |  |
| [Revoke Loyalty Vouchers](actions/revoke-loyalty-vouchers.md) | delete |  |
| [Subscribe Loyalty Program](actions/subscribe-loyalty-program.md) | create |  |
| [Toggle Corporate Sub Account Applications](actions/toggle-corporate-sub-account-applications.md) | update |  |
| [Unlink Corporate Group Sub Accounts](actions/unlink-corporate-group-sub-accounts.md) | update |  |
| [Update Company](actions/update-company.md) | update |  |
| [Update Corporate Group](actions/update-corporate-group.md) | update |  |
| [Update Corporate Sub Account Plan](actions/update-corporate-sub-account-plan.md) | update |  |
| [Update Corporate Sub Accounts Plan](actions/update-corporate-sub-accounts-plan.md) | update |  |
| [Update CRM Attribute](actions/update-crm-attribute.md) | update |  |
| [Update Ecommerce Display Currency](actions/update-ecommerce-display-currency.md) | update |  |
| [Update Loyalty Balance Definition](actions/update-loyalty-balance-definition.md) | update |  |
| [Update Loyalty Balance Limit](actions/update-loyalty-balance-limit.md) | update |  |
| [Update Loyalty Program](actions/update-loyalty-program.md) | update |  |
| [Update Loyalty Tier](actions/update-loyalty-tier.md) | update |  |
| [Update Loyalty Tier Group](actions/update-loyalty-tier-group.md) | update |  |
| [Validate Loyalty Reward](actions/validate-loyalty-reward.md) | create |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Contact Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Attribute](actions/create-contact-attribute.md) | create |  |
| [List Contact Attributes](actions/list-contact-attributes.md) | read |  |
| [Update Contact Attribute](actions/update-contact-attribute.md) | update |  |

### Contact Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Contacts](actions/export-contacts.md) | create |  |

### Contact Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Contacts](actions/import-contacts.md) | create |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contacts Batch](actions/create-contacts-batch.md) | create |  |
| [Delete Contact Attribute](actions/delete-contact-attribute.md) | delete |  |
| [Delete Contact Attribute Option](actions/delete-contact-attribute-option.md) | delete |  |
| [Get Contact Campaign Stats](actions/get-contact-campaign-stats.md) | read |  |
| [Send Double Opt-In Confirmation](actions/send-double-opt-in-confirmation.md) | create |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation Message](actions/create-conversation-message.md) | create |  |
| [Create Pushed Conversation Message](actions/create-pushed-conversation-message.md) | create |  |
| [Delete Conversation Message](actions/delete-conversation-message.md) | delete |  |
| [Delete Pushed Conversation Message](actions/delete-pushed-conversation-message.md) | delete |  |
| [Get Conversation Message](actions/get-conversation-message.md) | read |  |
| [Get Pushed Conversation Message](actions/get-pushed-conversation-message.md) | read |  |
| [Ping Conversation Agent Online](actions/ping-conversation-agent-online.md) | create |  |
| [Update Conversation Message](actions/update-conversation-message.md) | update |  |
| [Update Conversation Visitor Group](actions/update-conversation-visitor-group.md) | update |  |
| [Update Pushed Conversation Message](actions/update-pushed-conversation-message.md) | update |  |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create |  |
| [Delete Deal](actions/delete-deal.md) | delete |  |
| [Get CRM Pipeline](actions/get-crm-pipeline.md) | read |  |
| [Get Deal](actions/get-deal.md) | read |  |
| [Import Deals](actions/import-deals.md) | create |  |
| [Link Unlink Deal](actions/link-unlink-deal.md) | update |  |
| [List CRM Deal Attributes](actions/list-crm-deal-attributes.md) | read |  |
| [List CRM Pipelines](actions/list-crm-pipelines.md) | read |  |
| [List Deals](actions/list-deals.md) | read |  |
| [Update Deal](actions/update-deal.md) | update |  |

### Email Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Campaign](actions/create-email-campaign.md) | create |  |
| [Get Email Campaign](actions/get-email-campaign.md) | read |  |
| [List Email Campaigns](actions/list-email-campaigns.md) | read |  |
| [Update Email Campaign](actions/update-email-campaign.md) | update |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate Sender Domain](actions/authenticate-sender-domain.md) | update |  |
| [Create Blocked Domain](actions/create-blocked-domain.md) | create |  |
| [Create Sender](actions/create-sender.md) | create |  |
| [Create Sender Domain](actions/create-sender-domain.md) | create |  |
| [Delete Blocked Contact](actions/delete-blocked-contact.md) | delete |  |
| [Delete Blocked Domain](actions/delete-blocked-domain.md) | delete |  |
| [Delete Hard Bounces](actions/delete-hard-bounces.md) | create |  |
| [Delete Scheduled Email](actions/delete-scheduled-email.md) | delete |  |
| [Delete Sender](actions/delete-sender.md) | delete |  |
| [Delete Sender Domain](actions/delete-sender-domain.md) | delete |  |
| [Delete SMTP Log](actions/delete-smtp-log.md) | delete |  |
| [Get Scheduled Email](actions/get-scheduled-email.md) | read |  |
| [Get Sender Domain](actions/get-sender-domain.md) | read |  |
| [Get Transactional Email Content](actions/get-transactional-email-content.md) | read |  |
| [List Blocked Contacts](actions/list-blocked-contacts.md) | read |  |
| [List Blocked Domains](actions/list-blocked-domains.md) | read |  |
| [List Sender Domains](actions/list-sender-domains.md) | read |  |
| [List Sender IPs](actions/list-sender-i-ps.md) | read |  |
| [List Sender IPs by Sender](actions/list-sender-i-ps-by-sender.md) | read |  |
| [List Senders](actions/list-senders.md) | read |  |
| [Preview SMTP Template](actions/preview-smtp-template.md) | create |  |
| [Send SMTP Template Test](actions/send-smtp-template-test.md) | create |  |
| [Send Transactional Email](actions/send-transactional-email.md) | create |  |
| [Update Sender](actions/update-sender.md) | update |  |
| [Validate Sender](actions/validate-sender.md) | update |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create |  |
| [Create Events Batch](actions/create-events-batch.md) | create |  |
| [Export Webhook History](actions/export-webhook-history.md) | create |  |
| [Get Inbound Event](actions/get-inbound-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |
| [List Inbound Events](actions/list-inbound-events.md) | read |  |
| [List WhatsApp Events](actions/list-whats-app-events.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM File](actions/create-crm-file.md) | create |  |
| [Create Feed](actions/create-feed.md) | create |  |
| [Delete CRM File](actions/delete-crm-file.md) | delete |  |
| [Delete Feed](actions/delete-feed.md) | delete |  |
| [Get CRM File](actions/get-crm-file.md) | read |  |
| [Get CRM File Metadata](actions/get-crm-file-metadata.md) | read |  |
| [Get Feed](actions/get-feed.md) | read |  |
| [Get Inbound Attachment](actions/get-inbound-attachment.md) | read |  |
| [List CRM Files](actions/list-crm-files.md) | read |  |
| [List Feeds](actions/list-feeds.md) | read |  |
| [Update Feed](actions/update-feed.md) | update |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Folder](actions/create-contact-folder.md) | create |  |
| [Delete Contact Folder](actions/delete-contact-folder.md) | delete |  |
| [Get Contact Folder](actions/get-contact-folder.md) | read |  |
| [List Contact Folders](actions/list-contact-folders.md) | read |  |
| [List Lists in Folder](actions/list-lists-in-folder.md) | read |  |
| [Update Contact Folder](actions/update-contact-folder.md) | update |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |
| [Delete List](actions/delete-list.md) | delete |  |
| [Get List](actions/get-list.md) | read |  |
| [List Lists](actions/list-lists.md) | read |  |
| [Update List](actions/update-list.md) | update |  |

### List Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts in List](actions/list-contacts-in-list.md) | read |  |

### List Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contacts to List](actions/add-contacts-to-list.md) | create |  |
| [Remove Contacts from List](actions/remove-contacts-from-list.md) | delete |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Note](actions/create-crm-note.md) | create |  |
| [Delete CRM Note](actions/delete-crm-note.md) | delete |  |
| [Get CRM Note](actions/get-crm-note.md) | read |  |
| [List CRM Notes](actions/list-crm-notes.md) | read |  |
| [Update CRM Note](actions/update-crm-note.md) | update |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Ecommerce](actions/activate-ecommerce.md) | create |  |
| [Create Order Status](actions/create-order-status.md) | create |  |
| [Create Orders Batch](actions/create-orders-batch.md) | create |  |
| [Create Payment Request](actions/create-payment-request.md) | create |  |
| [Delete Payment Request](actions/delete-payment-request.md) | delete |  |
| [Get Ecommerce Attribution Metric Detail](actions/get-ecommerce-attribution-metric-detail.md) | read |  |
| [Get Ecommerce Display Currency](actions/get-ecommerce-display-currency.md) | read |  |
| [Get Payment Request](actions/get-payment-request.md) | read |  |
| [List Ecommerce Attribution Metrics](actions/list-ecommerce-attribution-metrics.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [List CRM Pipeline Details](actions/list-crm-pipeline-details.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Create Product Alert](actions/create-product-alert.md) | create |  |
| [Create Products Batch](actions/create-products-batch.md) | create |  |
| [Get Category](actions/get-category.md) | read |  |
| [Get Coupon Collection](actions/get-coupon-collection.md) | read |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Categories](actions/list-categories.md) | read |  |
| [List Coupon Collections](actions/list-coupon-collections.md) | read |  |
| [List Ecommerce Attributed Products](actions/list-ecommerce-attributed-products.md) | read |  |
| [List Products](actions/list-products.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMTP Aggregated Report](actions/get-smtp-aggregated-report.md) | read |  |
| [Get Transactional SMS Aggregated Report](actions/get-transactional-sms-aggregated-report.md) | read |  |
| [List SMTP Events](actions/list-smtp-events.md) | read |  |
| [List SMTP Reports](actions/list-smtp-reports.md) | read |  |
| [List Transactional SMS Events](actions/list-transactional-sms-events.md) | read |  |
| [List Transactional SMS Reports](actions/list-transactional-sms-reports.md) | read |  |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read |  |

### Smtp Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMTP Template](actions/create-smtp-template.md) | create |  |
| [Delete SMTP Template](actions/delete-smtp-template.md) | delete |  |
| [Get SMTP Template](actions/get-smtp-template.md) | read |  |
| [List SMTP Templates](actions/list-smtp-templates.md) | read |  |
| [Update SMTP Template](actions/update-smtp-template.md) | update |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Task](actions/create-crm-task.md) | create |  |
| [Delete CRM Task](actions/delete-crm-task.md) | delete |  |
| [Get CRM Task](actions/get-crm-task.md) | read |  |
| [List CRM Task Types](actions/list-crm-task-types.md) | read |  |
| [List CRM Tasks](actions/list-crm-tasks.md) | read |  |
| [Update CRM Task](actions/update-crm-task.md) | update |  |

### Transactional Email Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactional Emails](actions/list-transactional-emails.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Object Records Batch](actions/delete-object-records-batch.md) | delete |  |
| [List Object Records](actions/list-object-records.md) | read |  |
| [Upsert Object Records Batch](actions/upsert-object-records-batch.md) | create |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Corporate SSO Token](actions/create-corporate-sso-token.md) | create |  |
| [Create Corporate Sub Account SSO Token](actions/create-corporate-sub-account-sso-token.md) | create |  |
| [Get Corporate Invited User Permissions](actions/get-corporate-invited-user-permissions.md) | read |  |
| [Get Corporate User Permissions](actions/get-corporate-user-permissions.md) | read |  |
| [Get Organization User Permissions](actions/get-organization-user-permissions.md) | read |  |
| [Invite Corporate Admin User](actions/invite-corporate-admin-user.md) | create |  |
| [Invite Organization User](actions/invite-organization-user.md) | create |  |
| [List Corporate Invited Users](actions/list-corporate-invited-users.md) | read |  |
| [List Organization Activities](actions/list-organization-activities.md) | read |  |
| [List Organization Invited Users](actions/list-organization-invited-users.md) | read |  |
| [Revoke Corporate User](actions/revoke-corporate-user.md) | delete |  |
| [Revoke Organization User Permission](actions/revoke-organization-user-permission.md) | update |  |
| [Update Corporate User Invitation](actions/update-corporate-user-invitation.md) | update |  |
| [Update Corporate User Permissions](actions/update-corporate-user-permissions.md) | update |  |
| [Update Organization User Invitation](actions/update-organization-user-invitation.md) | update |  |
| [Update Organization User Permissions](actions/update-organization-user-permissions.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Get Process](actions/get-process.md) | read |  |
| [List Processes](actions/list-processes.md) | read |  |

