# <img src="https://images.mindcloud.co/apps/icons/buildchatbot-icon-square_1775507499424.png" alt="BuildChatbot logo" width="28" height="28"> BuildChatbot: Universal API

BuildChatbot lets teams create, manage, and embed AI chatbots, bot content sources, chat history, live-chat handoff, tenant metrics, and integration settings through the provider's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/buildChatbot/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://buildchatbot.ai/
- **Vendor API docs:** https://documenter.getpostman.com/view/27680478/2s9YR6baAb

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tenant Bots](actions/list-tenant-bots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-tenant-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Tenant Bots](actions/list-tenant-bots.md) | read | Retrieves tenant bot records from BuildChatbot. |
| [List User Bots](actions/list-user-bots.md) | read | Retrieves user bot records from BuildChatbot. |

### Coupon Discount

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coupon Discount Percent](actions/get-coupon-discount-percent.md) | read | Retrieves a coupon discount percent from BuildChatbot. |

### Font

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Fonts](actions/list-available-fonts.md) | read | Retrieves available font options from BuildChatbot. |

### Integration Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integrations Enable Detail](actions/get-integrations-enable-detail.md) | read | Retrieves integrations enable details from BuildChatbot. |

### Login Session

| Action | Operation | Description |
| --- | --- | --- |
| [Login](actions/login.md) | create | Creates a login session in BuildChatbot. |

### Magic Link Email Request

| Action | Operation | Description |
| --- | --- | --- |
| [Request Magic Link From And To Email](actions/request-magic-link-from-and-to-email.md) | create | Requests a magic link between email addresses in BuildChatbot. |

### Magic Link Login

| Action | Operation | Description |
| --- | --- | --- |
| [Request Magic Link Login](actions/request-magic-link-login.md) | create | Requests a magic link login from BuildChatbot. |

### Otp Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify OTP](actions/verify-otp.md) | create | Verifies a one-time password in BuildChatbot. |

### Password Reset

| Action | Operation | Description |
| --- | --- | --- |
| [Reset Password](actions/reset-password.md) | update | Updates a user password in BuildChatbot. |

### Password Reset Request

| Action | Operation | Description |
| --- | --- | --- |
| [Forgot Password](actions/forgot-password.md) | create | Requests a password reset from BuildChatbot. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile Details](actions/get-user-profile-details.md) | read | Retrieves user profile details from BuildChatbot. |

### Recent Chat History

| Action | Operation | Description |
| --- | --- | --- |
| [List Recent Chat History](actions/list-recent-chat-history.md) | read | Retrieves recent chat history from BuildChatbot. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Logout](actions/logout.md) | delete | Deletes the current session from BuildChatbot. |

### Slack Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Slack Workspace Details](actions/get-slack-workspace-details.md) | read | Retrieves Slack workspace details from BuildChatbot. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Subscription Plan](actions/get-current-subscription-plan.md) | read | Retrieves the current subscription plan from BuildChatbot. |

### Subscription History

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Plan History](actions/list-subscription-plan-history.md) | read | Retrieves subscription plan history from BuildChatbot. |

### Subscription Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Plan Details](actions/get-subscription-plan-details.md) | read | Retrieves subscription plan details from BuildChatbot. |
| [List Subscription Plans](actions/list-subscription-plans.md) | read | Retrieves subscription plan options from BuildChatbot. |

### Subscription Upgrade Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Selected Subscription Plan](actions/validate-selected-subscription-plan.md) | read | Validates a selected subscription plan in BuildChatbot. |

### Tenant Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenant Metrics](actions/get-tenant-metrics.md) | read | Retrieves tenant usage metrics from BuildChatbot. |

### Tenant Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenant Subscription Details](actions/get-tenant-subscription-details.md) | read | Retrieves tenant subscription details from BuildChatbot. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Via Form](actions/create-user-via-form.md) | create | Creates a user in BuildChatbot via form signup. |
| [Create User Via Magic Link](actions/create-user-via-magic-link.md) | create | Creates a user in BuildChatbot via magic link. |
| [Get User Details](actions/get-user-details.md) | read | Retrieves user account details from BuildChatbot. |

### User Identification

| Action | Operation | Description |
| --- | --- | --- |
| [List User Identifications](actions/list-user-identifications.md) | read | Retrieves user identification records from BuildChatbot. |

### Verification Email

| Action | Operation | Description |
| --- | --- | --- |
| [Resend Verification Email](actions/resend-verification-email.md) | create | Resends a verification email from BuildChatbot. |

### Zapier Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Zapier Enable Detail](actions/get-zapier-enable-detail.md) | read | Retrieves Zapier enable details from BuildChatbot. |

