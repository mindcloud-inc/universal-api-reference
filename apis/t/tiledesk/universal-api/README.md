# <img src="https://images.mindcloud.co/apps/icons/tiledesk-icon-square-padded_1776187490165.png" alt="Tiledesk logo" width="28" height="28"> Tiledesk: Universal API

Tiledesk is a customer service platform for live chat, ticketing, chatbots, and support-team management. This app wraps Tiledesk REST APIs for requests, leads, messages, projects, teammates, tags, events, labels, files, segments, chatbots, departments, and groups.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tiledesk/latest
- **Category:** Support / Ticketing
- **Actions:** 66
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tiledesk.com
- **Vendor API docs:** https://developer.tiledesk.com/apis/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project Details](actions/get-project-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiledesk/actions/get-project-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (66)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Lists activities in the current Tiledesk project. |

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot](actions/create-bot.md) | create | Creates a bot in the current Tiledesk project. |
| [Delete Bot](actions/delete-bot.md) | delete | Deletes a bot from the current Tiledesk project. |
| [Get Bot](actions/get-bot.md) | read | Retrieves a bot from the current Tiledesk project. |
| [List Bots](actions/list-bots.md) | read | Lists bots in the current Tiledesk project. |
| [Update Bot](actions/update-bot.md) | update | Updates a bot in the current Tiledesk project. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Department](actions/create-department.md) | create | Creates a department in the current Tiledesk project. |
| [Delete Department](actions/delete-department.md) | delete | Deletes a department from the current Tiledesk project. |
| [Get Department](actions/get-department.md) | read | Retrieves a department from the current Tiledesk project. |
| [List All Departments](actions/list-all-departments.md) | read | Lists all departments in the current Tiledesk project. |
| [List Departments](actions/list-departments.md) | read | Lists active departments in the current Tiledesk project. |
| [Update Department](actions/update-department.md) | update | Updates a department in the current Tiledesk project. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates an event in the current Tiledesk project. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from the current Tiledesk project. |
| [List Events](actions/list-events.md) | read | Lists events in the current Tiledesk project. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from the current Tiledesk project. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot Intent](actions/create-bot-intent.md) | create | Creates a bot intent in the current Tiledesk project. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Labels By Language](actions/delete-labels-by-language.md) | delete | Deletes labels for a language from Tiledesk. |
| [Get Labels By Language](actions/get-labels-by-language.md) | read | Retrieves labels for a language from Tiledesk. |
| [List Labels](actions/list-labels.md) | read | Lists labels in the current Tiledesk project. |
| [Upsert Labels By Language](actions/upsert-labels-by-language.md) | update | Upserts labels for a language in Tiledesk. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from the current Tiledesk project. |
| [List Leads](actions/list-leads.md) | read | Lists leads in the current Tiledesk project. |
| [Update Lead](actions/update-lead.md) | update | Updates a lead in the current Tiledesk project. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request History](actions/get-request-history.md) | read | Retrieves message history for a request from Tiledesk. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Check Project Open Status](actions/check-project-open-status.md) | read | Retrieves the current project's open status from Tiledesk. |
| [Get Project Details](actions/get-project-details.md) | read | Retrieves details for the current project from Tiledesk. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Average Waiting Response Time](actions/get-average-waiting-response-time.md) | read | Retrieves average waiting response times from Tiledesk. |
| [Get Conversation Count](actions/get-conversation-count.md) | read | Retrieves the conversation count from Tiledesk. |
| [Get Conversation Count By Day](actions/get-conversation-count-by-day.md) | read | Retrieves daily conversation counts from Tiledesk. |
| [Get Conversation Count By Hour](actions/get-conversation-count-by-hour.md) | read | Retrieves hourly conversation counts from Tiledesk. |
| [Get Conversation Count By Month](actions/get-conversation-count-by-month.md) | read | Retrieves monthly conversation counts from Tiledesk. |
| [Get Conversation Count By Status](actions/get-conversation-count-by-status.md) | read | Retrieves conversation counts by status from Tiledesk. |
| [Get Conversation Count By Week](actions/get-conversation-count-by-week.md) | read | Retrieves weekly conversation counts from Tiledesk. |
| [Get Conversation Duration](actions/get-conversation-duration.md) | read | Retrieves conversation duration metrics from Tiledesk. |
| [Get Customer Satisfaction](actions/get-customer-satisfaction.md) | read | Retrieves customer satisfaction metrics from Tiledesk. |
| [Get Daily Waiting Response Time](actions/get-daily-waiting-response-time.md) | read | Retrieves daily waiting response times from Tiledesk. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a segment in the current Tiledesk project. |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes a segment from the current Tiledesk project. |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from the current Tiledesk project. |
| [List Segments](actions/list-segments.md) | read | Lists segments in the current Tiledesk project. |
| [Update Segment](actions/update-segment.md) | update | Updates a segment in the current Tiledesk project. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a tag in the current Tiledesk project. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes a tag from the current Tiledesk project. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from the current Tiledesk project. |
| [List Tags](actions/list-tags.md) | read | Lists tags in the current Tiledesk project. |
| [Update Tag](actions/update-tag.md) | update | Updates a tag in the current Tiledesk project. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Canned Response](actions/create-canned-response.md) | create | Creates a canned response in the current Tiledesk project. |
| [Delete Canned Response](actions/delete-canned-response.md) | delete | Deletes a canned response from the current Tiledesk project. |
| [Get Canned Response](actions/get-canned-response.md) | read | Retrieves a canned response from the current Tiledesk project. |
| [List Canned Responses](actions/list-canned-responses.md) | read | Lists canned responses in the current Tiledesk project. |
| [Update Canned Response](actions/update-canned-response.md) | update | Updates a canned response in the current Tiledesk project. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Close Request](actions/close-request.md) | update | Closes a request in the current Tiledesk project. |
| [Create Request](actions/create-request.md) | create | Creates a request in the current Tiledesk project. |
| [Get Request](actions/get-request.md) | read | Retrieves a request from the current Tiledesk project. |
| [List Requests](actions/list-requests.md) | read | Lists requests in the current Tiledesk project. |
| [Move Request To Agent](actions/move-request-to-agent.md) | update | Assigns a request to an agent in Tiledesk. |
| [Route Request To Department](actions/route-request-to-department.md) | update | Routes a request to a department in Tiledesk. |
| [Update Request Attributes](actions/update-request-attributes.md) | update | Updates a request's attributes in Tiledesk. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Tiledesk. |
| [Get Team Member](actions/get-team-member.md) | read | Retrieves a team member from the current Tiledesk project. |
| [List Available Agents](actions/list-available-agents.md) | read | Lists available agents in the current Tiledesk project. |
| [List Team Members](actions/list-team-members.md) | read | Lists team members in the current Tiledesk project. |
| [Update Current Teammate](actions/update-current-teammate.md) | update | Updates the current teammate in the Tiledesk project. |
| [Update Current User](actions/update-current-user.md) | update | Updates the current user in Tiledesk. |
| [Update Team Member](actions/update-team-member.md) | update | Updates a team member in the current Tiledesk project. |

