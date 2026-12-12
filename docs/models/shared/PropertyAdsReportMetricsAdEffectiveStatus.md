# PropertyAdsReportMetricsAdEffectiveStatus

read-only; whether / why the ad can serve, like the campaign and group effective_status

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.PropertyAdsReportMetricsAdEffectiveStatus;

PropertyAdsReportMetricsAdEffectiveStatus value = PropertyAdsReportMetricsAdEffectiveStatus.UNSPECIFIED;

// Open enum: use .of() to create instances from custom string values
PropertyAdsReportMetricsAdEffectiveStatus custom = PropertyAdsReportMetricsAdEffectiveStatus.of("custom_value");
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