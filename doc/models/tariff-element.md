
# Tariff Element

*This model accepts additional fields of type Object.*

## Structure

`TariffElement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PriceComponents` | [`List<PriceComponent>`](../../doc/models/price-component.md) | Optional | - | List<PriceComponent> getPriceComponents() | setPriceComponents(List<PriceComponent> priceComponents) |
| `Restrictions` | `Map<String, Object>` | Optional | - | Map<String, Object> getRestrictions() | setRestrictions(Map<String, Object> restrictions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "price_components": [
    {
      "type": "type2",
      "price": 107.9,
      "step_size": 154.12,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "type2",
      "price": 107.9,
      "step_size": 154.12,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "restrictions": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

