
# Actuate Trunk Request

*This model accepts additional fields of type Object.*

## Structure

`ActuateTrunkRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `WhichTrunk` | [`WhichTrunk`](../../doc/models/which-trunk.md) | Required | - | WhichTrunk getWhichTrunk() | setWhichTrunk(WhichTrunk whichTrunk) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "which_trunk": "front",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

