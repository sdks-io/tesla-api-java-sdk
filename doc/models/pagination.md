
# Pagination

*This model accepts additional fields of type Object.*

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Previous` | `Integer` | Optional | - | Integer getPrevious() | setPrevious(Integer previous) |
| `Next` | `Integer` | Optional | - | Integer getNext() | setNext(Integer next) |
| `Current` | `Integer` | Optional | - | Integer getCurrent() | setCurrent(Integer current) |
| `PerPage` | `Integer` | Optional | - | Integer getPerPage() | setPerPage(Integer perPage) |
| `Count` | `Integer` | Optional | - | Integer getCount() | setCount(Integer count) |
| `Pages` | `Integer` | Optional | - | Integer getPages() | setPages(Integer pages) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "previous": 176,
  "next": 10,
  "current": 16,
  "per_page": 92,
  "count": 210,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

