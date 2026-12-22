# <img src="https://images.mindcloud.co/apps/icons/mixpanel_1773345485957.png" alt="Mixpanel logo" width="28" height="28"> Mixpanel: Universal API

Analyze product usage, manage cohorts, and export analytics data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mixpanel/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mixpanel.com
- **Vendor API docs:** https://developer.mixpanel.com/reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Export Events](actions/export-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/export-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "string",
    "toDate": "string"
  }
}'
```

## Actions (34)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile Event Activity](actions/get-profile-event-activity.md) | read | Retrieves profile event activity from Mixpanel. |

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotation](actions/create-annotation.md) | create | Creates a new annotation in Mixpanel. |
| [Delete Annotation](actions/delete-annotation.md) | delete | Deletes an existing annotation from Mixpanel. |
| [Get Annotation](actions/get-annotation.md) | read | Retrieves an annotation from Mixpanel. |
| [List Annotations](actions/list-annotations.md) | read | Retrieves annotations from a Mixpanel project. |
| [Update Annotation](actions/update-annotation.md) | update | Updates an existing annotation in Mixpanel. |

### Cohort

| Action | Operation | Description |
| --- | --- | --- |
| [List Saved Cohorts](actions/list-saved-cohorts.md) | read | Retrieves saved cohorts from Mixpanel. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Export Events](actions/export-events.md) | read | Retrieves raw events from Mixpanel. |
| [List Today's Top Events](actions/list-todays-top-events.md) | read | Retrieves today's top events from Mixpanel. |
| [List Top Event Properties](actions/list-top-event-properties.md) | read | Retrieves top event properties from Mixpanel. |
| [List Top Event Property Values](actions/list-top-event-property-values.md) | read | Retrieves top event property values from Mixpanel. |
| [List Top Events](actions/list-top-events.md) | read | Retrieves top events from Mixpanel. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Import Events](actions/import-events.md) | create | Creates new events in Mixpanel. |
| [Track Events](actions/track-events.md) | create | Creates new tracked events in Mixpanel. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Update Group Profiles](actions/batch-update-group-profiles.md) | update | Updates multiple group profiles in Mixpanel. |
| [Delete Group Property](actions/delete-group-property.md) | update | Deletes a group property from Mixpanel. |
| [Remove from Group List Property](actions/remove-from-group-list-property.md) | update | Removes values from a group list in Mixpanel. |
| [Set Group Property Once](actions/set-group-property-once.md) | update | Sets a group property once in Mixpanel. |
| [Union Group List Property](actions/union-group-list-property.md) | update | Unions values into a group list in Mixpanel. |
| [Update Group Property](actions/update-group-property.md) | update | Updates a group property in Mixpanel. |

### Identity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Alias](actions/create-alias.md) | create | Creates a user identity alias in Mixpanel. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Query Profiles](actions/query-profiles.md) | read | Retrieves profiles from Mixpanel. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Query Funnel Report](actions/query-funnel-report.md) | read | Retrieves a funnel report from Mixpanel. |
| [Query Retention Report](actions/query-retention-report.md) | read | Retrieves a retention report from Mixpanel. |
| [Query Saved Insights Report](actions/query-saved-insights-report.md) | read | Retrieves a saved insights report from Mixpanel. |
| [Query Segmentation Report](actions/query-segmentation-report.md) | read | Retrieves a segmentation report from Mixpanel. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Append to Profile List Property](actions/append-to-profile-list-property.md) | update | Appends values to a user profile list in Mixpanel. |
| [Delete Profile Property](actions/delete-profile-property.md) | update | Deletes a user profile property from Mixpanel. |
| [Increment Profile Numerical Property](actions/increment-profile-numerical-property.md) | update | Increments a user profile number property in Mixpanel. |
| [Remove from Profile List Property](actions/remove-from-profile-list-property.md) | update | Removes values from a user profile list in Mixpanel. |
| [Set Profile Property](actions/set-profile-property.md) | update | Updates a user profile property in Mixpanel. |
| [Set Profile Property Once](actions/set-profile-property-once.md) | update | Sets a user profile property once in Mixpanel. |
| [Union Profile List Property](actions/union-profile-list-property.md) | update | Unions values into a user profile list in Mixpanel. |
| [Update Multiple Profiles](actions/update-multiple-profiles.md) | update | Updates multiple user profiles in Mixpanel. |

