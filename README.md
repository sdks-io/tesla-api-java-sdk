
# Getting Started with Tesla Fleet Management API

## Introduction

Unofficial OpenAPI specification for Tesla Fleet Management Charging endpoints.

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>tesla-api-sdk</artifactId>
  <version>1.0.4</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/tesla-api-sdk/1.0.4

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| thirdpartytokenCredentials | [`ThirdpartytokenCredentials`](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/auth/oauth-2-authorization-code-grant.md) | The Credentials Setter for OAuth 2 Authorization Code Grant |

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

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/auth/oauth-2-bearer-token.md)
* [`thirdpartytoken (OAuth 2 Authorization Code Grant)`](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/auth/oauth-2-authorization-code-grant.md)

## List of APIs

* [Vehicle Commands](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/controllers/vehicle-commands.md)
* [Charging](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/controllers/charging.md)
* [Energy](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/controllers/energy.md)
* [Partner](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/controllers/partner.md)
* [User](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/controllers/user.md)
* [Vehicles](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/controllers/vehicles.md)

## SDK Infrastructure

### Configuration

* [ApiLoggingConfiguration](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/api-logging-configuration.md)
* [ApiLoggingConfiguration.Builder](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/api-logging-configuration-builder.md)
* [ApiRequestLoggingConfiguration.Builder](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/api-request-logging-configuration-builder.md)
* [ApiResponseLoggingConfiguration.Builder](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/api-response-logging-configuration-builder.md)
* [Configuration Interface](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/api-helper.md)
* [FileWrapper](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/file-wrapper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/tesla-api-java-sdk/tree/1.0.4/doc/date-time-helper.md)

