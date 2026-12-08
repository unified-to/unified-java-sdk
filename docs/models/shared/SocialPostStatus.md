# SocialPostStatus

Publication status of the post

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.SocialPostStatus;

SocialPostStatus value = SocialPostStatus.DRAFT;

// Open enum: use .of() to create instances from custom string values
SocialPostStatus custom = SocialPostStatus.of("custom_value");
```


## Values

| Name         | Value        |
| ------------ | ------------ |
| `DRAFT`      | DRAFT        |
| `SCHEDULED`  | SCHEDULED    |
| `PUBLISHED`  | PUBLISHED    |
| `REJECTED`   | REJECTED     |
| `PROCESSING` | PROCESSING   |
| `DELETED`    | DELETED      |
| `FAILED`     | FAILED       |
| `OTHER`      | OTHER        |