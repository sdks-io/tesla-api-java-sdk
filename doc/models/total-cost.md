
# Total Cost

*This model accepts additional fields of type Object.*

## Structure

`TotalCost`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ExclVat` | `Double` | Optional | - | Double getExclVat() | setExclVat(Double exclVat) |
| `InclVat` | `Double` | Optional | - | Double getInclVat() | setInclVat(Double inclVat) |
| `Vat` | `Double` | Optional | - | Double getVat() | setVat(Double vat) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "excl_vat": 13.82,
  "incl_vat": 65.46,
  "vat": 170.96,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

