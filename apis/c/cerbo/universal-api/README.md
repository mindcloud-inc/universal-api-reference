# <img src="https://images.mindcloud.co/apps/icons/cerbo_1774367503596.png" alt="Cerbo logo" width="28" height="28"> Cerbo: Universal API

Cerbo provides all-in-one EHR and practice management software for modern healthcare practices.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cerbo/latest
- **Actions:** 127
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cer.bo/
- **Vendor API docs:** https://docs.cer.bo/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (127)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create | Creates a new appointment in Cerbo. |
| [Delete Appointment](actions/delete-appointment.md) | delete | Deletes an existing appointment from Cerbo. |
| [Get Appointment](actions/get-appointment.md) | read | Retrieves appointment details from Cerbo. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves appointment records from Cerbo. |
| [Update Appointment](actions/update-appointment.md) | update | Updates an existing appointment in Cerbo. |

### Appointment Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Appointment Availability](actions/get-appointment-availability.md) | read | Retrieves appointment availability from Cerbo. |

### Appointment Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [List Appointment Reminders](actions/list-appointment-reminders.md) | read | Retrieves appointment reminders from Cerbo. |

### Appointment Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment Type](actions/create-appointment-type.md) | create | Creates a new appointment type in Cerbo. |
| [List Appointment Types](actions/list-appointment-types.md) | read | Retrieves appointment types from Cerbo. |

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Charge Definition](actions/get-charge-definition.md) | read | Retrieves charge definition details from Cerbo. |
| [List Charge Definitions](actions/list-charge-definitions.md) | read | Retrieves charge definitions from Cerbo. |
| [List System-Wide Charges](actions/list-system-wide-charges.md) | read | Retrieves system-wide charges from Cerbo. |

### Charge By Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Charge By ID](actions/get-charge-by-id.md) | read | Retrieves charge details from Cerbo. |

### Delta

| Action | Operation | Description |
| --- | --- | --- |
| [List Deltas](actions/list-deltas.md) | read | Retrieves Cerbo delta changes for a resource type. |

### Drug

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drug](actions/get-drug.md) | read | Retrieves drug details from Cerbo. |
| [Search Drugs](actions/search-drugs.md) | read | Finds drugs in Cerbo by search term. |

### Drug Frequency

| Action | Operation | Description |
| --- | --- | --- |
| [List Drug Frequencies](actions/list-drug-frequencies.md) | read | Retrieves drug frequency definitions from Cerbo. |

### Email Appointment Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email Appointment Reminder](actions/create-email-appointment-reminder.md) | create | Creates a new email appointment reminder in Cerbo. |

### Encounter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Encounter](actions/create-encounter.md) | create | Creates a new encounter in Cerbo. |
| [Delete Encounter](actions/delete-encounter.md) | delete | Deletes an existing encounter from Cerbo. |
| [Get Encounter](actions/get-encounter.md) | read | Retrieves encounter details from Cerbo. |
| [List Encounters](actions/list-encounters.md) | read | Retrieves patient encounters from Cerbo. |

### Encounter Charge

| Action | Operation | Description |
| --- | --- | --- |
| [List Encounter Charges](actions/list-encounter-charges.md) | read | Retrieves encounter charges from Cerbo. |

### Encounter Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [List Encounter Estimates](actions/list-encounter-estimates.md) | read | Retrieves encounter estimates from Cerbo. |

### Encounter Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Encounter Types](actions/list-encounter-types.md) | read | Retrieves encounter types from Cerbo. |

### Extended Patient Detail

| Action | Operation | Description |
| --- | --- | --- |
| [List Extended Patient Details](actions/list-extended-patient-details.md) | read | Retrieves extended patient details from Cerbo. |

### Facility

| Action | Operation | Description |
| --- | --- | --- |
| [List Laboratory Definitions](actions/list-laboratory-definitions.md) | read | Retrieves laboratory definitions from Cerbo. |

### Health Maintenance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Health Maintenance Tracker](actions/get-health-maintenance-tracker.md) | read | Retrieves health maintenance tracker details from Cerbo. |
| [List Health Maintenance Trackers](actions/list-health-maintenance-trackers.md) | read | Retrieves health maintenance trackers from Cerbo. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inventory](actions/create-inventory.md) | create | Creates a new inventory item in Cerbo. |
| [Get Inventory](actions/get-inventory.md) | read | Retrieves inventory item details from Cerbo. |
| [List Inventory](actions/list-inventory.md) | read | Retrieves inventory records from Cerbo. |
| [Update Inventory](actions/update-inventory.md) | update | Updates an existing inventory item in Cerbo. |

### Partner App Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Partner App Order](actions/get-partner-app-order.md) | read | Retrieves Quest order details from Cerbo. |
| [List Partner App Orders](actions/list-partner-app-orders.md) | read | Retrieves Quest order records from Cerbo. |

### Partner App Order Raw

| Action | Operation | Description |
| --- | --- | --- |
| [Get Partner App Order Raw](actions/get-partner-app-order-raw.md) | read | Retrieves the raw Quest requisition document from Cerbo. |

### Patient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient](actions/create-patient.md) | create | Creates a new patient in Cerbo. |
| [Delete Patient](actions/delete-patient.md) | delete | Deletes an existing patient from Cerbo. |
| [Get Patient](actions/get-patient.md) | read | Retrieves patient details from Cerbo. |
| [List Patients](actions/list-patients.md) | read | Retrieves patient records from Cerbo. |
| [Search Patients](actions/search-patients.md) | read | Finds patients in Cerbo by search criteria. |
| [Update Patient](actions/update-patient.md) | update | Updates an existing patient in Cerbo. |

### Patient Blood Pressure Vital

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient Blood Pressure Vital](actions/create-patient-blood-pressure-vital.md) | create | Creates a new patient blood pressure vital in Cerbo. |
| [List Patient Blood Pressure Vitals](actions/list-patient-blood-pressure-vitals.md) | read | Retrieves patient blood pressure vitals from Cerbo. |

### Patient Charge

| Action | Operation | Description |
| --- | --- | --- |
| [List Patient Charges](actions/list-patient-charges.md) | read | Retrieves patient charges from Cerbo. |

### Patient Custom Vital

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient Custom Vital](actions/create-patient-custom-vital.md) | create | Creates a new patient custom vital in Cerbo. |
| [List Patient Custom Vitals](actions/list-patient-custom-vitals.md) | read | Retrieves patient custom vitals from Cerbo. |

### Patient Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient Document](actions/create-patient-document.md) | create | Creates a new patient document in Cerbo. |
| [Get Patient Document](actions/get-patient-document.md) | read | Retrieves patient document details from Cerbo. |
| [List Patient Documents](actions/list-patient-documents.md) | read | Retrieves patient documents from Cerbo. |
| [Stream Patient Document](actions/stream-patient-document.md) | read | Streams patient document content from Cerbo. |

### Patient Document Raw

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient Document Raw](actions/get-patient-document-raw.md) | read | Retrieves raw patient document content from Cerbo. |

### Patient Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Patient Email](actions/send-patient-email.md) | update | Sends an email to a Cerbo patient. |

### Patient Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient Estimate](actions/get-patient-estimate.md) | read | Retrieves patient estimate details from Cerbo. |
| [List Patient Estimates](actions/list-patient-estimates.md) | read | Retrieves patient estimates from Cerbo. |

### Patient Facility

| Action | Operation | Description |
| --- | --- | --- |
| [Add Patient Laboratory](actions/add-patient-laboratory.md) | create | Adds a patient laboratory record in Cerbo. |
| [Delete Patient Laboratory](actions/delete-patient-laboratory.md) | delete | Deletes a patient laboratory from Cerbo. |
| [List Patient Laboratories](actions/list-patient-laboratories.md) | read | Retrieves patient laboratories from Cerbo. |

### Patient Health Maintenance

| Action | Operation | Description |
| --- | --- | --- |
| [Add Patient Health Maintenance Reading](actions/add-patient-health-maintenance-reading.md) | create | Adds a patient health maintenance reading in Cerbo. |
| [List Patient Health Maintenance Readings](actions/list-patient-health-maintenance-readings.md) | read | Retrieves patient health maintenance readings from Cerbo. |

### Patient Height Vital

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient Height Vital](actions/create-patient-height-vital.md) | create | Creates a new patient height vital in Cerbo. |
| [List Patient Height Vitals](actions/list-patient-height-vitals.md) | read | Retrieves patient height vitals from Cerbo. |

### Patient Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient Image](actions/create-patient-image.md) | create | Creates a new patient image in Cerbo. |
| [Get Patient Image](actions/get-patient-image.md) | read | Retrieves patient image details from Cerbo. |
| [List Patient Images](actions/list-patient-images.md) | read | Retrieves patient images from Cerbo. |
| [Stream Patient Image](actions/stream-patient-image.md) | read | Streams patient image content from Cerbo. |

### Patient Image Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient Image Content](actions/get-patient-image-content.md) | read | Retrieves raw patient image content from Cerbo. |

### Patient Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient Invoice](actions/get-patient-invoice.md) | read | Retrieves patient invoice details from Cerbo. |
| [List Patient Invoices](actions/list-patient-invoices.md) | read | Retrieves patient invoices from Cerbo. |

### Patient Lab Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Patient Lab Results](actions/list-patient-lab-results.md) | read | Retrieves patient lab results from Cerbo. |

### Patient Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Patient Free-Text Notes](actions/list-patient-free-text-notes.md) | read | Retrieves patient free-text notes from Cerbo. |
| [List Patient Free-Text Notes by Type](actions/list-patient-free-text-notes-by-type.md) | read | Retrieves patient free-text notes by type from Cerbo. |
| [List Patient Note Types](actions/list-patient-note-types.md) | read | Retrieves patient note types from Cerbo. |
| [Update Patient Note](actions/update-patient-note.md) | update | Updates a patient free-text note in Cerbo. |

### Patient Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Patient Order](actions/get-patient-order.md) | read | Retrieves patient order details from Cerbo. |
| [List Patient Orders](actions/list-patient-orders.md) | read | Retrieves patient orders from Cerbo. |

### Patient Past Medical History

| Action | Operation | Description |
| --- | --- | --- |
| [List Patient Past Medical History](actions/list-patient-past-medical-history.md) | read | Retrieves patient past medical history from Cerbo. |

### Patient Pharmacy

| Action | Operation | Description |
| --- | --- | --- |
| [List Patient Pharmacies](actions/list-patient-pharmacies.md) | read | Retrieves patient pharmacies from Cerbo. |

### Patient Prescription

| Action | Operation | Description |
| --- | --- | --- |
| [Discontinue Patient Prescription](actions/discontinue-patient-prescription.md) | update | Discontinues an existing patient prescription in Cerbo. |
| [Get Patient Prescription](actions/get-patient-prescription.md) | read | Retrieves patient prescription details from Cerbo. |
| [List Patient Prescriptions](actions/list-patient-prescriptions.md) | read | Retrieves patient prescriptions from Cerbo. |
| [Queue Patient Prescription](actions/queue-patient-prescription.md) | create | Queues a patient prescription request in Cerbo. |
| [Refill Patient Prescription](actions/refill-patient-prescription.md) | update | Queues a patient prescription refill in Cerbo. |

### Patient Questionnaire

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient Questionnaire](actions/create-patient-questionnaire.md) | create | Creates a new patient questionnaire in Cerbo. |
| [Get Patient Questionnaire](actions/get-patient-questionnaire.md) | read | Retrieves patient questionnaire details from Cerbo. |
| [List Patient Questionnaires](actions/list-patient-questionnaires.md) | read | Retrieves patient questionnaires from Cerbo. |

### Patient Specialist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient Specialist](actions/create-patient-specialist.md) | create | Creates a patient specialist record in Cerbo. |
| [Delete Patient Specialist](actions/delete-patient-specialist.md) | delete | Deletes a patient specialist from Cerbo. |
| [List Patient Specialists](actions/list-patient-specialists.md) | read | Retrieves patient specialists from Cerbo. |

### Patient Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Patient Subscriptions](actions/list-patient-subscriptions.md) | read | Retrieves patient subscriptions from Cerbo. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscription records from Cerbo. |

### Patient Supplement

| Action | Operation | Description |
| --- | --- | --- |
| [Discontinue Patient Supplement](actions/discontinue-patient-supplement.md) | update | Discontinues an existing patient supplement in Cerbo. |
| [Get Patient Supplement](actions/get-patient-supplement.md) | read | Retrieves patient supplement details from Cerbo. |
| [List Patient Supplements](actions/list-patient-supplements.md) | read | Retrieves patient supplements from Cerbo. |
| [Queue Patient Supplement](actions/queue-patient-supplement.md) | create | Queues a patient supplement request in Cerbo. |

### Patient Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Patient Tag](actions/delete-patient-tag.md) | delete | Deletes a patient tag from Cerbo. |
| [List Patient Tags](actions/list-patient-tags.md) | read | Retrieves patient tags from Cerbo. |
| [Update Patient Tags](actions/update-patient-tags.md) | update | Updates patient tags in Cerbo. |

### Patient Vaccine

| Action | Operation | Description |
| --- | --- | --- |
| [List Patient Vaccines](actions/list-patient-vaccines.md) | read | Retrieves patient vaccines from Cerbo. |

### Patient Weight Vital

| Action | Operation | Description |
| --- | --- | --- |
| [Create Patient Weight Vital](actions/create-patient-weight-vital.md) | create | Creates a new patient weight vital in Cerbo. |
| [List Patient Weight Vitals](actions/list-patient-weight-vitals.md) | read | Retrieves patient weight vitals from Cerbo. |

### Portal Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Portal Credentials](actions/validate-portal-credentials.md) | read | Validates Cerbo patient portal login credentials. |

### Portal Request

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Portal Request](actions/delete-portal-request.md) | delete | Deletes a queued patient portal request from Cerbo. |
| [List Portal Requests](actions/list-portal-requests.md) | read | Retrieves queued patient portal requests from Cerbo. |

### Secure Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Secure Message](actions/create-secure-message.md) | create | Creates a secure patient message in Cerbo. |
| [List Secure Messages](actions/list-secure-messages.md) | read | Retrieves secure patient messages from Cerbo. |

### Sms Appointment Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Create SMS Appointment Reminder](actions/create-sms-appointment-reminder.md) | create | Creates a new SMS appointment reminder in Cerbo. |

### Supplement

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplement](actions/create-supplement.md) | create | Creates a new supplement in Cerbo. |
| [Get Supplement](actions/get-supplement.md) | read | Retrieves supplement details from Cerbo. |
| [List Supplements](actions/list-supplements.md) | read | Retrieves supplement records from Cerbo. |
| [Search Supplements](actions/search-supplements.md) | read | Finds supplements in Cerbo by search terms. |
| [Update Supplement](actions/update-supplement.md) | update | Updates an existing supplement in Cerbo. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Cerbo. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Cerbo. |
| [List Tag Definitions](actions/list-tag-definitions.md) | read | Retrieves tag definitions from Cerbo. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Cerbo. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Cerbo. |
| [Get Task](actions/get-task.md) | read | Retrieves task details from Cerbo. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves task records from Cerbo. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Cerbo. |

### To Portal

| Action | Operation | Description |
| --- | --- | --- |
| [Invite To Portal](actions/invite-to-portal.md) | update | Sends a Cerbo patient portal invitation email. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves user details from Cerbo. |
| [List Users](actions/list-users.md) | read | Retrieves user records from Cerbo. |

### User Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Validate User Credentials](actions/validate-user-credentials.md) | read | Validates Cerbo user login credentials. |

### Vital

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Vital Definition](actions/get-custom-vital-definition.md) | read | Retrieves custom vital definition details from Cerbo. |
| [List Custom Vital Definitions](actions/list-custom-vital-definitions.md) | read | Retrieves custom vital definitions from Cerbo. |

### Vitals Tag Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Vitals Tag Groups](actions/list-vitals-tag-groups.md) | read | Retrieves vitals tag groups from Cerbo. |

