# AuthMethod

How the call was authenticated

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.AuthMethod;

AuthMethod value = AuthMethod.SESSION;

// Open enum: use .of() to create instances from custom string values
AuthMethod custom = AuthMethod.of("custom_value");
```


## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `SESSION`              | session                |
| `ENTERPRISE_MANAGED`   | enterprise_managed     |
| `SERVICE_KEY`          | service_key            |
| `API_KEY`              | api_key                |
| `LEGACY_API_KEY`       | legacy_api_key         |
| `MCP_CONNECTION_TOKEN` | mcp_connection_token   |