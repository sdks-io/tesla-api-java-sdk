
# Charge History

*This model accepts additional fields of type Object.*

## Structure

`ChargeHistory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargeStartTime` | [`ChargeStartTime`](../../doc/models/charge-start-time.md) | Required | - | ChargeStartTime getChargeStartTime() | setChargeStartTime(ChargeStartTime chargeStartTime) |
| `ChargeDuration` | [`ChargeDuration`](../../doc/models/charge-duration.md) | Required | - | ChargeDuration getChargeDuration() | setChargeDuration(ChargeDuration chargeDuration) |
| `EnergyAddedWh` | `int` | Required | - | int getEnergyAddedWh() | setEnergyAddedWh(int energyAddedWh) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "charge_start_time": {
    "seconds": 206,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "charge_duration": {
    "seconds": 62,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "energy_added_wh": 176,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

