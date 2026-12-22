# <img src="https://images.mindcloud.co/apps/icons/teachrlogo200x25-en-1_1775162382963.png" alt="Teachlr Organizations logo" width="28" height="28"> Teachlr Organizations: Universal API

Create courses, manage learners, and issue certificates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teachlrOrganizations/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://organizaciones.teachlr.com/
- **Vendor API docs:** https://soporte.teachlr.com/article-categories/documentacion-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User by Email](actions/get-user-by-email.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/get-user-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "apps@mindcloud.co"
  }
}'
```

## Actions (38)

### Career

| Action | Operation | Description |
| --- | --- | --- |
| [Get Career Details Full](actions/get-career-details-full.md) | read |  |
| [List Careers](actions/list-careers.md) | read |  |
| [List Careers With Active Coupons](actions/list-careers-with-active-coupons.md) | read |  |
| [List Paginated Careers Without Embedded Courses](actions/list-paginated-careers-without-embedded-courses.md) | read |  |
| [List Public Library Careers](actions/list-public-library-careers.md) | read |  |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course Details Full](actions/get-course-details-full.md) | read |  |
| [Get Course Details Localized](actions/get-course-details-localized.md) | read |  |
| [List Active Courses](actions/list-active-courses.md) | read |  |
| [List All Non-Expired Courses](actions/list-all-non-expired-courses.md) | read |  |
| [List Courses By Career](actions/list-courses-by-career.md) | read |  |
| [List Courses By Category And Subcategory](actions/list-courses-by-category-and-subcategory.md) | read |  |
| [List Courses By Instructor](actions/list-courses-by-instructor.md) | read |  |
| [List Courses With Active Coupons](actions/list-courses-with-active-coupons.md) | read |  |
| [List Deactivated Courses](actions/list-deactivated-courses.md) | read |  |
| [List Draft Courses](actions/list-draft-courses.md) | read |  |
| [List Paginated Courses](actions/list-paginated-courses.md) | read |  |
| [List Pending Courses](actions/list-pending-courses.md) | read |  |
| [List Public Library Courses](actions/list-public-library-courses.md) | read |  |
| [Search And Sort Courses](actions/search-and-sort-courses.md) | read |  |

### Meeting

| Action | Operation | Description |
| --- | --- | --- |
| [Create Meeting](actions/create-meeting.md) | create |  |
| [Delete Meeting](actions/delete-meeting.md) | delete |  |
| [Update Meeting](actions/update-meeting.md) | update |  |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Filter And Export Transactions](actions/filter-and-export-transactions.md) | read |  |
| [List Transactions](actions/list-transactions.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User by Email](actions/get-user-by-email.md) | read |  |
| [Get User By Employee Number](actions/get-user-by-employee-number.md) | read |  |
| [Get User By External Id](actions/get-user-by-external-id.md) | read |  |
| [Get User By Identifier With Certificates](actions/get-user-by-identifier-with-certificates.md) | read |  |
| [Get User By Username](actions/get-user-by-username.md) | read |  |
| [Get User By Username With Certificates](actions/get-user-by-username-with-certificates.md) | read |  |
| [Get User By Username Without Teaching](actions/get-user-by-username-without-teaching.md) | read |  |
| [Invite Administrator](actions/invite-administrator.md) | create |  |
| [Invite Instructor](actions/invite-instructor.md) | create |  |
| [Invite User And Add To Groups](actions/invite-user-and-add-to-groups.md) | create |  |
| [Invite User And Subscribe To Careers](actions/invite-user-and-subscribe-to-careers.md) | create |  |
| [Invite User And Subscribe To Courses](actions/invite-user-and-subscribe-to-courses.md) | create |  |
| [Invite User And Sync Profile Fields](actions/invite-user-and-sync-profile-fields.md) | create |  |
| [Invite User With Role](actions/invite-user-with-role.md) | create |  |

