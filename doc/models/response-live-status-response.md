
# Response Live Status Response

*This model accepts additional fields of type Object.*

## Structure

`ResponseLiveStatusResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SolarPower` | `double` | Required | - | double getSolarPower() | setSolarPower(double solarPower) |
| `EnergyLeft` | `double` | Required | - | double getEnergyLeft() | setEnergyLeft(double energyLeft) |
| `TotalPackEnergy` | `double` | Required | - | double getTotalPackEnergy() | setTotalPackEnergy(double totalPackEnergy) |
| `PercentageCharged` | `double` | Required | - | double getPercentageCharged() | setPercentageCharged(double percentageCharged) |
| `BackupCapable` | `boolean` | Required | - | boolean getBackupCapable() | setBackupCapable(boolean backupCapable) |
| `BatteryPower` | `Double` | Optional | - | Double getBatteryPower() | setBatteryPower(Double batteryPower) |
| `LoadPower` | `Double` | Optional | - | Double getLoadPower() | setLoadPower(Double loadPower) |
| `GridStatus` | `String` | Optional | - | String getGridStatus() | setGridStatus(String gridStatus) |
| `GridPower` | `Double` | Optional | - | Double getGridPower() | setGridPower(Double gridPower) |
| `IslandStatus` | `String` | Optional | - | String getIslandStatus() | setIslandStatus(String islandStatus) |
| `StormModeActive` | `Boolean` | Optional | - | Boolean getStormModeActive() | setStormModeActive(Boolean stormModeActive) |
| `Timestamp` | `LocalDateTime` | Optional | - | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "solar_power": 108.14,
  "energy_left": 185.46,
  "total_pack_energy": 65.2,
  "percentage_charged": 141.22,
  "backup_capable": false,
  "battery_power": 211.48,
  "load_power": 248.74,
  "grid_status": "grid_status2",
  "grid_power": 38.0,
  "island_status": "island_status4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

