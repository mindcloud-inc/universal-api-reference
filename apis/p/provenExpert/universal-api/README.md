# <img src="https://images.mindcloud.co/apps/icons/proven-expert_1774891930036.png" alt="ProvenExpert logo" width="28" height="28"> ProvenExpert: Universal API

Collect reviews, send invites, and share rating widgets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/provenExpert/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.provenexpert.com
- **Vendor API docs:** https://developer.provenexpert.com/index_en.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Api Credentials

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Credentials](actions/get-api-credentials.md) | read | Retrieves your ProvenExpert API credentials. |
| [List Child API Credentials](actions/list-child-api-credentials.md) | read | Lists API credentials for child profiles in ProvenExpert. |

### Invitation Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invitation Link](actions/create-invitation-link.md) | create | Creates a personal survey invitation link in ProvenExpert. |
| [List Invitation Links](actions/list-invitation-links.md) | read | Lists survey invitation links in ProvenExpert. |

### Invitation Mailing

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invitation Mail](actions/create-invitation-mail.md) | create | Creates and sends survey invitation emails in ProvenExpert. |
| [Get Invitation Mail Status](actions/get-invitation-mail-status.md) | read | Retrieves the status of an invitation mailing in ProvenExpert. |

### Login Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Login URL](actions/get-login-url.md) | read | Retrieves a single sign-on login URL from ProvenExpert. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/create-profile.md) | create | Creates a profile in ProvenExpert. |
| [Get Profile](actions/get-profile.md) | read | Retrieves your profile from ProvenExpert. |
| [List Child Profiles](actions/list-child-profiles.md) | read | Lists child profiles in ProvenExpert. |
| [Update Profile](actions/update-profile.md) | update | Updates your profile in ProvenExpert. |

### Profile Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile Settings](actions/get-profile-settings.md) | read | Retrieves your profile settings from ProvenExpert. |
| [Update Profile Settings](actions/update-profile-settings.md) | update | Updates your profile settings in ProvenExpert. |

### Rating Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rating Summary](actions/get-rating-summary.md) | read | Retrieves your profile rating summary from ProvenExpert. |
| [Get Rich Snippet](actions/get-rich-snippet.md) | read | Retrieves rich snippet HTML for ProvenExpert ratings. |
| [List Child Rating Summaries](actions/list-child-rating-summaries.md) | read | Lists child profile rating summaries in ProvenExpert. |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [Create Survey](actions/create-survey.md) | create | Creates a survey in ProvenExpert. |
| [List Surveys](actions/list-surveys.md) | read | Lists your surveys in ProvenExpert. |
| [Update Survey](actions/update-survey.md) | update | Updates an existing survey in ProvenExpert. |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [Create Widget](actions/create-widget.md) | create | Creates a widget in ProvenExpert. |

