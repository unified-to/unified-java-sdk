# HealthcarePatientRecordIssueObjectType

The object type the issue is about

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.HealthcarePatientRecordIssueObjectType;

HealthcarePatientRecordIssueObjectType value = HealthcarePatientRecordIssueObjectType.ENCOUNTER;

// Open enum: use .of() to create instances from custom string values
HealthcarePatientRecordIssueObjectType custom = HealthcarePatientRecordIssueObjectType.of("custom_value");
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `ENCOUNTER`    | ENCOUNTER      |
| `CONDITION`    | CONDITION      |
| `ALLERGY`      | ALLERGY        |
| `MEDICATION`   | MEDICATION     |
| `OBSERVATION`  | OBSERVATION    |
| `IMMUNIZATION` | IMMUNIZATION   |
| `DOCUMENT`     | DOCUMENT       |
| `PROCEDURE`    | PROCEDURE      |
| `REPORT`       | REPORT         |
| `CAREPLAN`     | CAREPLAN       |
| `GOAL`         | GOAL           |
| `COVERAGE`     | COVERAGE       |
| `APPOINTMENT`  | APPOINTMENT    |