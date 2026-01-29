
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| thirdpartytokenCredentials | [`ThirdpartytokenCredentials`](auth/oauth-2-authorization-code-grant.md) | The Credentials Setter for OAuth 2 Authorization Code Grant |

The API client can be initialized as follows:

```java
import com.tesla.cloud.vn.na.prd.fleetapi.Environment;
import com.tesla.cloud.vn.na.prd.fleetapi.TeslaFleetManagementApiClient;
import com.tesla.cloud.vn.na.prd.fleetapi.authentication.BearerAuthModel;
import com.tesla.cloud.vn.na.prd.fleetapi.authentication.ThirdpartytokenModel;
import com.tesla.cloud.vn.na.prd.fleetapi.exceptions.ApiException;
import com.tesla.cloud.vn.na.prd.fleetapi.http.response.ApiResponse;
import com.tesla.cloud.vn.na.prd.fleetapi.models.OAuthScopeThirdpartytoken;
import com.tesla.cloud.vn.na.prd.fleetapi.models.OAuthToken;
import java.io.IOException;
import java.util.Arrays;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        TeslaFleetManagementApiClient client = new TeslaFleetManagementApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .bearerAuthCredentials(new BearerAuthModel.Builder(
                    "AccessToken"
                )
                .build())
            .thirdpartytokenCredentials(new ThirdpartytokenModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret",
                    "OAuthRedirectUri"
                )
                .oAuthScopes(Arrays.asList(
                        OAuthScopeThirdpartytoken.OPENID,
                        OAuthScopeThirdpartytoken.OFFLINE_ACCESS
                    ))
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## Tesla Fleet Management APIClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getChargingController()` | Provides access to Charging controller. | `ChargingController` |
| `getEnergyController()` | Provides access to Energy controller. | `EnergyController` |
| `getPartnerController()` | Provides access to Partner controller. | `PartnerController` |
| `getUserController()` | Provides access to User controller. | `UserController` |
| `getVehiclesController()` | Provides access to Vehicles controller. | `VehiclesController` |
| `getVehicleCommandsController()` | Provides access to VehicleCommands controller. | `VehicleCommandsController` |
| `getOAuthAuthorizationController()` | Provides access to OAuthAuthorization controller. | `OAuthAuthorizationController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getBearerAuthCredentials()` | The credentials to use with BearerAuth. | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) |
| `getThirdpartytokenCredentials()` | The credentials to use with Thirdpartytoken. | [`ThirdpartytokenCredentials`](auth/oauth-2-authorization-code-grant.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

