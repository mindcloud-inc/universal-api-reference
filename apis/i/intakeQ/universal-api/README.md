# <img src="https://images.mindcloud.co/apps/icons/intake-q_1775831146139.png" alt="IntakeQ logo" width="28" height="28"> IntakeQ: Universal API

Access IntakeQ tenant data for questionnaires, clients, appointments, notes, invoices, claims, and files through the official IntakeQ REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/intakeQ/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 45
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://intakeq.com
- **Vendor API docs:** https://support.intakeq.com/category/560-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download File](actions/download-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/download-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (45)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create Intake Form Authentication Token](actions/create-intake-form-authentication-token.md) | create | Creates an intake form token in IntakeQ. |

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Appointment](actions/cancel-appointment.md) | delete | Cancels an appointment in IntakeQ. |
| [Create Appointment](actions/create-appointment.md) | create | Creates a new appointment in IntakeQ. |
| [Get Appointment](actions/get-appointment.md) | read | Retrieves an appointment from IntakeQ. |
| [Query Appointments](actions/query-appointments.md) | read | Retrieves appointments from IntakeQ. |
| [Update Appointment](actions/update-appointment.md) | update | Updates an existing appointment in IntakeQ. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Query Claims](actions/query-claims.md) | read | Retrieves claims from IntakeQ. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in IntakeQ. |
| [Query Clients](actions/query-clients.md) | read | Retrieves clients from IntakeQ. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in IntakeQ. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assistant](actions/create-assistant.md) | create | Creates a new assistant in IntakeQ. |
| [Create Practitioner](actions/create-practitioner.md) | create | Creates a new practitioner in IntakeQ. |
| [Delete Assistant](actions/delete-assistant.md) | delete | Deletes an assistant from IntakeQ. |
| [Delete Practitioner](actions/delete-practitioner.md) | delete | Deletes a practitioner from IntakeQ. |
| [Disable Practitioner](actions/disable-practitioner.md) | update | Disables a practitioner in IntakeQ. |
| [Enable Practitioner](actions/enable-practitioner.md) | update | Enables a practitioner in IntakeQ. |
| [List Assistants](actions/list-assistants.md) | read | Retrieves assistants from IntakeQ. |
| [List Practitioners](actions/list-practitioners.md) | read | Retrieves practitioners from IntakeQ. |
| [Transfer Client Ownership](actions/transfer-client-ownership.md) | update | Transfers client ownership in IntakeQ. |
| [Transfer Practitioner Data](actions/transfer-practitioner-data.md) | update | Transfers practitioner data in IntakeQ. |
| [Update Assistant](actions/update-assistant.md) | update | Updates an existing assistant in IntakeQ. |
| [Update Practitioner](actions/update-practitioner.md) | update | Updates an existing practitioner in IntakeQ. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from IntakeQ. |
| [Download File](actions/download-file.md) | read | Retrieves a file from IntakeQ. |
| [List Client Files](actions/list-client-files.md) | read | Retrieves client files from IntakeQ. |
| [Upload File](actions/upload-file.md) | create | Creates a new client file in IntakeQ. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from IntakeQ. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Intake Form Link](actions/create-intake-form-link.md) | create | Creates an intake form link in IntakeQ. |
| [Download Intake Consent PDF](actions/download-intake-consent-pdf.md) | read | Retrieves an intake consent PDF from IntakeQ. |
| [Download Intake Form PDF](actions/download-intake-form-pdf.md) | read | Retrieves an intake form PDF from IntakeQ. |
| [Get Intake Form](actions/get-intake-form.md) | read | Retrieves an intake form from IntakeQ. |
| [Query Intake Forms](actions/query-intake-forms.md) | read | Retrieves intake forms from IntakeQ. |
| [Resend Questionnaire](actions/resend-questionnaire.md) | update | Resends a questionnaire from IntakeQ. |
| [Send Questionnaire](actions/send-questionnaire.md) | create | Creates a questionnaire request in IntakeQ. |
| [Update Office Use Questions](actions/update-office-use-questions.md) | update | Updates office-use intake answers in IntakeQ. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Questionnaire Templates](actions/list-questionnaire-templates.md) | read | Retrieves questionnaire templates from IntakeQ. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from IntakeQ. |
| [Query Invoices](actions/query-invoices.md) | read | Retrieves invoices from IntakeQ. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Download Treatment Note PDF](actions/download-treatment-note-pdf.md) | read | Retrieves a treatment note PDF from IntakeQ. |
| [Get Client Diagnoses](actions/get-client-diagnoses.md) | read | Retrieves client diagnoses from IntakeQ. |
| [Get Treatment Note](actions/get-treatment-note.md) | read | Retrieves a treatment note from IntakeQ. |
| [Query Treatment Notes](actions/query-treatment-notes.md) | read | Retrieves treatment notes from IntakeQ. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Settings](actions/get-booking-settings.md) | read | Retrieves booking settings from IntakeQ. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Client Tag](actions/add-client-tag.md) | create | Creates a client tag assignment in IntakeQ. |
| [Remove Client Tag](actions/remove-client-tag.md) | delete | Deletes a client tag assignment from IntakeQ. |

