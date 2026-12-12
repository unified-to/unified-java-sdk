# AdsCampaignEffectiveStatus

read-only; controlled by the provider (whether/why the campaign can serve), unlike the user-managed status

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.AdsCampaignEffectiveStatus;

AdsCampaignEffectiveStatus value = AdsCampaignEffectiveStatus.UNSPECIFIED;

// Open enum: use .of() to create instances from custom string values
AdsCampaignEffectiveStatus custom = AdsCampaignEffectiveStatus.of("custom_value");
```


## Values

| Name            | Value           |
| --------------- | --------------- |
| `UNSPECIFIED`   | UNSPECIFIED     |
| `SERVING`       | SERVING         |
| `LIMITED`       | LIMITED         |
| `LEARNING`      | LEARNING        |
| `PAUSED`        | PAUSED          |
| `PENDING`       | PENDING         |
| `ENDED`         | ENDED           |
| `MISCONFIGURED` | MISCONFIGURED   |
| `NOT_ELIGIBLE`  | NOT_ELIGIBLE    |
| `ARCHIVED`      | ARCHIVED        |
| `REMOVED`       | REMOVED         |