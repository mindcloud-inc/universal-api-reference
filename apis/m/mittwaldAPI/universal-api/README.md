# <img src="https://images.mindcloud.co/apps/icons/mittwald-icon_1775760520202.png" alt="mittwald logo" width="28" height="28"> mittwald: Universal API

Official API wrapper for mittwald hosting, project, infrastructure, and account resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mittwaldAPI/latest
- **Category:** IT Operations / DevOps
- **Actions:** 102
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mittwald.de
- **Vendor API docs:** https://api.mittwald.de/v2/openapi.json

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (102)

### Ai Hosting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer AI Hosting](actions/get-customer-ai-hosting.md) | read | Retrieves customer AI hosting details from mittwald API. |
| [Get Project AI Hosting](actions/get-project-ai-hosting.md) | read | Retrieves project AI hosting details from mittwald API. |

### Ai Hosting Model

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer AI Hosting Models](actions/list-customer-ai-hosting-models.md) | read | Retrieves customer AI hosting models from mittwald API. |
| [List Project AI Hosting Models](actions/list-project-ai-hosting-models.md) | read | Retrieves project AI hosting models from mittwald API. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer AI Hosting Key](actions/get-customer-ai-hosting-key.md) | read | Retrieves a customer AI hosting key from mittwald API. |
| [Get Project AI Hosting Key](actions/get-project-ai-hosting-key.md) | read | Retrieves a project AI hosting key from mittwald API. |
| [List Customer AI Hosting Keys](actions/list-customer-ai-hosting-keys.md) | read | Retrieves customer AI hosting keys from mittwald API. |
| [List Project AI Hosting Keys](actions/list-project-ai-hosting-keys.md) | read | Retrieves project AI hosting keys from mittwald API. |

### App Installation

| Action | Operation | Description |
| --- | --- | --- |
| [List Project App Installations](actions/list-project-app-installations.md) | read | Retrieves project app installations from mittwald API. |

### App Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Version](actions/get-app-version.md) | read | Retrieves app version from mittwald API. |
| [List App Version Update Candidates](actions/list-app-version-update-candidates.md) | read | Retrieves app version update candidates from mittwald API. |
| [List App Versions](actions/list-app-versions.md) | read | Retrieves app versions from mittwald API. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get App](actions/get-app.md) | read | Retrieves app from mittwald API. |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from mittwald API. |

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Get Article](actions/get-article.md) | read | Retrieves article from mittwald API. |
| [List Articles](actions/list-articles.md) | read | Retrieves articles from mittwald API. |

### Backup

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Backups](actions/list-project-backups.md) | read | Retrieves project backups from mittwald API. |

### Backup Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Backup Schedules](actions/list-project-backup-schedules.md) | read | Retrieves project backup schedules from mittwald API. |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mail Address Contract](actions/get-mail-address-contract.md) | read | Retrieves a mail address contract from mittwald API. |
| [Get Project Contract](actions/get-project-contract.md) | read | Retrieves a project's contract from mittwald API. |
| [Get Server Contract](actions/get-server-contract.md) | read | Retrieves a server contract from mittwald API. |
| [List Customer Contracts](actions/list-customer-contracts.md) | read | Retrieves customer contracts from mittwald API. |

### Contributor

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contributor](actions/get-contributor.md) | read | Retrieves contributor from mittwald API. |
| [List Contributors](actions/list-contributors.md) | read | Retrieves contributors from mittwald API. |

### Conversation Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation Category](actions/get-conversation-category.md) | read | Retrieves conversation category from mittwald API. |
| [List Conversation Categories](actions/list-conversation-categories.md) | read | Retrieves conversation categories from mittwald API. |

### Conversation Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Conversation Preferences](actions/get-customer-conversation-preferences.md) | read | Retrieves customer conversation preferences from mittwald API. |

### Cronjob

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Cronjobs](actions/list-project-cronjobs.md) | read | Retrieves project cronjobs from mittwald API. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves customer from mittwald API. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from mittwald API. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [List Project MySQL Databases](actions/list-project-mysql-databases.md) | read | Retrieves project MySQL databases from mittwald API. |
| [List Project Redis Databases](actions/list-project-redis-databases.md) | read | Retrieves project Redis databases from mittwald API. |

### Delivery Box

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Delivery Boxes](actions/list-project-delivery-boxes.md) | read | Retrieves project delivery boxes from mittwald API. |

### Dns Zone

| Action | Operation | Description |
| --- | --- | --- |
| [List Project DNS Zones](actions/list-project-dns-zones.md) | read | Retrieves project DNS zones from mittwald API. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Domains](actions/list-project-domains.md) | read | Retrieves project domains from mittwald API. |

### Domain Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain Suggestions](actions/list-domain-suggestions.md) | read | Retrieves AI-powered domain suggestions from mittwald API. |

### Domain Tld

| Action | Operation | Description |
| --- | --- | --- |
| [List Domain TLDs](actions/list-domain-tlds.md) | read | Retrieves domain TLDs from mittwald API. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mail Address](actions/get-mail-address.md) | read | Retrieves mail address from mittwald API. |
| [List Mail Addresses](actions/list-mail-addresses.md) | read | Retrieves mail addresses from mittwald API. |
| [List Project Mail Addresses](actions/list-project-mail-addresses.md) | read | Retrieves project mail addresses from mittwald API. |

### Extension

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extension](actions/get-extension.md) | read | Retrieves extension from mittwald API. |
| [Get Project Extension](actions/get-project-extension.md) | read | Retrieves project extension from mittwald API. |
| [List Extensions](actions/list-extensions.md) | read | Retrieves extensions from mittwald API. |

### Extension Chargability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extension Chargability](actions/get-extension-chargability.md) | read | Retrieves whether an extension is chargeable from mittwald API. |

### File Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Metadata](actions/get-file-metadata.md) | read | Retrieves file metadata from mittwald API. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project File Content](actions/get-project-file-content.md) | read | Retrieves project file content from mittwald API. |
| [Get Project File Info](actions/get-project-file-info.md) | read | Retrieves project file information from mittwald API. |

### Filesystem Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Filesystem Disk Usage](actions/get-project-filesystem-disk-usage.md) | read | Retrieves project filesystem disk usage from mittwald API. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Filesystem Directories](actions/list-project-filesystem-directories.md) | read | Retrieves project filesystem directories from mittwald API. |

### Ingress

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ingress](actions/get-ingress.md) | read | Retrieves ingress from mittwald API. |
| [List Ingresses](actions/list-ingresses.md) | read | Retrieves ingresses from mittwald API. |
| [List Project Ingresses](actions/list-project-ingresses.md) | read | Retrieves project ingresses from mittwald API. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Invites](actions/list-project-invites.md) | read | Retrieves project invites from mittwald API. |

### Invoice Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Invoice Settings](actions/get-customer-invoice-settings.md) | read | Retrieves customer invoice settings from mittwald API. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Invoices](actions/list-customer-invoices.md) | read | Retrieves customer invoices from mittwald API. |

### Jwt Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project JWT](actions/get-project-jwt.md) | read | Retrieves a project JWT token from mittwald API. |

### Legal Competence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Legal Competence](actions/get-customer-legal-competence.md) | read | Retrieves a customer's legal competence status from mittwald API. |

### Mail Address Backup

| Action | Operation | Description |
| --- | --- | --- |
| [List Mail Address Backups](actions/list-mail-address-backups.md) | read | Retrieves mail address backups from mittwald API. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Membership](actions/get-customer-membership.md) | read | Retrieves customer membership from mittwald API. |
| [Get Project Membership](actions/get-project-membership.md) | read | Retrieves project membership from mittwald API. |
| [Get Project Self Membership](actions/get-project-self-membership.md) | read | Retrieves your project membership from mittwald API. |
| [List All Customer Memberships](actions/list-all-customer-memberships.md) | read | Retrieves all customer memberships from mittwald API. |
| [List Customer Memberships](actions/list-customer-memberships.md) | read | Retrieves customer memberships from mittwald API. |
| [List Project Memberships](actions/list-project-memberships.md) | read | Retrieves project memberships from mittwald API. |
| [List Project Memberships For Project](actions/list-project-memberships-for-project.md) | read | Retrieves project memberships for a project from mittwald API. |

### Mfa Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Self MFA Status](actions/get-self-mfa-status.md) | read | Retrieves your MFA status from mittwald API. |

### Mysql Version

| Action | Operation | Description |
| --- | --- | --- |
| [List MySQL Versions](actions/list-mysql-versions.md) | read | Retrieves MySQL versions from mittwald API. |

### Newsletter Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Newsletter Subscription](actions/get-newsletter-subscription.md) | read | Retrieves newsletter subscription status from mittwald API. |

### Notification Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Unread Counts](actions/get-notification-unread-counts.md) | read | Retrieves unread notification counts from mittwald API. |

### Notification Counts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Unread Counts Alias](actions/get-notification-unread-counts-alias.md) | read | Retrieves unread notification counts from mittwald API. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves unread notifications from mittwald API. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Extension Orders](actions/list-customer-extension-orders.md) | read | Retrieves customer extension orders from mittwald API. |
| [List Customer Orders](actions/list-customer-orders.md) | read | Retrieves customer orders from mittwald API. |
| [List Project Extension Orders](actions/list-project-extension-orders.md) | read | Retrieves project extension orders from mittwald API. |
| [List Project Orders](actions/list-project-orders.md) | read | Retrieves project orders from mittwald API. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Billing Portal](actions/get-customer-billing-portal.md) | read | Retrieves a customer billing portal link from mittwald API. |
| [List Project Page Insights](actions/list-project-page-insights.md) | read | Retrieves project page insights from mittwald API. |

### Password Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Password Updated At](actions/get-password-updated-at.md) | read | Retrieves your latest password change timestamp from mittwald API. |

### Project License

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Licenses](actions/list-project-licenses.md) | read | Retrieves project licenses from mittwald API. |

### Project Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Services](actions/list-project-services.md) | read | Retrieves project services from mittwald API. |

### Project Stack

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Stacks](actions/list-project-stacks.md) | read | Retrieves project stacks from mittwald API. |

### Project Volume

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Volumes](actions/list-project-volumes.md) | read | Retrieves project volumes from mittwald API. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/get-current-user.md) | read | Retrieves projects from mittwald API. |
| [Get Project](actions/get-project.md) | read | Retrieves project from mittwald API. |

### Redis Version

| Action | Operation | Description |
| --- | --- | --- |
| [List Redis Versions](actions/list-redis-versions.md) | read | Retrieves Redis versions from mittwald API. |

### Registry

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Registries](actions/list-project-registries.md) | read | Retrieves project registries from mittwald API. |

### Server

| Action | Operation | Description |
| --- | --- | --- |
| [Get Server](actions/get-server.md) | read | Retrieves server from mittwald API. |
| [List Servers](actions/list-servers.md) | read | Retrieves servers from mittwald API. |

### Storage Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Storage Space Statistics](actions/get-project-storage-space-statistics.md) | read | Retrieves project storage space statistics from mittwald API. |
| [Get Server Storage Space Statistics](actions/get-server-storage-space-statistics.md) | read | Retrieves server storage statistics from mittwald API. |

### System Software

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Software](actions/get-system-software.md) | read | Retrieves system software from mittwald API. |
| [List System Softwares](actions/list-system-softwares.md) | read | Retrieves system softwares from mittwald API. |

### System Software Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Software Version](actions/get-system-software-version.md) | read | Retrieves system software version from mittwald API. |
| [List System Software Versions](actions/list-system-software-versions.md) | read | Retrieves system software versions from mittwald API. |

### Tld Contact Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get TLD Contact Schemas](actions/get-tld-contact-schemas.md) | read | Retrieves TLD contact schemas from mittwald API. |

### User Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [List User Feedback](actions/list-user-feedback.md) | read | Retrieves user feedback from mittwald API. |

### User Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Settings](actions/get-user-settings.md) | read | Retrieves user settings from mittwald API. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Self Personal Information](actions/get-self-personal-information.md) | read | Retrieves your personal information from mittwald API. |
| [Get User](actions/get-user.md) | read | Retrieves user from mittwald API. |
| [List Project SFTP Users](actions/list-project-sftp-users.md) | read | Retrieves project SFTP users from mittwald API. |
| [List Project SSH Users](actions/list-project-ssh-users.md) | read | Retrieves project SSH users from mittwald API. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Wallet](actions/get-customer-wallet.md) | read | Retrieves a customer's wallet from mittwald API. |

