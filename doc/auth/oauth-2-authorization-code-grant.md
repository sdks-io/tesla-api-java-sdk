
# OAuth 2 Authorization Code Grant



Documentation for accessing and setting credentials for oauth2.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| OAuthClientId | `String` | OAuth 2 Client ID | `oAuthClientId` | `getOAuthClientId()` |
| OAuthClientSecret | `String` | OAuth 2 Client Secret | `oAuthClientSecret` | `getOAuthClientSecret()` |
| OAuthRedirectUri | `String` | OAuth 2 Redirection endpoint or Callback Uri | `oAuthRedirectUri` | `getOAuthRedirectUri()` |
| OAuthToken | `OAuthToken` | Object for storing information about the OAuth token | `oAuthToken` | `getOAuthToken()` |
| OAuthScopes | `List<OAuthScopeOauth2>` | List of scopes that apply to the OAuth token | `oAuthScopes` | `getOAuthScopes()` |



**Note:** Auth credentials can be set using `oauth2Credentials` in the client builder and accessed through `getOauth2Credentials` method in the client instance.

## Usage Example

### 1\. Client Initialization

You must initialize the client with *OAuth 2.0 Authorization Code Grant* credentials as shown in the following code snippet.

```java
import com.tesla.cloud.vn.na.prd.fleetapi.TeslaFleetManagementApiClient;
import com.tesla.cloud.vn.na.prd.fleetapi.authentication.Oauth2Model;
import com.tesla.cloud.vn.na.prd.fleetapi.exceptions.ApiException;
import com.tesla.cloud.vn.na.prd.fleetapi.models.OAuthScopeOauth2;
import com.tesla.cloud.vn.na.prd.fleetapi.models.OAuthToken;
import java.io.IOException;
import java.util.Arrays;

public class Program {
    public static void main(String[] args) {
        TeslaFleetManagementApiClient client = new TeslaFleetManagementApiClient.Builder()
            .oauth2Credentials(new Oauth2Model.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret",
                    "OAuthRedirectUri"
                )
                .oAuthScopes(Arrays.asList(
                        OAuthScopeOauth2.OPENID,
                        OAuthScopeOauth2.OFFLINE_ACCESS
                    ))
                .build())
            .build();
    }
}
```



Your application must obtain user authorization before it can execute an endpoint call in case this SDK chooses to use *OAuth 2.0 Authorization Code Grant*. This authorization includes the following steps

### 2\. Obtain user consent

To obtain user's consent, you must redirect the user to the authorization page.The `buildAuthorizationUrl()` method creates the URL to the authorization page. You must have initialized the client with scopes for which you need permission to access.

```java
String authUrl = client.getOauth2().buildAuthorizationUrl(); // build auth url
httpServletResponse.sendRedirect(authUrl); // show user the auth page in a browser or by redirection
```

### 3\. Handle the OAuth server response

Once the user responds to the consent request, the OAuth 2.0 server responds to your application's access request by redirecting the user to the redirect URI specified set in `Configuration`.

If the user approves the request, the authorization code will be sent as the `code` query string:

```
https://example.com/oauth/callback?code=XXXXXXXXXXXXXXXXXXXXXXXXX
```

If the user does not approve the request, the response contains an `error` query string:

```
https://example.com/oauth/callback?error=access_denied
```

### 4\. Authorize the client using the code

After the server receives the code, it can exchange this for an *access token*. The access token is an object containing information for authorizing client requests and refreshing the token itself.

```java
try {
    String authorizationCode = "Replace me with actual authorization code";
    OAuthToken token = client.getOauth2Credentials().fetchToken(authorizationCode);
    // re-instantiate the client with oauth token
    client = client.newBuilder()
            .oauth2Credentials(client.getOauth2Model().toBuilder()
                    .oAuthToken(token)
                    .build())
            .build();
} catch (Throwable e) {
    // TODO Handle exception
}
```

### Scopes

Scopes enable your application to only request access to the resources it needs while enabling users to control the amount of access they grant to your application. Available scopes are defined in the [`OAuthScopeOauth2`](../../doc/models/o-auth-scope-oauth-2.md) enumeration.

| Scope Name | Description |
|  --- | --- |
| `OPENID` | Allow Tesla customers to sign in to the application with their Tesla credentials. |
| `OFFLINE_ACCESS` | Allow getting a refresh token without needing user to log in again. |
| `USER_DATA` | Contact information, home address, profile picture, and referral information. |
| `VEHICLE_DEVICE_DATA` | Allow access to your vehicle’s live data, service history, service scheduling data, service communications, eligible upgrades, nearby Superchargers and ownership details. |
| `VEHICLE_LOCATION` | Allow access to vehicle location information, including precise and coarse location data. |
| `VEHICLE_CMDS` | Commands like add/remove driver, access Live Camera, unlock, wake up, remote start, and schedule software updates. |
| `VEHICLE_CHARGING_CMDS` | Vehicle charging history, billed amount, charging location, and commands to schedule, start, or stop charging. |
| `VEHICLE_SPECS` | Access detailed vehicle specifications. Partner tokens only; usable without owner authorization. |
| `ENERGY_DEVICE_DATA` | Energy live status, site info, backup history, energy history, and charge history. |
| `ENERGY_CMDS` | Update energy settings like backup reserve percent, operation mode, and storm mode. |
| `ENTERPRISE_MANAGEMENT` | Allow access to enterprise management functions for businesses. |

### Refreshing the token

An access token may expire after sometime. To extend its lifetime, you must refresh the token.

```java
if (client.getOauth2Credentials().isTokenExpired()) {
    try {
        OAuthToken token = client.getOauth2Credentials().refreshToken();
        // re-instantiate the client with oauth token
        client = client.newBuilder()
                .oauth2Credentials(client.getOauth2Model().toBuilder()
                        .oAuthToken(token)
                        .build())
                .build();
    } catch (Throwable e) {
        // TODO Handle exception
    }
}
```

If a token expires, an exception will be thrown before the next endpoint call requiring authentication.

### Storing an access token for reuse

It is recommended that you store the access token for reuse.

```java
// store token
httpSession.setAttribute("access_token", client.getOauth2Credentials().getOAuthToken());
```

### Creating a client from a stored token

To authorize a client using a stored access token, just set the access token in Configuration along with the other configuration parameters before creating the client:

```java
// load token later...
OAuthToken token = (OAuthToken) httpSession.getAttribute("access_token");

// re-instantiate the client with oauth token
client = client.newBuilder()
        .oauth2Credentials(client.getOauth2Model().toBuilder()
                .oAuthToken(token)
                .build())
        .build();
```

### Complete example



In this example that uses the Spring framework and an application using spring framework can be easily set up through [`spring initializr`](https://start.spring.io/), the `/callapi` route will first check if an access token is available for the user. If one is not set,
it redirects the user to `/authcallback` route which will obtain an access token and redirect the user back to the `/callapi` route.
Now that an access token is set, `/callapi` route can use the client to make authorized calls to the server.

#### `MainController.java`

```java
package com.example;

import com.tesla.cloud.vn.na.prd.fleetapi.TeslaFleetManagementApiClient;
import com.tesla.cloud.vn.na.prd.fleetapi.authentication.Oauth2Model;
import com.tesla.cloud.vn.na.prd.fleetapi.http.client.LoggingConfiguration.Level;
import com.tesla.cloud.vn.na.prd.fleetapi.models.OAuthScope;
import com.tesla.cloud.vn.na.prd.fleetapi.models.OAuthToken;
import jakarta.servlet.http.HttpServletResponse;
import jakarta.servlet.http.HttpSession;
import java.util.Arrays;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/")
public class MainController {
    private TeslaFleetManagementApiClient client;

    public MainController() {
        client = new TeslaFleetManagementApiClient.Builder()
            .oauth2Credentials(new Oauth2Model.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret",
                    "OAuthRedirectUri"
                )
                .oAuthScopes(Arrays.asList(
                        OAuthScopeOauth2.OPENID,
                        OAuthScopeOauth2.OFFLINE_ACCESS
                    ))
                .build())
            .build();
    }

    @RequestMapping(value = "/callapi", method = RequestMethod.GET, produces = "application/json")
    public String callApi(HttpSession session, HttpServletResponse response) throws Throwable {
        // redirect if access token is not set
        if (session.getAttribute("access_token") == null) {
            response.sendRedirect("authcallback");
            return null;
        }

        synchronized (client) {
            client = client.newBuilder()
                    .oauth2Credentials(client.getOauth2Model().toBuilder()
                            .oAuthToken((OAuthToken) session.getAttribute("access_token"))
                            .build())
                    .build();

            // refresh the token if it is expired
            if(client.getOauth2Credentials().isTokenExpired()) {
                try {
                    OAuthToken token = client.getOauth2Credentials().refreshToken();
                    session.setAttribute("access_token", token);
                    // re-instantiate the client with oauth token
                    client = client.newBuilder()
                            .oauth2Credentials(client.getOauth2Model().toBuilder()
                                    .oAuthToken(token)
                                    .build())
                            .build();
                } catch (Throwable e) {
                    // TODO Handle exception
                }
            }

            // now you can use client to make endpoint calls
            // client will automatically refresh the token when it expires
            return "someView";
        }
    }

    @RequestMapping(value = "/authcallback", method = RequestMethod.GET)
    public void authcallback(HttpSession session, @RequestParam(required = false) String code,
            HttpServletResponse response) throws Throwable {
        if (code == null) {
            String authUrl;
            
            synchronized (client) {
                authUrl = client.getOauth2Credentials().buildAuthorizationUrl();
            }
            
            // if authorization code is absent, redirect to authorization page
            response.sendRedirect(authUrl);
        } else {
            OAuthToken token;
            
            synchronized (client) {
                token = client.getOauth2Credentials().fetchToken(code);
                // re-instantiate the client with oauth token
                client = client.newBuilder()
                        .oauth2Credentials(client.getOauth2Model().toBuilder()
                                .oAuthToken(token)
                                .build())
                        .build();
            }
            
            session.setAttribute("access_token", token);
            response.sendRedirect("callapi");
        }
    }
}
```


