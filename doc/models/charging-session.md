
# Charging Session

*This model accepts additional fields of type Object.*

## Structure

`ChargingSession`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | - | String getId() | setId(String id) |
| `Vin` | `String` | Optional | - | String getVin() | setVin(String vin) |
| `Model` | `String` | Optional | - | String getModel() | setModel(String model) |
| `StartDateTime` | `String` | Optional | - | String getStartDateTime() | setStartDateTime(String startDateTime) |
| `StopDateTime` | `String` | Optional | - | String getStopDateTime() | setStopDateTime(String stopDateTime) |
| `TotalEnergy` | `Double` | Optional | - | Double getTotalEnergy() | setTotalEnergy(Double totalEnergy) |
| `TotalTime` | `Double` | Optional | - | Double getTotalTime() | setTotalTime(Double totalTime) |
| `TotalCost` | [`TotalCost`](../../doc/models/total-cost.md) | Optional | - | TotalCost getTotalCost() | setTotalCost(TotalCost totalCost) |
| `Location` | [`Location`](../../doc/models/location.md) | Optional | - | Location getLocation() | setLocation(Location location) |
| `ChargingPeriods` | [`List<ChargingPeriod>`](../../doc/models/charging-period.md) | Optional | - | List<ChargingPeriod> getChargingPeriods() | setChargingPeriods(List<ChargingPeriod> chargingPeriods) |
| `Tariffs` | [`Tariffs`](../../doc/models/tariffs.md) | Optional | - | Tariffs getTariffs() | setTariffs(Tariffs tariffs) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": "id0",
  "vin": "vin6",
  "model": "model8",
  "start_date_time": "start_date_time6",
  "stop_date_time": "stop_date_time2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

