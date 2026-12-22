# <img src="https://images.mindcloud.co/apps/icons/maildrip-logo_1775510620515.jpeg" alt="Maildrip logo" width="28" height="28"> Maildrip: Universal API

Create campaigns, manage contacts, and automate email marketing

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/maildrip/latest
- **Category:** Marketing
- **Actions:** 167
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://maildrip.io
- **Vendor API docs:** https://api.maildrip.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get user details](actions/get-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (167)

### Aiassistant

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze email subject or body content and provide a performance report](actions/analyze-email-subject-or-body-content-and-provide-a-performance-report.md) | read |  |
| [Fix and optimize manual email content using AI and analysis report (paid users only)](actions/fix-and-optimize-manual-email-content-using-ai-and-analysis-report-paid-users-only.md) | update |  |
| [Generate email subject or body content using AI](actions/generate-email-subject-or-body-content-using-ai.md) | create |  |
| [Perform a detailed analysis of email content and provide manual recommendations (paid users only)](actions/perform-a-detailed-analysis-of-email-content-and-provide-manual-recommendations-paid-users-only.md) | create |  |

### Aitemplate

| Action | Operation | Description |
| --- | --- | --- |
| [Generate a new AI email template from a natural language prompt](actions/generate-a-new-ai-email-template-from-a-natural-language-prompt.md) | create |  |
| [Iteratively improve an existing AI-generated email template](actions/iteratively-improve-an-existing-ai-generated-email-template.md) | create |  |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete an attachment from a email](actions/delete-an-attachment-from-a-email.md) | delete |  |
| [Upload attachment To An Email](actions/upload-attachment-to-an-email.md) | create |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Add a user to the campaign](actions/add-a-user-to-the-campaign.md) | create |  |
| [Add an email to a campaign](actions/add-an-email-to-a-campaign.md) | create |  |
| [Create a new campaign](actions/create-a-new-campaign.md) | create |  |
| [Delete a campaign variable](actions/delete-a-campaign-variable.md) | delete |  |
| [Delete an email from a campaign](actions/delete-an-email-from-a-campaign.md) | delete |  |
| [Delete campaign](actions/delete-campaign.md) | delete |  |
| [Delete user from campaign](actions/delete-user-from-campaign.md) | delete |  |
| [Duplicate an existing campaign](actions/duplicate-an-existing-campaign.md) | create |  |
| [Edit campaign variables](actions/edit-campaign-variables.md) | update |  |
| [Get an email by ID for a specific campaign](actions/get-an-email-by-id-for-a-specific-campaign.md) | read |  |
| [Get campaign variables](actions/get-campaign-variables.md) | read |  |
| [Get emails for a specific recipient in a campaign](actions/get-emails-for-a-specific-recipient-in-a-campaign.md) | read |  |
| [Get landing page details for a campaign](actions/get-landing-page-details-for-a-campaign.md) | read |  |
| [Import contacts from groups to a campaign](actions/import-contacts-from-groups-to-a-campaign.md) | create |  |
| [Import contacts to a campaign](actions/import-contacts-to-a-campaign.md) | create |  |
| [Join a campaign as a guest](actions/join-a-campaign-as-a-guest.md) | create |  |
| [Preview contacts in segment for campaign](actions/preview-contacts-in-segment-for-campaign.md) | read |  |
| [Reorder emails in a campaign](actions/reorder-emails-in-a-campaign.md) | update |  |
| [Restore draft email to drafts](actions/restore-draft-email-to-drafts.md) | update |  |
| [Restore draft email to editing](actions/restore-draft-email-to-editing.md) | read |  |
| [Retrieve a campaign by ID](actions/retrieve-a-campaign-by-id.md) | read |  |
| [Retrieve active emails of a campaign](actions/retrieve-active-emails-of-a-campaign.md) | read |  |
| [Retrieve campaigns](actions/retrieve-campaigns.md) | read |  |
| [Retrieve data of a campaign](actions/retrieve-data-of-a-campaign.md) | read |  |
| [Retrieve deleted emails of a campaign](actions/retrieve-deleted-emails-of-a-campaign.md) | read |  |
| [Retrieve draft emails of a campaign](actions/retrieve-draft-emails-of-a-campaign.md) | read |  |
| [Retrieve users associated with a campaign](actions/retrieve-users-associated-with-a-campaign.md) | read |  |
| [Save email draft for a campaign](actions/save-email-draft-for-a-campaign.md) | update |  |
| [Send a test mail for the campaign](actions/send-a-test-mail-for-the-campaign.md) | create |  |
| [Send email to trash](actions/send-email-to-trash.md) | delete |  |
| [Set campaign to target a dynamic segment](actions/set-campaign-to-target-a-dynamic-segment.md) | update |  |
| [Update campaign interval](actions/update-campaign-interval.md) | update |  |
| [Update campaign status](actions/update-campaign-status.md) | update |  |
| [Update email configuration for a campaign](actions/update-email-configuration-for-a-campaign.md) | update |  |
| [Update email content for a campaign](actions/update-email-content-for-a-campaign.md) | update |  |
| [Update landing page details for a campaign](actions/update-landing-page-details-for-a-campaign.md) | update |  |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI assistant capabilities](actions/get-ai-assistant-capabilities.md) | read |  |
| [Get suggested prompts for the chat interface](actions/get-suggested-prompts-for-the-chat-interface.md) | read |  |
| [Send a chat message to the AI assistant](actions/send-a-chat-message-to-the-ai-assistant.md) | create |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add a contact](actions/add-a-contact.md) | create |  |
| [Add contacts in bulk to a group](actions/add-contacts-in-bulk-to-a-group.md) | create |  |
| [Create a new contacts group](actions/create-a-new-contacts-group.md) | create |  |
| [Delete a contact from a specific group](actions/delete-a-contact-from-a-specific-group.md) | delete |  |
| [Delete a contact group](actions/delete-a-contact-group.md) | delete |  |
| [Edit a contact](actions/edit-a-contact.md) | update |  |
| [Get all contact groups](actions/get-all-contact-groups.md) | read |  |
| [Get all distinct metadata attribute keys for user's contacts](actions/get-all-distinct-metadata-attribute-keys-for-user-s-contacts.md) | read |  |
| [Get contact count by attribute filters](actions/get-contact-count-by-attribute-filters.md) | read |  |
| [Get contacts in a specific group or all contacts](actions/get-contacts-in-a-specific-group-or-all-contacts.md) | read |  |
| [Manually trigger segment re-evaluation](actions/manually-trigger-segment-re-evaluation.md) | create |  |
| [Modify contacts by adding them to specified groups and optionally to a campaign.](actions/modify-contacts-by-adding-them-to-specified-groups-and-optionally-to-a-campaign.md) | update |  |
| [Remove contacts from a group or delete them entirely (asynchronous).](actions/remove-contacts-from-a-group-or-delete-them-entirely-asynchronous.md) | delete |  |
| [Update contact group description](actions/update-contact-group-description.md) | update |  |
| [Update metadata attributes for multiple contacts](actions/update-metadata-attributes-for-multiple-contacts.md) | update |  |

### Fraudmanagement

| Action | Operation | Description |
| --- | --- | --- |
| [Get account health status](actions/get-account-health-status.md) | read |  |
| [Submit an appeal for account blocking](actions/submit-an-appeal-for-account-blocking.md) | create |  |

### Identify

| Action | Operation | Description |
| --- | --- | --- |
| [Identify a contact and sync attributes from your app](actions/identify-a-contact-and-sync-attributes-from-your-app.md) | create |  |
| [Platform-internal identify — sync dashboard user attributes](actions/platform-internal-identify-sync-dashboard-user-attributes.md) | create |  |

### Instantemail

| Action | Operation | Description |
| --- | --- | --- |
| [Clone an instant email](actions/clone-an-instant-email.md) | create |  |
| [Create an instant email](actions/create-an-instant-email.md) | create |  |
| [Delete instant email by ID](actions/delete-instant-email-by-id.md) | delete |  |
| [Edit instant email](actions/edit-instant-email.md) | update |  |
| [Get instant email by ID](actions/get-instant-email-by-id.md) | read |  |
| [Import contact groups to an instant email](actions/import-contact-groups-to-an-instant-email.md) | create |  |
| [Import CSV contacts to an instant email](actions/import-csv-contacts-to-an-instant-email.md) | create |  |
| [Retrieve instant emails](actions/retrieve-instant-emails.md) | read |  |
| [Save email as draft](actions/save-email-as-draft.md) | update |  |
| [Send a test mail for an instant email](actions/send-a-test-mail-for-an-instant-email.md) | create |  |

### Landingpage

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a landing page by ID](actions/delete-a-landing-page-by-id.md) | delete |  |
| [Get landing page by ID](actions/get-landing-page-by-id.md) | read |  |
| [Get landing pages](actions/get-landing-pages.md) | read |  |

### Mcp

| Action | Operation | Description |
| --- | --- | --- |
| [Execute an MCP tool](actions/execute-an-mcp-tool.md) | create |  |
| [Get details about a specific tool](actions/get-details-about-a-specific-tool.md) | read |  |
| [Get MCP server information and capabilities](actions/get-mcp-server-information-and-capabilities.md) | read |  |
| [List all available MCP tools](actions/list-all-available-mcp-tools.md) | read |  |

### Mumara

| Action | Operation | Description |
| --- | --- | --- |
| [Add a new sending node to a domain group](actions/add-a-new-sending-node-to-a-domain-group.md) | create |  |
| [Add a new user to Mumara](actions/add-a-new-user-to-mumara.md) | create |  |
| [Delete a sending domain from Mumara](actions/delete-a-sending-domain-from-mumara.md) | delete |  |
| [Delete a user from Mumara](actions/delete-a-user-from-mumara.md) | delete |  |
| [Get details of a specific sending node](actions/get-details-of-a-specific-sending-node.md) | read |  |
| [Get sending domains from Mumara](actions/get-sending-domains-from-mumara.md) | read |  |
| [Retrieve sending nodes from Mumara](actions/retrieve-sending-nodes-from-mumara.md) | read |  |
| [Update a user in Mumara](actions/update-a-user-in-mumara.md) | update |  |
| [Update sending node status](actions/update-sending-node-status.md) | update |  |

### Mumaradomain

| Action | Operation | Description |
| --- | --- | --- |
| [Verify domain DNS records](actions/verify-domain-dns-records.md) | read |  |

### Mumaraemail

| Action | Operation | Description |
| --- | --- | --- |
| [Send email via Mumara](actions/send-email-via-mumara.md) | create |  |

### Mumarawebhook

| Action | Operation | Description |
| --- | --- | --- |
| [Receive webhook from Mumara](actions/receive-webhook-from-mumara.md) | create |  |

### Oauth

| Action | Operation | Description |
| --- | --- | --- |
| [Google OAuth signup or login](actions/google-oauth-signup-or-login.md) | create |  |

### Onboarding

| Action | Operation | Description |
| --- | --- | --- |
| [Send onboarding test mail using dedicated test domains](actions/send-onboarding-test-mail-using-dedicated-test-domains.md) | create |  |

### Optinpage

| Action | Operation | Description |
| --- | --- | --- |
| [Add contact to opt-in page's groups](actions/add-contact-to-opt-in-page-s-groups.md) | create |  |
| [Atomically create a contact group and attach it to an opt-in page](actions/atomically-create-a-contact-group-and-attach-it-to-an-opt-in-page.md) | create |  |
| [Atomically create a draft campaign + draft email for an opt-in page](actions/atomically-create-a-draft-campaign-draft-email-for-an-opt-in-page.md) | create |  |
| [Create a new opt-in page](actions/create-a-new-opt-in-page.md) | create |  |
| [Delete an opt-in page by ID](actions/delete-an-opt-in-page-by-id.md) | delete |  |
| [Get a published opt-in page by ID (public, no auth required)](actions/get-a-published-opt-in-page-by-id-public-no-auth-required.md) | read |  |
| [Get an opt-in page by ID](actions/get-an-opt-in-page-by-id.md) | read |  |
| [Get contact counts for an opt-in page's linked groups](actions/get-contact-counts-for-an-opt-in-page-s-linked-groups.md) | read |  |
| [Get opt-in pages](actions/get-opt-in-pages.md) | read |  |
| [Get page, setup, checklist, and stats in a single call](actions/get-page-setup-checklist-and-stats-in-a-single-call.md) | read |  |
| [Get pre-publish checklist for an opt-in page](actions/get-pre-publish-checklist-for-an-opt-in-page.md) | read |  |
| [Get UTM attribution breakdown for an opt-in page's signups](actions/get-utm-attribution-breakdown-for-an-opt-in-page-s-signups.md) | read |  |
| [Partially update an opt-in page (e.g. rename)](actions/partially-update-an-opt-in-page-eg-rename.md) | update |  |
| [Publish an opt-in page](actions/publish-an-opt-in-page.md) | update |  |
| [Unpublish an opt-in page](actions/unpublish-an-opt-in-page.md) | update |  |
| [Upload image for an opt-in page](actions/upload-image-for-an-opt-in-page.md) | create |  |
| [Verify the setup health of an opt-in page](actions/verify-the-setup-health-of-an-opt-in-page.md) | read |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Add a new card for the user](actions/add-a-new-card-for-the-user.md) | create |  |
| [Authorize a transaction](actions/authorize-a-transaction.md) | create |  |
| [Cancel a subscription](actions/cancel-a-subscription.md) | read |  |
| [Cancel an active subscription for a user](actions/cancel-an-active-subscription-for-a-user.md) | update |  |
| [Create a new subscription for a user](actions/create-a-new-subscription-for-a-user.md) | create |  |
| [Create a pay-as-you-go transaction](actions/create-a-pay-as-you-go-transaction.md) | create |  |
| [Create a payment intent](actions/create-a-payment-intent.md) | create |  |
| [Create a subscription](actions/create-a-subscription.md) | create |  |
| [Create a top-up transaction](actions/create-a-top-up-transaction.md) | create |  |
| [Delete a card](actions/delete-a-card.md) | delete |  |
| [Delete a user's card](actions/delete-a-user-s-card.md) | delete |  |
| [Get top-up rate](actions/get-top-up-rate.md) | read |  |
| [Get updated pay-as-you-go rate](actions/get-updated-pay-as-you-go-rate.md) | read |  |
| [Get user's saved cards from Paystack](actions/get-user-s-saved-cards-from-paystack.md) | read |  |
| [Get user transactions](actions/get-user-transactions.md) | read |  |
| [Reactivate a canceled subscription for a user](actions/reactivate-a-canceled-subscription-for-a-user.md) | update |  |
| [Retrieve the user's saved cards](actions/retrieve-the-user-s-saved-cards.md) | read |  |
| [Set a card as default](actions/set-a-card-as-default.md) | update |  |
| [Set a user's card as the default card](actions/set-a-user-s-card-as-the-default-card.md) | update |  |
| [Top up subscription wallet](actions/top-up-subscription-wallet.md) | create |  |
| [Update a user's subscription plan](actions/update-a-user-s-subscription-plan.md) | update |  |
| [Update subscription plan](actions/update-subscription-plan.md) | update |  |
| [Validate a payment intent](actions/validate-a-payment-intent.md) | create |  |
| [Verify a Paystack transaction](actions/verify-a-paystack-transaction.md) | read |  |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get all available plans](actions/get-all-available-plans.md) | read |  |

### Promo

| Action | Operation | Description |
| --- | --- | --- |
| [Get all active promos](actions/get-all-active-promos.md) | read |  |
| [Get all available subscription plans with IDs](actions/get-all-available-subscription-plans-with-ids.md) | read |  |
| [Get promo pricing for a plan (public - all users see promo prices)](actions/get-promo-pricing-for-a-plan-public-all-users-see-promo-prices.md) | read |  |
| [Record promo usage when user subscribes](actions/record-promo-usage-when-user-subscribes.md) | create |  |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get segment statistics](actions/get-segment-statistics.md) | read |  |
| [Preview segment membership without saving](actions/preview-segment-membership-without-saving.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Clone a public template or user-owned template](actions/clone-a-public-template-or-user-owned-template.md) | create |  |
| [Get public templates with filtering and sorting](actions/get-public-templates-with-filtering-and-sorting.md) | read |  |
| [Manually regenerate AI review (costs 5 AI credits)](actions/manually-regenerate-ai-review-costs5-ai-credits.md) | create |  |
| [Rename a user-owned template](actions/rename-a-user-owned-template.md) | update |  |
| [Retrieve User Templates](actions/retrieve-user-templates.md) | read |  |
| [Toggle template public/private (triggers AI review on first publish)](actions/toggle-template-public-private-triggers-ai-review-on-first-publish.md) | update |  |

### Transactionalemail

| Action | Operation | Description |
| --- | --- | --- |
| [Send a transactional email using a template](actions/send-a-transactional-email-using-a-template.md) | create |  |
| [Send a transactional email with raw data](actions/send-a-transactional-email-with-raw-data.md) | create |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Change user password](actions/change-user-password.md) | update |  |
| [Deactivate the account of the logged-in user](actions/deactivate-the-account-of-the-logged-in-user.md) | update |  |
| [Get API credentials](actions/get-api-credentials.md) | read |  |
| [Get user details](actions/get-user-details.md) | read |  |
| [Login to the application](actions/login-to-the-application.md) | create |  |
| [Reactivate a deactivated account](actions/reactivate-a-deactivated-account.md) | create |  |
| [Register a new user](actions/register-a-new-user.md) | create |  |
| [Resend verification email](actions/resend-verification-email.md) | create |  |
| [Reset password using the reset password hash](actions/reset-password-using-the-reset-password-hash.md) | create |  |
| [Send reset password email](actions/send-reset-password-email.md) | create |  |
| [Update account settings for the logged-in user](actions/update-account-settings-for-the-logged-in-user.md) | update |  |
| [Update email settings for the logged-in user](actions/update-email-settings-for-the-logged-in-user.md) | update |  |
| [Update the low credit limit for email credits](actions/update-the-low-credit-limit-for-email-credits.md) | update |  |
| [Upload profile photo for the user](actions/upload-profile-photo-for-the-user.md) | create |  |

