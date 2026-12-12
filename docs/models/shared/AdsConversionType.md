# AdsConversionType

How conversions are recorded (website tag, app, phone call, offline upload, import)

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.AdsConversionType;

AdsConversionType value = AdsConversionType.WEBSITE;

// Open enum: use .of() to create instances from custom string values
AdsConversionType custom = AdsConversionType.of("custom_value");
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `WEBSITE`        | WEBSITE          |
| `APP`            | APP              |
| `PHONE_CALL`     | PHONE_CALL       |
| `OFFLINE_UPLOAD` | OFFLINE_UPLOAD   |
| `IMPORT`         | IMPORT           |
| `OTHER`          | OTHER            |