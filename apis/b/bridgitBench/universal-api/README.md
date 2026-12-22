# <img src="https://images.mindcloud.co/apps/icons/bridgit-bench_1789766868963.png" alt="Bridgit Bench logo" width="28" height="28"> Bridgit Bench: Universal API

Manage people, projects, staffing allocations, and workforce availability

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bridgitBench/latest
- **Category:** Productivity / Project Management
- **Actions:** 200
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gobridgit.com
- **Vendor API docs:** https://developers.gobridgit.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (200)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |
| [List Account Hourly Roles](actions/list-account-hourly-roles.md) | read |  |
| [List Account Person Certifications](actions/list-account-person-certifications.md) | read |  |
| [List Account Person Field Values](actions/list-account-person-field-values.md) | read |  |
| [List Account Project Field Values](actions/list-account-project-field-values.md) | read |  |
| [List Account Role Categories](actions/list-account-role-categories.md) | read |  |
| [List Account Salaried Roles](actions/list-account-salaried-roles.md) | read |  |
| [List Account Tasks](actions/list-account-tasks.md) | read |  |
| [List Account User Profiles](actions/list-account-user-profiles.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |
| [Search Accounts](actions/search-accounts.md) | read |  |
| [Search Person Collaborations](actions/search-person-collaborations.md) | read |  |

### Account Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Search Account Activities](actions/search-account-activities.md) | read |  |

### Account Certification

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Certification](actions/create-account-certification.md) | create |  |
| [Delete Account Certification](actions/delete-account-certification.md) | delete |  |
| [Get Account Certification](actions/get-account-certification.md) | read |  |
| [List Account Certifications](actions/list-account-certifications.md) | read |  |
| [Update Account Certification](actions/update-account-certification.md) | update |  |

### Account Grouping

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Grouping](actions/create-account-grouping.md) | create |  |
| [Delete Account Grouping](actions/delete-account-grouping.md) | delete |  |
| [Get Account Grouping](actions/get-account-grouping.md) | read |  |
| [List Account Groupings](actions/list-account-groupings.md) | read |  |
| [Update Account Grouping](actions/update-account-grouping.md) | update |  |

### Account Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Integration](actions/get-account-integration.md) | read |  |

### Account Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Account Invitation](actions/delete-account-invitation.md) | delete |  |
| [List Account Invitations](actions/list-account-invitations.md) | read |  |
| [Send Account Invitation](actions/send-account-invitation.md) | create |  |

### Account Phase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account Phase](actions/create-account-phase.md) | create |  |
| [Delete Account Phases](actions/delete-account-phases.md) | delete |  |
| [Get Account Phase](actions/get-account-phase.md) | read |  |
| [List Account Phases](actions/list-account-phases.md) | read |  |
| [Update Account Phase](actions/update-account-phase.md) | update |  |
| [Update Account Phases](actions/update-account-phases.md) | update |  |

### Account User

| Action | Operation | Description |
| --- | --- | --- |
| [Deactivate Account User](actions/deactivate-account-user.md) | delete |  |
| [Get Account User](actions/get-account-user.md) | read |  |
| [List Account Users](actions/list-account-users.md) | read |  |
| [Reset Account User Authentication Method](actions/reset-account-user-authentication-method.md) | update |  |
| [Set Account User Permission Group](actions/set-account-user-permission-group.md) | update |  |
| [Update Account User](actions/update-account-user.md) | update |  |

### Experience Field

| Action | Operation | Description |
| --- | --- | --- |
| [Demote Experience Field](actions/demote-experience-field.md) | delete |  |
| [List Experience Field Candidates](actions/list-experience-field-candidates.md) | read |  |
| [List Experience Fields](actions/list-experience-fields.md) | read |  |
| [Promote Custom Fields to Experience Fields](actions/promote-custom-fields-to-experience-fields.md) | update |  |

### Experience Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [Create Experience Field Values](actions/create-experience-field-values.md) | create |  |
| [Delete Experience Field Value](actions/delete-experience-field-value.md) | delete |  |
| [List Experience Field Values](actions/list-experience-field-values.md) | read |  |
| [Update Experience Field Value](actions/update-experience-field-value.md) | update |  |

### External Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person by External ID](actions/get-person-by-external-id.md) | read |  |
| [Get Project by External ID](actions/get-project-by-external-id.md) | read |  |
| [Get Project Role by External ID](actions/get-project-role-by-external-id.md) | read |  |

### Hourly Allocation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Hourly Allocation](actions/create-hourly-allocation.md) | create |  |
| [Delete Hourly Allocation](actions/delete-hourly-allocation.md) | delete |  |
| [List Hourly Allocations](actions/list-hourly-allocations.md) | read |  |
| [Update Hourly Allocation](actions/update-hourly-allocation.md) | update |  |
| [Update Hourly Allocation Segment](actions/update-hourly-allocation-segment.md) | update |  |

### Hourly Role Name

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Hourly Role Names](actions/delete-hourly-role-names.md) | delete |  |
| [List Hourly Role Names](actions/list-hourly-role-names.md) | read |  |
| [Set Hourly Role Names](actions/set-hourly-role-names.md) | update |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create |  |
| [Deactivate Person](actions/deactivate-person.md) | delete |  |
| [Deactivate Person with Details](actions/deactivate-person-with-details.md) | update |  |
| [Get Person](actions/get-person.md) | read |  |
| [List Current Hourly Person Projects](actions/list-current-hourly-person-projects.md) | read |  |
| [List Current Person Projects](actions/list-current-person-projects.md) | read |  |
| [List People](actions/list-people.md) | read |  |
| [List Person Allocations](actions/list-person-allocations.md) | read |  |
| [List Person Availabilities](actions/list-person-availabilities.md) | read |  |
| [List Person Projects](actions/list-person-projects.md) | read |  |
| [Reactivate Person](actions/reactivate-person.md) | update |  |
| [Search People](actions/search-people.md) | read |  |
| [Set Person External ID](actions/set-person-external-id.md) | update |  |
| [Update Person](actions/update-person.md) | update |  |

### Person Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Attachment](actions/create-person-attachment.md) | create |  |
| [Delete Person Attachment](actions/delete-person-attachment.md) | delete |  |
| [Get Person Attachment](actions/get-person-attachment.md) | read |  |
| [List Person Attachments](actions/list-person-attachments.md) | read |  |

### Person Certification

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Certification](actions/create-person-certification.md) | create |  |
| [Delete Person Certification](actions/delete-person-certification.md) | delete |  |
| [Get Person Certification](actions/get-person-certification.md) | read |  |
| [List Person Certifications](actions/list-person-certifications.md) | read |  |
| [Update Person Certification](actions/update-person-certification.md) | update |  |

### Person Certification Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Person Certification Attachment](actions/delete-person-certification-attachment.md) | delete |  |
| [Get Person Certification Attachment](actions/get-person-certification-attachment.md) | read |  |
| [Link Person Certification Attachment](actions/link-person-certification-attachment.md) | create |  |
| [List Person Certification Attachments](actions/list-person-certification-attachments.md) | read |  |

### Person Employment Period

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Employment Period](actions/create-person-employment-period.md) | create |  |
| [Delete Person Employment Period](actions/delete-person-employment-period.md) | delete |  |
| [Get Person Employment History](actions/get-person-employment-history.md) | read |  |
| [Update Person Employment Period](actions/update-person-employment-period.md) | update |  |

### Person Field

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Person Fields](actions/delete-person-fields.md) | delete |  |
| [List Person Fields](actions/list-person-fields.md) | read |  |
| [Reorder Person Fields](actions/reorder-person-fields.md) | update |  |
| [Set Person Fields](actions/set-person-fields.md) | update |  |

### Person Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Person Field Values](actions/clear-person-field-values.md) | delete |  |
| [List Person Field Values](actions/list-person-field-values.md) | read |  |
| [Set Person Field Values](actions/set-person-field-values.md) | update |  |
| [Update Person Field Value](actions/update-person-field-value.md) | update |  |
| [Update Person Field Values](actions/update-person-field-values.md) | update |  |

### Person Grouping

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Person Grouping](actions/delete-person-grouping.md) | delete |  |
| [Set Person Groupings](actions/set-person-groupings.md) | update |  |
| [Update Person Groupings](actions/update-person-groupings.md) | update |  |

### Person Historical Experience

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Historical Experience](actions/create-person-historical-experience.md) | create |  |
| [Delete Person Historical Experience](actions/delete-person-historical-experience.md) | delete |  |
| [Get Person Historical Experience](actions/get-person-historical-experience.md) | read |  |
| [List Person Historical Experiences](actions/list-person-historical-experiences.md) | read |  |
| [Patch Person Historical Experience](actions/patch-person-historical-experience.md) | update |  |
| [Update Person Historical Experience](actions/update-person-historical-experience.md) | update |  |

### Person Historical Experience Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Historical Experience Field](actions/create-person-historical-experience-field.md) | create |  |
| [Delete Person Historical Experience Field](actions/delete-person-historical-experience-field.md) | delete |  |
| [Update Person Historical Experience Field](actions/update-person-historical-experience-field.md) | update |  |

### Person Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Person Profile Picture](actions/delete-person-profile-picture.md) | delete |  |
| [Get My Person Profile](actions/get-my-person-profile.md) | read |  |
| [Set Person Profile Picture](actions/set-person-profile-picture.md) | update |  |

### Person Title

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Title](actions/create-person-title.md) | create |  |
| [Delete Person Title](actions/delete-person-title.md) | delete |  |
| [Get Person Title History](actions/get-person-title-history.md) | read |  |
| [Update Person Title](actions/update-person-title.md) | update |  |

### Person Unavailability

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Unavailabilities](actions/create-person-unavailabilities.md) | create |  |
| [Delete Person Unavailabilities](actions/delete-person-unavailabilities.md) | delete |  |
| [List Account Person Unavailabilities](actions/list-account-person-unavailabilities.md) | read |  |
| [List Person Unavailabilities](actions/list-person-unavailabilities.md) | read |  |
| [Update Person Unavailabilities](actions/update-person-unavailabilities.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create |  |
| [Delete Project](actions/delete-project.md) | delete |  |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Search Projects](actions/search-projects.md) | read |  |
| [Set Project External ID](actions/set-project-external-id.md) | update |  |
| [Update Project](actions/update-project.md) | update |  |

### Project Allocation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Allocation](actions/create-project-allocation.md) | create |  |
| [Delete Project Allocation](actions/delete-project-allocation.md) | delete |  |
| [List Project Allocations](actions/list-project-allocations.md) | read |  |
| [Update Project Allocation](actions/update-project-allocation.md) | update |  |
| [Update Project Allocation Segment](actions/update-project-allocation-segment.md) | update |  |

### Project Field

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project Fields](actions/delete-project-fields.md) | delete |  |
| [List Project Fields](actions/list-project-fields.md) | read |  |
| [Reorder Project Fields](actions/reorder-project-fields.md) | update |  |
| [Set Project Fields](actions/set-project-fields.md) | update |  |

### Project Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Project Field Values](actions/clear-project-field-values.md) | delete |  |
| [List Project Field Values](actions/list-project-field-values.md) | read |  |
| [Set Project Field Values](actions/set-project-field-values.md) | update |  |
| [Update Project Field Value](actions/update-project-field-value.md) | update |  |
| [Update Project Field Values](actions/update-project-field-values.md) | update |  |

### Project Grouping

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project Grouping](actions/delete-project-grouping.md) | delete |  |
| [Set Project Groupings](actions/set-project-groupings.md) | update |  |
| [Update Project Groupings](actions/update-project-groupings.md) | update |  |

### Project Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Note](actions/create-project-note.md) | create |  |
| [Delete Project Note](actions/delete-project-note.md) | delete |  |
| [Get Project Note](actions/get-project-note.md) | read |  |
| [List Project Notes](actions/list-project-notes.md) | read |  |
| [Update Project Note](actions/update-project-note.md) | update |  |

### Project Phase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Phase](actions/create-project-phase.md) | create |  |
| [Create Project Phases in Bulk](actions/create-project-phases-in-bulk.md) | create |  |
| [Delete Project Phase](actions/delete-project-phase.md) | delete |  |
| [Delete Project Phases in Bulk](actions/delete-project-phases-in-bulk.md) | delete |  |
| [List Project Phases](actions/list-project-phases.md) | read |  |
| [Update Project Phase](actions/update-project-phase.md) | update |  |
| [Update Project Phases in Bulk](actions/update-project-phases-in-bulk.md) | update |  |

### Project Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Role](actions/create-project-role.md) | create |  |
| [Create Project Roles in Bulk](actions/create-project-roles-in-bulk.md) | create |  |
| [Delete Project Role](actions/delete-project-role.md) | delete |  |
| [Delete Project Roles in Bulk](actions/delete-project-roles-in-bulk.md) | delete |  |
| [Get Project Role](actions/get-project-role.md) | read |  |
| [List Project Roles](actions/list-project-roles.md) | read |  |
| [Set Project Role External ID](actions/set-project-role-external-id.md) | update |  |
| [Update Project Role](actions/update-project-role.md) | update |  |
| [Update Project Roles in Bulk](actions/update-project-roles-in-bulk.md) | update |  |

### Project Role Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Role Categories](actions/create-project-role-categories.md) | create |  |
| [Delete Project Role Categories](actions/delete-project-role-categories.md) | delete |  |
| [List Project Role Categories](actions/list-project-role-categories.md) | read |  |
| [Update Project Role Categories](actions/update-project-role-categories.md) | update |  |

### Project Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Task Role](actions/create-project-task-role.md) | create |  |
| [Create Project Task Role Allocation](actions/create-project-task-role-allocation.md) | create |  |
| [Create Project Task Role Allocations in Bulk](actions/create-project-task-role-allocations-in-bulk.md) | create |  |
| [Create Project Task Roles in Bulk](actions/create-project-task-roles-in-bulk.md) | create |  |
| [Create Project Tasks](actions/create-project-tasks.md) | create |  |
| [Create Project Tasks from Templates](actions/create-project-tasks-from-templates.md) | create |  |
| [Delete Project Task](actions/delete-project-task.md) | delete |  |
| [Delete Project Task Role](actions/delete-project-task-role.md) | delete |  |
| [Remove Project Task Role Allocation](actions/remove-project-task-role-allocation.md) | delete |  |
| [Update Project Task Role](actions/update-project-task-role.md) | update |  |
| [Update Project Tasks](actions/update-project-tasks.md) | update |  |

### Role Allocation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role Allocation](actions/create-role-allocation.md) | create |  |

### Role Name

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Role Names](actions/delete-role-names.md) | delete |  |
| [List Role Names](actions/list-role-names.md) | read |  |
| [Set Role Names](actions/set-role-names.md) | update |  |

### Saved Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Saved Filter](actions/create-saved-filter.md) | create |  |
| [Delete Saved Filter](actions/delete-saved-filter.md) | delete |  |
| [Get Saved Filter](actions/get-saved-filter.md) | read |  |
| [List Saved Filters](actions/list-saved-filters.md) | read |  |
| [Update Saved Filter](actions/update-saved-filter.md) | update |  |

### Service Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Account](actions/create-service-account.md) | create |  |
| [Deactivate Service Account](actions/deactivate-service-account.md) | delete |  |
| [List Service Accounts](actions/list-service-accounts.md) | read |  |
| [Reset Service Account Password](actions/reset-service-account-password.md) | update |  |
| [Update Service Account](actions/update-service-account.md) | update |  |

### Shared Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Shared Filter](actions/delete-shared-filter.md) | delete |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Set User Permission Group](actions/set-user-permission-group.md) | update |  |

### Workforce Spend Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workforce Spend Hours Breakdown](actions/get-workforce-spend-hours-breakdown.md) | read |  |
| [Get Workforce Spend Hours Overview](actions/get-workforce-spend-hours-overview.md) | read |  |

