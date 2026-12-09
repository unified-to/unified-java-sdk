# FhirDocumentReferenceResourceType

Always DocumentReference

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.FhirDocumentReferenceResourceType;

FhirDocumentReferenceResourceType value = FhirDocumentReferenceResourceType.PATIENT;

// Open enum: use .of() to create instances from custom string values
FhirDocumentReferenceResourceType custom = FhirDocumentReferenceResourceType.of("custom_value");
```


## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `PATIENT`              | Patient                |
| `PRACTITIONER`         | Practitioner           |
| `ENCOUNTER`            | Encounter              |
| `OBSERVATION`          | Observation            |
| `CONDITION`            | Condition              |
| `ALLERGY_INTOLERANCE`  | AllergyIntolerance     |
| `MEDICATION_REQUEST`   | MedicationRequest      |
| `IMMUNIZATION`         | Immunization           |
| `BUNDLE`               | Bundle                 |
| `OPERATION_OUTCOME`    | OperationOutcome       |
| `CAPABILITY_STATEMENT` | CapabilityStatement    |
| `DIAGNOSTIC_REPORT`    | DiagnosticReport       |
| `DOCUMENT_REFERENCE`   | DocumentReference      |
| `PROCEDURE`            | Procedure              |
| `CARE_PLAN`            | CarePlan               |
| `GOAL`                 | Goal                   |
| `COVERAGE`             | Coverage               |
| `APPOINTMENT`          | Appointment            |
| `LOCATION`             | Location               |