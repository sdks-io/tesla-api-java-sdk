# Energy

Energy site and Powerwall endpoints

```java
EnergyController energyController = client.getEnergyController();
```

## Class Name

`EnergyController`

## Methods

* [Adjust Site S Backup Reserve](../../doc/controllers/energy.md#adjust-site-s-backup-reserve)
* [Get Backup or Energy History](../../doc/controllers/energy.md#get-backup-or-energy-history)
* [Get Wall Connector Charging History](../../doc/controllers/energy.md#get-wall-connector-charging-history)
* [Get Live Site Status](../../doc/controllers/energy.md#get-live-site-status)
* [Set Site Mode Autonomous or Self Consumption](../../doc/controllers/energy.md#set-site-mode-autonomous-or-self-consumption)
* [Allow Disallow Charging From the Grid and Exporting Energy to the Grid](../../doc/controllers/energy.md#allow-disallow-charging-from-the-grid-and-exporting-energy-to-the-grid)
* [Adjust Site S Off Grid Vehicle Charging Reserve](../../doc/controllers/energy.md#adjust-site-s-off-grid-vehicle-charging-reserve)
* [Update Storm Watch Participation](../../doc/controllers/energy.md#update-storm-watch-participation)
* [Update Time of Use Tou Settings](../../doc/controllers/energy.md#update-time-of-use-tou-settings)
* [Get User Products Vehicles Energy Sites](../../doc/controllers/energy.md#get-user-products-vehicles-energy-sites)
* [Get Site Information Assets Settings Features](../../doc/controllers/energy.md#get-site-information-assets-settings-features)


# Adjust Site S Backup Reserve

```java
CompletableFuture<ApiResponse<BackupResponse>> adjustSiteSBackupReserveAsync(
    final String energySiteId,
    final BackupRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |
| `body` | [`BackupRequest`](../../doc/models/backup-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`BackupResponse`](../../doc/models/backup-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";
BackupRequest body = new BackupRequest.Builder(
    76
)
.build();

energyController.adjustSiteSBackupReserveAsync(energySiteId, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Backup or Energy History

```java
CompletableFuture<ApiResponse<CalendarHistoryResponse>> getBackupOrEnergyHistoryAsync(
    final String energySiteId,
    final Kind kind,
    final LocalDateTime startDate,
    final LocalDateTime endDate,
    final String period,
    final String timeZone)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |
| `kind` | [`Kind`](../../doc/models/kind.md) | Query, Required | - |
| `startDate` | `LocalDateTime` | Query, Required | - |
| `endDate` | `LocalDateTime` | Query, Required | - |
| `period` | `String` | Query, Optional | - |
| `timeZone` | `String` | Query, Optional | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CalendarHistoryResponse`](../../doc/models/calendar-history-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";
Kind kind = Kind.BACKUP;
LocalDateTime startDate = DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z");
LocalDateTime endDate = DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z");

energyController.getBackupOrEnergyHistoryAsync(energySiteId, kind, startDate, endDate, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Wall Connector Charging History

```java
CompletableFuture<ApiResponse<ChargeHistoryResponse>> getWallConnectorChargingHistoryAsync(
    final String energySiteId,
    final KindGetWallConnectorChargingHistory kind,
    final LocalDateTime startDate,
    final LocalDateTime endDate,
    final String timeZone)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |
| `kind` | [`KindGetWallConnectorChargingHistory`](../../doc/models/kind-get-wall-connector-charging-history.md) | Query, Required | - |
| `startDate` | `LocalDateTime` | Query, Required | - |
| `endDate` | `LocalDateTime` | Query, Required | - |
| `timeZone` | `String` | Query, Optional | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ChargeHistoryResponse`](../../doc/models/charge-history-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";
KindGetWallConnectorChargingHistory kind = KindGetWallConnectorChargingHistory.CHARGE;
LocalDateTime startDate = DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z");
LocalDateTime endDate = DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z");

energyController.getWallConnectorChargingHistoryAsync(energySiteId, kind, startDate, endDate, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Live Site Status

```java
CompletableFuture<ApiResponse<LiveStatusResponse>> getLiveSiteStatusAsync(
    final String energySiteId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`LiveStatusResponse`](../../doc/models/live-status-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";

energyController.getLiveSiteStatusAsync(energySiteId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Set Site Mode Autonomous or Self Consumption

```java
CompletableFuture<ApiResponse<GenericUpdateResponse>> setSiteModeAutonomousOrSelfConsumptionAsync(
    final String energySiteId,
    final OperationRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |
| `body` | [`OperationRequest`](../../doc/models/operation-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GenericUpdateResponse`](../../doc/models/generic-update-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";
OperationRequest body = new OperationRequest.Builder(
    DefaultRealMode.AUTONOMOUS
)
.build();

energyController.setSiteModeAutonomousOrSelfConsumptionAsync(energySiteId, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Allow Disallow Charging From the Grid and Exporting Energy to the Grid

```java
CompletableFuture<ApiResponse<GenericUpdateResponse>> allowDisallowChargingFromTheGridAndExportingEnergyToTheGridAsync(
    final String energySiteId,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GenericUpdateResponse`](../../doc/models/generic-update-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";

energyController.allowDisallowChargingFromTheGridAndExportingEnergyToTheGridAsync(energySiteId, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Adjust Site S Off Grid Vehicle Charging Reserve

```java
CompletableFuture<ApiResponse<GenericUpdateResponse>> adjustSiteSOffGridVehicleChargingReserveAsync(
    final String energySiteId,
    final OffGridVehicleChargingReserveRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |
| `body` | [`OffGridVehicleChargingReserveRequest`](../../doc/models/off-grid-vehicle-charging-reserve-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GenericUpdateResponse`](../../doc/models/generic-update-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";
OffGridVehicleChargingReserveRequest body = new OffGridVehicleChargingReserveRequest.Builder(
    52
)
.build();

energyController.adjustSiteSOffGridVehicleChargingReserveAsync(energySiteId, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Storm Watch Participation

```java
CompletableFuture<ApiResponse<GenericUpdateResponse>> updateStormWatchParticipationAsync(
    final String energySiteId,
    final StormModeRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |
| `body` | [`StormModeRequest`](../../doc/models/storm-mode-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GenericUpdateResponse`](../../doc/models/generic-update-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";
StormModeRequest body = new StormModeRequest.Builder(
    false
)
.build();

energyController.updateStormWatchParticipationAsync(energySiteId, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Time of Use Tou Settings

```java
CompletableFuture<ApiResponse<GenericUpdateResponse>> updateTimeOfUseTouSettingsAsync(
    final String energySiteId,
    final TimeOfUseSettingsRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |
| `body` | [`TimeOfUseSettingsRequest`](../../doc/models/time-of-use-settings-request.md) | Body, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GenericUpdateResponse`](../../doc/models/generic-update-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";
TimeOfUseSettingsRequest body = new TimeOfUseSettingsRequest.Builder(
    new TouSettings.Builder()
        .build()
)
.build();

energyController.updateTimeOfUseTouSettingsAsync(energySiteId, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get User Products Vehicles Energy Sites

```java
CompletableFuture<ApiResponse<ProductsResponse>> getUserProductsVehiclesEnergySitesAsync()
```

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ProductsResponse`](../../doc/models/products-response.md).

## Example Usage

```java
energyController.getUserProductsVehiclesEnergySitesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Site Information Assets Settings Features

```java
CompletableFuture<ApiResponse<SiteInfoResponse>> getSiteInformationAssetsSettingsFeaturesAsync(
    final String energySiteId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `energySiteId` | `String` | Template, Required | - |

## Requires scope

### thirdpartytoken

`energy_cmds`, `energy_device_data`, `enterprise_management`, `offline_access`, `openid`, `user_data`, `vehicle_charging_cmds`, `vehicle_cmds`, `vehicle_device_data`, `vehicle_location`, `vehicle_specs`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`SiteInfoResponse`](../../doc/models/site-info-response.md).

## Example Usage

```java
String energySiteId = "energy_site_id2";

energyController.getSiteInformationAssetsSettingsFeaturesAsync(energySiteId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

