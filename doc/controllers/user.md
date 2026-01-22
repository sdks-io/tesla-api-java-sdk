# User

User account and settings endpoints

```java
UserController userController = client.getUserController();
```

## Class Name

`UserController`

## Methods

* [Get Custom Feature Flags for a User](../../doc/controllers/user.md#get-custom-feature-flags-for-a-user)
* [Get Summary of a User S Account](../../doc/controllers/user.md#get-summary-of-a-user-s-account)
* [Get Active Orders for a User](../../doc/controllers/user.md#get-active-orders-for-a-user)
* [Get User S Region and Fleet-Api Base URL](../../doc/controllers/user.md#get-user-s-region-and-fleet-api-base-url)


# Get Custom Feature Flags for a User

```java
CompletableFuture<ApiResponse<BackupResponse>> getCustomFeatureFlagsForAUserAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`BackupResponse`](../../doc/models/backup-response.md).

## Example Usage

```java
userController.getCustomFeatureFlagsForAUserAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Summary of a User S Account

```java
CompletableFuture<ApiResponse<MeResponse>> getSummaryOfAUserSAccountAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`MeResponse`](../../doc/models/me-response.md).

## Example Usage

```java
userController.getSummaryOfAUserSAccountAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Active Orders for a User

```java
CompletableFuture<ApiResponse<OrdersResponse>> getActiveOrdersForAUserAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`OrdersResponse`](../../doc/models/orders-response.md).

## Example Usage

```java
userController.getActiveOrdersForAUserAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get User S Region and Fleet-Api Base URL

```java
CompletableFuture<ApiResponse<RegionResponse>> getUserSRegionAndFleetApiBaseUrlAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RegionResponse`](../../doc/models/region-response.md).

## Example Usage

```java
userController.getUserSRegionAndFleetApiBaseUrlAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

