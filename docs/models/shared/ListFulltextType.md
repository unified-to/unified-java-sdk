# ListFulltextType

How deep query and fulltext search with parent_id: children = direct children only (expand is ignored), subtree = every level below, both = direct children unless expand=true

## Example Usage

```java
import to.unified.unified_java_sdk.models.shared.ListFulltextType;

ListFulltextType value = ListFulltextType.CHILDREN;

// Open enum: use .of() to create instances from custom string values
ListFulltextType custom = ListFulltextType.of("custom_value");
```


## Values

| Name       | Value      |
| ---------- | ---------- |
| `CHILDREN` | children   |
| `SUBTREE`  | subtree    |
| `BOTH`     | both       |