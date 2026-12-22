# <img src="https://images.mindcloud.co/apps/icons/acronis_1777386807541.png" alt="Acronis logo" width="28" height="28"> Acronis: Universal API

Manage Acronis Cyber Protect Cloud tenants, services, users, resources, protection plans, tasks, and events through the official Acronis platform APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/acronis/latest
- **Category:** Content & Files / Storage
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.acronis.com/
- **Vendor API docs:** https://developer.acronis.com/doc/outbound/apis/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tenants](actions/list-tenants.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acronis/actions/list-tenants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Offering Item

| Action | Operation | Description |
| --- | --- | --- |
| [Change Tenant Quotas](actions/change-tenant-quotas.md) | update | Updates tenant offering item quotas in Acronis. |
| [List Tenant Offering Items](actions/list-tenant-offering-items.md) | read | Retrieves available offering items for a tenant in Acronis. |
| [Switch Tenant Service Edition](actions/switch-tenant-service-edition.md) | update | Switches a tenant service edition in Acronis. |
| [Toggle Tenant Offering Item](actions/toggle-tenant-offering-item.md) | update | Enables or disables a tenant offering item in Acronis. |

### Protection Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Apply Protection Plan To Resources](actions/apply-protection-plan-to-resources.md) | update | Applies a protection plan to resources in Acronis. |
| [Create Protection Plan](actions/create-protection-plan.md) | create | Creates a new protection plan in Acronis. |
| [Delete Protection Plan](actions/delete-protection-plan.md) | delete | Deletes an existing protection plan from Acronis. |
| [List Applicable Plans For Resource](actions/list-applicable-plans-for-resource.md) | read | Retrieves protection plans applicable to a resource in Acronis. |
| [List Protection Plans](actions/list-protection-plans.md) | read | Retrieves protection plans and policies from Acronis. |
| [Revoke Protection Plans From Resources](actions/revoke-protection-plans-from-resources.md) | update | Revokes protection plans from resources in Acronis. |
| [Start Policy Execution](actions/start-policy-execution.md) | update | Starts execution of a protection policy in Acronis. |
| [Update Protection Plan](actions/update-protection-plan.md) | update | Updates an existing protection plan in Acronis. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Details](actions/get-resource-details.md) | read | Retrieves detailed information about a resource from Acronis. |
| [List Resources](actions/list-resources.md) | read | Retrieves a list of resources from Acronis. |
| [List Resources By Type](actions/list-resources-by-type.md) | read | Retrieves resources by type from Acronis. |
| [Search Resources](actions/search-resources.md) | read | Finds resources in Acronis by search expression. |

### Resource Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Protection Status](actions/get-resource-protection-status.md) | read | Retrieves protection statuses for resources from Acronis. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read | Retrieves a service from Acronis. |
| [List Platform Services](actions/list-platform-services.md) | read | Retrieves all platform services from Acronis. |
| [List Tenant Services](actions/list-tenant-services.md) | read | Retrieves services enabled for a tenant in Acronis. |

### Service Binding

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Service For Sub-Tenant](actions/disable-service-for-sub-tenant.md) | delete | Disables a service for a sub-tenant in Acronis. |
| [Enable Service For Sub-Tenant](actions/enable-service-for-sub-tenant.md) | create | Enables a service for a sub-tenant in Acronis. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Acronis. |

### Tenant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tenant](actions/create-tenant.md) | create | Creates a new tenant in Acronis. |
| [Delete Tenant](actions/delete-tenant.md) | delete | Deletes an existing tenant from Acronis. |
| [Disable Tenant](actions/disable-tenant.md) | update | Disables an existing tenant in Acronis. |
| [Get Tenant](actions/get-tenant.md) | read | Retrieves a tenant from Acronis. |
| [List Child Tenants](actions/list-child-tenants.md) | read | Retrieves child tenants for a tenant in Acronis. |
| [List Tenants](actions/list-tenants.md) | read | Retrieves a list of tenants from Acronis. |
| [Update Tenant](actions/update-tenant.md) | update | Updates an existing tenant in Acronis. |

### Tenant Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenant Production Start Date](actions/get-tenant-production-start-date.md) | read | Retrieves a tenant's production start date from Acronis. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Check User Login Availability](actions/check-user-login-availability.md) | read | Checks whether a user login is available in Acronis. |
| [Create User](actions/create-user.md) | create | Creates a new user account in Acronis. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user account from Acronis. |
| [Get User](actions/get-user.md) | read | Retrieves a user account from Acronis. |
| [Update User Email](actions/update-user-email.md) | update | Updates a user's email address in Acronis. |

### User Access Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Access Policies](actions/get-user-access-policies.md) | read | Retrieves access policies for a user in Acronis. |
| [Update User Access Policies](actions/update-user-access-policies.md) | update | Updates access policies for a user in Acronis. |

### User Activation

| Action | Operation | Description |
| --- | --- | --- |
| [Send User Activation Email](actions/send-user-activation-email.md) | create | Sends a user activation email from Acronis. |
| [Set User Password](actions/set-user-password.md) | update | Sets a user's password to activate the account in Acronis. |

