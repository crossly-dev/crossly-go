# \AccountsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAccount**](AccountsApi.md#CreateAccount) | **Post** /v1/accounts | Connect a new platform account (kicks off OAuth or extension handshake).
[**CreateConnectionCardnexusApiKey**](AccountsApi.md#CreateConnectionCardnexusApiKey) | **Post** /v1/connections/cardnexus/api-key | Connect CardNexus with a personal API key (validated live before it is stored).
[**CreateConnectionEmailCheck**](AccountsApi.md#CreateConnectionEmailCheck) | **Post** /v1/connections/email/{id}/check | Check an email connection now: sign in to it live (IMAP login, or a working Gmail / Outlook token) and, when that works and it is not paused, scan it straight away. data.ok false carries a plain reason.
[**CreateConnectionEmailImap**](AccountsApi.md#CreateConnectionEmailImap) | **Post** /v1/connections/email/imap | Add an IMAP mailbox. The sign-in is verified before it is saved; most providers need an app password. watchedPlatforms picks the marketplaces it is read for (null &#x3D; all).
[**CreateConnectionEmailImapTest**](AccountsApi.md#CreateConnectionEmailImapTest) | **Post** /v1/connections/email/imap/test | Check IMAP credentials without saving them. A failure is a 400 with a plain reason.
[**CreateConnectionLightspeedXToken**](AccountsApi.md#CreateConnectionLightspeedXToken) | **Post** /v1/connections/lightspeed_x/token | Connect Lightspeed X-Series with a personal token (Setup → Personal tokens, Plus plan) and the store prefix.
[**CreateConnectionSettingAction**](AccountsApi.md#CreateConnectionSettingAction) | **Post** /v1/connections/{accountId}/settings/{panelId}/actions/{actionId} | Run a settings panel&#39;s action (sync_business_policies: import the eBay account&#39;s business policies as Crossly policies).
[**CreateConnectionStoreAttach**](AccountsApi.md#CreateConnectionStoreAttach) | **Post** /v1/connections/stores/attach | Let this store (X-Storefront-Id) use one of your marketplace accounts.
[**CreateConnectionStoreCopy**](AccountsApi.md#CreateConnectionStoreCopy) | **Post** /v1/connections/stores/copy | Let several of your stores use a marketplace account at once.
[**CreateConnectionStoreDetach**](AccountsApi.md#CreateConnectionStoreDetach) | **Post** /v1/connections/stores/detach | Stop this store using a marketplace account. The account stays connected for your other stores.
[**CreatePlatformAccountConnect**](AccountsApi.md#CreatePlatformAccountConnect) | **Post** /v1/platform-accounts/{platform}/connect | Revive or initiate connection for a cookie platform.
[**CreatePlatformAccountDisconnect**](AccountsApi.md#CreatePlatformAccountDisconnect) | **Post** /v1/platform-accounts/{platform}/disconnect | Disconnect every account of a platform (archives the rows and deletes their stored sessions).
[**CreatePlatformAccountHistoryImport**](AccountsApi.md#CreatePlatformAccountHistoryImport) | **Post** /v1/platform-accounts/{platform}/history-import | Set how far back to backfill order history + active listings for a platform account (or every pending account of the platform), and run it now.
[**CreatePlatformAccountRefreshStatus**](AccountsApi.md#CreatePlatformAccountRefreshStatus) | **Post** /v1/platform-accounts/refresh-status | Run on-demand healthchecks across cookie accounts.
[**DeleteAccount**](AccountsApi.md#DeleteAccount) | **Delete** /v1/accounts/{id} | Disconnect a platform account.
[**DeleteConnectionById**](AccountsApi.md#DeleteConnectionById) | **Delete** /v1/connections/by-id/{id} | Disconnect a specific OAuth connection by id.
[**DeleteConnectionEmail**](AccountsApi.md#DeleteConnectionEmail) | **Delete** /v1/connections/email/{id} | Disconnect an email connection.
[**DeleteConnectionEmailImap**](AccountsApi.md#DeleteConnectionEmailImap) | **Delete** /v1/connections/email/imap/{id} | Disconnect an email connection.
[**DeleteConnectionOwnApp**](AccountsApi.md#DeleteConnectionOwnApp) | **Delete** /v1/connections/own-apps/{platform} | Remove your own developer app for a marketplace; the connections it authorized are switched off.
[**GetChannelAccountHistoryImport**](AccountsApi.md#GetChannelAccountHistoryImport) | **Get** /v1/channel-accounts/{accountId}/history-import | Get one platform account&#39;s order-history import window (how far back its past sales and active listings import): days null &#x3D; All time, 0 &#x3D; None, N &#x3D; the last N days; chosen&#x3D;false &#x3D; never chosen.
[**GetConnectionEmail**](AccountsApi.md#GetConnectionEmail) | **Get** /v1/connections/email/{id} | One email connection: health, last scan, the marketplaces it watches and its 7-day counts.
[**GetConnectionExtensionOnline**](AccountsApi.md#GetConnectionExtensionOnline) | **Get** /v1/connections/extension-online | Check if the browser extension is online.
[**GetConnectionPolicyManagementOption**](AccountsApi.md#GetConnectionPolicyManagementOption) | **Get** /v1/connections/policy-management/{connectionId}/options/{source} | List the live options a marketplace policy field offers (e.g. Allegro delivery methods).
[**GetConnectionSetting**](AccountsApi.md#GetConnectionSetting) | **Get** /v1/connections/{accountId}/settings/{panelId} | One of a marketplace account&#39;s settings panels: every field&#39;s saved value, else its default.
[**GetConnectionStore**](AccountsApi.md#GetConnectionStore) | **Get** /v1/connections/stores | Your stores and which marketplace accounts each may use (its default per platform, and the store each account was connected from).
[**GetOauthInit**](AccountsApi.md#GetOauthInit) | **Get** /v1/oauth/{platform}/init | Return the OAuth authorize URL for an API-track platform.
[**GetPlatformLimit**](AccountsApi.md#GetPlatformLimit) | **Get** /v1/platforms/limits | eBay free-tier + Etsy fees aggregate.
[**ListAccounts**](AccountsApi.md#ListAccounts) | **Get** /v1/accounts | List your connected platform accounts.
[**ListConnectionEmail**](AccountsApi.md#ListConnectionEmail) | **Get** /v1/connections/email | List email connections (mailboxes Crossly reads marketplace email from).
[**ListConnectionEmailEmails**](AccountsApi.md#ListConnectionEmailEmails) | **Get** /v1/connections/email/{id}/emails | An email connection&#39;s inbox: the marketplace emails Crossly picked up from it and what it did with each, newest first. Filter by platform, type, matched/unmatched and date; page with next_cursor.
[**ListConnectionHealth**](AccountsApi.md#ListConnectionHealth) | **Get** /v1/connections/health | Each marketplace account with its expiry forecast and what depends on it (automations, detection rules, listings at risk).
[**ListConnectionOwnApps**](AccountsApi.md#ListConnectionOwnApps) | **Get** /v1/connections/own-apps | List the marketplaces you can connect with your own developer app, and what you&#39;ve saved.
[**ListConnectionPolicyManagement**](AccountsApi.md#ListConnectionPolicyManagement) | **Get** /v1/connections/policy-management | List eBay and Etsy accounts with whether Crossly manages their policies.
[**ListConnections**](AccountsApi.md#ListConnections) | **Get** /v1/connections | List OAuth-connected API platforms, each flagged with whether this store (X-Storefront-Id) uses it.
[**ListPlatforms**](AccountsApi.md#ListPlatforms) | **Get** /v1/platforms | List marketplaces with their availability (connect, own_app, coming_soon) and capability chips.
[**UpdateChannelAccountHistoryImport**](AccountsApi.md#UpdateChannelAccountHistoryImport) | **Put** /v1/channel-accounts/{accountId}/history-import | Set one platform account&#39;s order-history import window (how far back its past sales and active listings import). Runs the one-time backfill now when the account has not had it yet.
[**UpdateConnectionEmail**](AccountsApi.md#UpdateConnectionEmail) | **Patch** /v1/connections/email/{id} | Change an email connection: label, watchedPlatforms (null &#x3D; every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).
[**UpdateConnectionEmailImap**](AccountsApi.md#UpdateConnectionEmailImap) | **Patch** /v1/connections/email/imap/{id} | Change an email connection: label, watchedPlatforms (null &#x3D; every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).
[**UpdateConnectionOwnApp**](AccountsApi.md#UpdateConnectionOwnApp) | **Put** /v1/connections/own-apps/{platform} | Save your own developer app for a marketplace (client id, secret and any required parameters).
[**UpdateConnectionPolicyManagement**](AccountsApi.md#UpdateConnectionPolicyManagement) | **Put** /v1/connections/policy-management/{connectionId} | Turn Crossly policy management on or off for one eBay or Etsy account.
[**UpdateConnectionSetting**](AccountsApi.md#UpdateConnectionSetting) | **Patch** /v1/connections/{accountId}/settings/{panelId} | Change some fields of a marketplace account&#39;s settings panel (null puts a field back to its default).
[**UpdatePlatformPreference**](AccountsApi.md#UpdatePlatformPreference) | **Patch** /v1/platforms/{platform}/preferences | Update per-platform connection preferences.



## CreateAccount

> CreateAccountResponse CreateAccount(ctx).CreateAccountRequest(createAccountRequest).Execute()

Connect a new platform account (kicks off OAuth or extension handshake).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createAccountRequest := *openapiclient.NewCreateAccountRequest("Platform_example") // CreateAccountRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateAccount(context.Background()).CreateAccountRequest(createAccountRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateAccount``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAccount`: CreateAccountResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateAccount`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAccountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAccountRequest** | **CreateAccountRequest** |  | 

### Return type

**CreateAccountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionCardnexusApiKey

> CreateConnectionCardnexusApiKeyResponse CreateConnectionCardnexusApiKey(ctx).UpdateWeb3MarketplaceKeyRequest(updateWeb3MarketplaceKeyRequest).Execute()

Connect CardNexus with a personal API key (validated live before it is stored).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateWeb3MarketplaceKeyRequest := *openapiclient.NewUpdateWeb3MarketplaceKeyRequest("ApiKey_example") // UpdateWeb3MarketplaceKeyRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionCardnexusApiKey(context.Background()).UpdateWeb3MarketplaceKeyRequest(updateWeb3MarketplaceKeyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionCardnexusApiKey``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionCardnexusApiKey`: CreateConnectionCardnexusApiKeyResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionCardnexusApiKey`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionCardnexusApiKeyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateWeb3MarketplaceKeyRequest** | **UpdateWeb3MarketplaceKeyRequest** |  | 

### Return type

**CreateConnectionCardnexusApiKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionEmailCheck

> CreateConnectionEmailCheckResponse CreateConnectionEmailCheck(ctx, id).Execute()

Check an email connection now: sign in to it live (IMAP login, or a working Gmail / Outlook token) and, when that works and it is not paused, scan it straight away. data.ok false carries a plain reason.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionEmailCheck(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionEmailCheck``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionEmailCheck`: CreateConnectionEmailCheckResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionEmailCheck`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionEmailCheckRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateConnectionEmailCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionEmailImap

> CreateConnectionEmailImapResponse CreateConnectionEmailImap(ctx).CreateConnectionEmailImapRequest(createConnectionEmailImapRequest).Execute()

Add an IMAP mailbox. The sign-in is verified before it is saved; most providers need an app password. watchedPlatforms picks the marketplaces it is read for (null = all).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createConnectionEmailImapRequest := *openapiclient.NewCreateConnectionEmailImapRequest("Host_example", "Username_example", "Password_example") // CreateConnectionEmailImapRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionEmailImap(context.Background()).CreateConnectionEmailImapRequest(createConnectionEmailImapRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionEmailImap``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionEmailImap`: CreateConnectionEmailImapResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionEmailImap`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionEmailImapRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionEmailImapRequest** | **CreateConnectionEmailImapRequest** |  | 

### Return type

**CreateConnectionEmailImapResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionEmailImapTest

> CreateConnectionEmailImapTestResponse CreateConnectionEmailImapTest(ctx).CreateConnectionEmailImapTestRequest(createConnectionEmailImapTestRequest).Execute()

Check IMAP credentials without saving them. A failure is a 400 with a plain reason.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createConnectionEmailImapTestRequest := *openapiclient.NewCreateConnectionEmailImapTestRequest("Host_example", "Username_example", "Password_example") // CreateConnectionEmailImapTestRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionEmailImapTest(context.Background()).CreateConnectionEmailImapTestRequest(createConnectionEmailImapTestRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionEmailImapTest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionEmailImapTest`: CreateConnectionEmailImapTestResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionEmailImapTest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionEmailImapTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionEmailImapTestRequest** | **CreateConnectionEmailImapTestRequest** |  | 

### Return type

**CreateConnectionEmailImapTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionLightspeedXToken

> CreateConnectionLightspeedXTokenResponse CreateConnectionLightspeedXToken(ctx).CreateConnectionLightspeedXTokenRequest(createConnectionLightspeedXTokenRequest).Execute()

Connect Lightspeed X-Series with a personal token (Setup → Personal tokens, Plus plan) and the store prefix.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createConnectionLightspeedXTokenRequest := *openapiclient.NewCreateConnectionLightspeedXTokenRequest("DomainPrefix_example", "AccessToken_example") // CreateConnectionLightspeedXTokenRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionLightspeedXToken(context.Background()).CreateConnectionLightspeedXTokenRequest(createConnectionLightspeedXTokenRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionLightspeedXToken``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionLightspeedXToken`: CreateConnectionLightspeedXTokenResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionLightspeedXToken`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionLightspeedXTokenRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionLightspeedXTokenRequest** | **CreateConnectionLightspeedXTokenRequest** |  | 

### Return type

**CreateConnectionLightspeedXTokenResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionSettingAction

> CreateConnectionSettingActionResponse CreateConnectionSettingAction(ctx, accountId, panelId, actionId).Execute()

Run a settings panel's action (sync_business_policies: import the eBay account's business policies as Crossly policies).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    accountId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | A marketplace account id (browser-session account or OAuth / key connection).
    panelId := "panelId_example" // string | The settings panel; which ones an account has depends on its marketplace.
    actionId := "actionId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionSettingAction(context.Background(), accountId, panelId, actionId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionSettingAction``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionSettingAction`: CreateConnectionSettingActionResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionSettingAction`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** | A marketplace account id (browser-session account or OAuth / key connection). | 
**panelId** | **string** | The settings panel; which ones an account has depends on its marketplace. | 
**actionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionSettingActionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

**CreateConnectionSettingActionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionStoreAttach

> CreateConnectionStoreAttachResponse CreateConnectionStoreAttach(ctx).CreateConnectionStoreAttachRequest(createConnectionStoreAttachRequest).Execute()

Let this store (X-Storefront-Id) use one of your marketplace accounts.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createConnectionStoreAttachRequest := *openapiclient.NewCreateConnectionStoreAttachRequest("Kind_example", "ConnectionId_example") // CreateConnectionStoreAttachRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionStoreAttach(context.Background()).CreateConnectionStoreAttachRequest(createConnectionStoreAttachRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionStoreAttach``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionStoreAttach`: CreateConnectionStoreAttachResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionStoreAttach`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionStoreAttachRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionStoreAttachRequest** | **CreateConnectionStoreAttachRequest** |  | 

### Return type

**CreateConnectionStoreAttachResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionStoreCopy

> CreateConnectionStoreCopyResponse CreateConnectionStoreCopy(ctx).CreateConnectionStoreCopyRequest(createConnectionStoreCopyRequest).Execute()

Let several of your stores use a marketplace account at once.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createConnectionStoreCopyRequest := *openapiclient.NewCreateConnectionStoreCopyRequest("Kind_example", "ConnectionId_example", []string{"StorefrontIds_example"}) // CreateConnectionStoreCopyRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionStoreCopy(context.Background()).CreateConnectionStoreCopyRequest(createConnectionStoreCopyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionStoreCopy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionStoreCopy`: CreateConnectionStoreCopyResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionStoreCopy`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionStoreCopyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionStoreCopyRequest** | **CreateConnectionStoreCopyRequest** |  | 

### Return type

**CreateConnectionStoreCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateConnectionStoreDetach

> CreateConnectionStoreDetachResponse CreateConnectionStoreDetach(ctx).CreateConnectionStoreAttachRequest(createConnectionStoreAttachRequest).Execute()

Stop this store using a marketplace account. The account stays connected for your other stores.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createConnectionStoreAttachRequest := *openapiclient.NewCreateConnectionStoreAttachRequest("Kind_example", "ConnectionId_example") // CreateConnectionStoreAttachRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreateConnectionStoreDetach(context.Background()).CreateConnectionStoreAttachRequest(createConnectionStoreAttachRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreateConnectionStoreDetach``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateConnectionStoreDetach`: CreateConnectionStoreDetachResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreateConnectionStoreDetach`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateConnectionStoreDetachRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createConnectionStoreAttachRequest** | **CreateConnectionStoreAttachRequest** |  | 

### Return type

**CreateConnectionStoreDetachResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePlatformAccountConnect

> CreatePlatformAccountConnectResponse CreatePlatformAccountConnect(ctx, platform).CreatePlatformAccountConnectRequest(createPlatformAccountConnectRequest).Execute()

Revive or initiate connection for a cookie platform.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    createPlatformAccountConnectRequest := *openapiclient.NewCreatePlatformAccountConnectRequest() // CreatePlatformAccountConnectRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreatePlatformAccountConnect(context.Background(), platform).CreatePlatformAccountConnectRequest(createPlatformAccountConnectRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreatePlatformAccountConnect``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePlatformAccountConnect`: CreatePlatformAccountConnectResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreatePlatformAccountConnect`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePlatformAccountConnectRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createPlatformAccountConnectRequest** | **CreatePlatformAccountConnectRequest** |  | 

### Return type

**CreatePlatformAccountConnectResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePlatformAccountDisconnect

> CreatePlatformAccountDisconnectResponse CreatePlatformAccountDisconnect(ctx, platform).Execute()

Disconnect every account of a platform (archives the rows and deletes their stored sessions).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreatePlatformAccountDisconnect(context.Background(), platform).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreatePlatformAccountDisconnect``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePlatformAccountDisconnect`: CreatePlatformAccountDisconnectResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreatePlatformAccountDisconnect`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePlatformAccountDisconnectRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreatePlatformAccountDisconnectResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePlatformAccountHistoryImport

> CreatePlatformAccountHistoryImportResponse CreatePlatformAccountHistoryImport(ctx, platform).CreatePlatformAccountHistoryImportRequest(createPlatformAccountHistoryImportRequest).Execute()

Set how far back to backfill order history + active listings for a platform account (or every pending account of the platform), and run it now.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    createPlatformAccountHistoryImportRequest := *openapiclient.NewCreatePlatformAccountHistoryImportRequest(NullableInt32(123)) // CreatePlatformAccountHistoryImportRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreatePlatformAccountHistoryImport(context.Background(), platform).CreatePlatformAccountHistoryImportRequest(createPlatformAccountHistoryImportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreatePlatformAccountHistoryImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePlatformAccountHistoryImport`: CreatePlatformAccountHistoryImportResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreatePlatformAccountHistoryImport`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePlatformAccountHistoryImportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createPlatformAccountHistoryImportRequest** | **CreatePlatformAccountHistoryImportRequest** |  | 

### Return type

**CreatePlatformAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePlatformAccountRefreshStatus

> CreatePlatformAccountRefreshStatusResponse CreatePlatformAccountRefreshStatus(ctx).Execute()

Run on-demand healthchecks across cookie accounts.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.CreatePlatformAccountRefreshStatus(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.CreatePlatformAccountRefreshStatus``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePlatformAccountRefreshStatus`: CreatePlatformAccountRefreshStatusResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.CreatePlatformAccountRefreshStatus`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePlatformAccountRefreshStatusRequest struct via the builder pattern


### Return type

**CreatePlatformAccountRefreshStatusResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteAccount

> OkResponse DeleteAccount(ctx, id).Execute()

Disconnect a platform account.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.DeleteAccount(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.DeleteAccount``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteAccount`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.DeleteAccount`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAccountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteConnectionById

> SuccessResponse DeleteConnectionById(ctx, id).Execute()

Disconnect a specific OAuth connection by id.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.DeleteConnectionById(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.DeleteConnectionById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteConnectionById`: SuccessResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.DeleteConnectionById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteConnectionByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteConnectionEmail

> DeleteConnectionEmailResponse DeleteConnectionEmail(ctx, id).Execute()

Disconnect an email connection.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.DeleteConnectionEmail(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.DeleteConnectionEmail``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteConnectionEmail`: DeleteConnectionEmailResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.DeleteConnectionEmail`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteConnectionEmailRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteConnectionEmailImap

> DeleteConnectionEmailResponse DeleteConnectionEmailImap(ctx, id).Execute()

Disconnect an email connection.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.DeleteConnectionEmailImap(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.DeleteConnectionEmailImap``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteConnectionEmailImap`: DeleteConnectionEmailResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.DeleteConnectionEmailImap`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteConnectionEmailImapRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteConnectionOwnApp

> DeleteConnectionOwnAppResponse DeleteConnectionOwnApp(ctx, platform).Execute()

Remove your own developer app for a marketplace; the connections it authorized are switched off.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.DeleteConnectionOwnApp(context.Background(), platform).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.DeleteConnectionOwnApp``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteConnectionOwnApp`: DeleteConnectionOwnAppResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.DeleteConnectionOwnApp`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteConnectionOwnAppRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteConnectionOwnAppResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetChannelAccountHistoryImport

> GetChannelAccountHistoryImportResponse GetChannelAccountHistoryImport(ctx, accountId).Execute()

Get one platform account's order-history import window (how far back its past sales and active listings import): days null = All time, 0 = None, N = the last N days; chosen=false = never chosen.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    accountId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.GetChannelAccountHistoryImport(context.Background(), accountId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.GetChannelAccountHistoryImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetChannelAccountHistoryImport`: GetChannelAccountHistoryImportResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.GetChannelAccountHistoryImport`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetChannelAccountHistoryImportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetChannelAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetConnectionEmail

> GetConnectionEmailResponse GetConnectionEmail(ctx, id).Execute()

One email connection: health, last scan, the marketplaces it watches and its 7-day counts.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.GetConnectionEmail(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.GetConnectionEmail``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetConnectionEmail`: GetConnectionEmailResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.GetConnectionEmail`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetConnectionEmailRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetConnectionExtensionOnline

> GetConnectionExtensionOnlineResponse GetConnectionExtensionOnline(ctx).Execute()

Check if the browser extension is online.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.GetConnectionExtensionOnline(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.GetConnectionExtensionOnline``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetConnectionExtensionOnline`: GetConnectionExtensionOnlineResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.GetConnectionExtensionOnline`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetConnectionExtensionOnlineRequest struct via the builder pattern


### Return type

**GetConnectionExtensionOnlineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetConnectionPolicyManagementOption

> GetConnectionPolicyManagementOptionResponse GetConnectionPolicyManagementOption(ctx, connectionId, source).Execute()

List the live options a marketplace policy field offers (e.g. Allegro delivery methods).



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    connectionId := "connectionId_example" // string | 
    source := "source_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.GetConnectionPolicyManagementOption(context.Background(), connectionId, source).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.GetConnectionPolicyManagementOption``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetConnectionPolicyManagementOption`: GetConnectionPolicyManagementOptionResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.GetConnectionPolicyManagementOption`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**connectionId** | **string** |  | 
**source** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetConnectionPolicyManagementOptionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**GetConnectionPolicyManagementOptionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetConnectionSetting

> GetConnectionSettingResponse GetConnectionSetting(ctx, accountId, panelId).Execute()

One of a marketplace account's settings panels: every field's saved value, else its default.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    accountId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | A marketplace account id (browser-session account or OAuth / key connection).
    panelId := "panelId_example" // string | The settings panel; which ones an account has depends on its marketplace.

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.GetConnectionSetting(context.Background(), accountId, panelId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.GetConnectionSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetConnectionSetting`: GetConnectionSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.GetConnectionSetting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** | A marketplace account id (browser-session account or OAuth / key connection). | 
**panelId** | **string** | The settings panel; which ones an account has depends on its marketplace. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetConnectionSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**GetConnectionSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetConnectionStore

> GetConnectionStoreResponse GetConnectionStore(ctx).Execute()

Your stores and which marketplace accounts each may use (its default per platform, and the store each account was connected from).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.GetConnectionStore(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.GetConnectionStore``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetConnectionStore`: GetConnectionStoreResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.GetConnectionStore`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetConnectionStoreRequest struct via the builder pattern


### Return type

**GetConnectionStoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetOauthInit

> GetOauthInitResponse GetOauthInit(ctx, platform).Shop(shop).Region(region).SiteUrl(siteUrl).Execute()

Return the OAuth authorize URL for an API-track platform.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    shop := "shop_example" // string |  (optional)
    region := "region_example" // string |  (optional)
    siteUrl := "siteUrl_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.GetOauthInit(context.Background(), platform).Shop(shop).Region(region).SiteUrl(siteUrl).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.GetOauthInit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetOauthInit`: GetOauthInitResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.GetOauthInit`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetOauthInitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **shop** | **string** |  | 
 **region** | **string** |  | 
 **siteUrl** | **string** |  | 

### Return type

**GetOauthInitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPlatformLimit

> GetPlatformLimitResponse GetPlatformLimit(ctx).Execute()

eBay free-tier + Etsy fees aggregate.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.GetPlatformLimit(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.GetPlatformLimit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPlatformLimit`: GetPlatformLimitResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.GetPlatformLimit`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetPlatformLimitRequest struct via the builder pattern


### Return type

**GetPlatformLimitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListAccounts

> ListAccountsResponse ListAccounts(ctx).Execute()

List your connected platform accounts.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.ListAccounts(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.ListAccounts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListAccounts`: ListAccountsResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.ListAccounts`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListAccountsRequest struct via the builder pattern


### Return type

**ListAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListConnectionEmail

> ListConnectionEmailResponse ListConnectionEmail(ctx).Execute()

List email connections (mailboxes Crossly reads marketplace email from).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.ListConnectionEmail(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.ListConnectionEmail``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListConnectionEmail`: ListConnectionEmailResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.ListConnectionEmail`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListConnectionEmailRequest struct via the builder pattern


### Return type

**ListConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListConnectionEmailEmails

> ListConnectionEmailEmailsResponse ListConnectionEmailEmails(ctx, id).Q(q).Platform(platform).Type_(type_).Match(match).From(from).To(to).Cursor(cursor).Limit(limit).Execute()

An email connection's inbox: the marketplace emails Crossly picked up from it and what it did with each, newest first. Filter by platform, type, matched/unmatched and date; page with next_cursor.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    q := "q_example" // string |  (optional)
    platform := "platform_example" // string |  (optional)
    type_ := "type__example" // string |  (optional)
    match := "match_example" // string |  (optional)
    from := time.Now() // string |  (optional)
    to := time.Now() // string |  (optional)
    cursor := "cursor_example" // string |  (optional)
    limit := int32(56) // int32 |  (optional) (default to 25)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.ListConnectionEmailEmails(context.Background(), id).Q(q).Platform(platform).Type_(type_).Match(match).From(from).To(to).Cursor(cursor).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.ListConnectionEmailEmails``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListConnectionEmailEmails`: ListConnectionEmailEmailsResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.ListConnectionEmailEmails`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListConnectionEmailEmailsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **q** | **string** |  | 
 **platform** | **string** |  | 
 **type_** | **string** |  | 
 **match** | **string** |  | 
 **from** | **string** |  | 
 **to** | **string** |  | 
 **cursor** | **string** |  | 
 **limit** | **int32** |  | [default to 25]

### Return type

**ListConnectionEmailEmailsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListConnectionHealth

> ListConnectionHealthResponse ListConnectionHealth(ctx).Execute()

Each marketplace account with its expiry forecast and what depends on it (automations, detection rules, listings at risk).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.ListConnectionHealth(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.ListConnectionHealth``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListConnectionHealth`: ListConnectionHealthResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.ListConnectionHealth`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListConnectionHealthRequest struct via the builder pattern


### Return type

**ListConnectionHealthResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListConnectionOwnApps

> ListConnectionOwnAppsResponse ListConnectionOwnApps(ctx).Execute()

List the marketplaces you can connect with your own developer app, and what you've saved.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.ListConnectionOwnApps(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.ListConnectionOwnApps``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListConnectionOwnApps`: ListConnectionOwnAppsResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.ListConnectionOwnApps`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListConnectionOwnAppsRequest struct via the builder pattern


### Return type

**ListConnectionOwnAppsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListConnectionPolicyManagement

> ListConnectionPolicyManagementResponse ListConnectionPolicyManagement(ctx).Execute()

List eBay and Etsy accounts with whether Crossly manages their policies.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.ListConnectionPolicyManagement(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.ListConnectionPolicyManagement``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListConnectionPolicyManagement`: ListConnectionPolicyManagementResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.ListConnectionPolicyManagement`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListConnectionPolicyManagementRequest struct via the builder pattern


### Return type

**ListConnectionPolicyManagementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListConnections

> ListConnectionsResponse ListConnections(ctx).Execute()

List OAuth-connected API platforms, each flagged with whether this store (X-Storefront-Id) uses it.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.ListConnections(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.ListConnections``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListConnections`: ListConnectionsResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.ListConnections`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListConnectionsRequest struct via the builder pattern


### Return type

**ListConnectionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListPlatforms

> ListPlatformsResponse ListPlatforms(ctx).Execute()

List marketplaces with their availability (connect, own_app, coming_soon) and capability chips.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.ListPlatforms(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.ListPlatforms``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListPlatforms`: ListPlatformsResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.ListPlatforms`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListPlatformsRequest struct via the builder pattern


### Return type

**ListPlatformsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateChannelAccountHistoryImport

> UpdateChannelAccountHistoryImportResponse UpdateChannelAccountHistoryImport(ctx, accountId).UpdateChannelAccountHistoryImportRequest(updateChannelAccountHistoryImportRequest).Execute()

Set one platform account's order-history import window (how far back its past sales and active listings import). Runs the one-time backfill now when the account has not had it yet.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    accountId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    updateChannelAccountHistoryImportRequest := *openapiclient.NewUpdateChannelAccountHistoryImportRequest(NullableInt32(123)) // UpdateChannelAccountHistoryImportRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.UpdateChannelAccountHistoryImport(context.Background(), accountId).UpdateChannelAccountHistoryImportRequest(updateChannelAccountHistoryImportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.UpdateChannelAccountHistoryImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateChannelAccountHistoryImport`: UpdateChannelAccountHistoryImportResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.UpdateChannelAccountHistoryImport`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateChannelAccountHistoryImportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateChannelAccountHistoryImportRequest** | **UpdateChannelAccountHistoryImportRequest** |  | 

### Return type

**UpdateChannelAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateConnectionEmail

> UpdateConnectionEmailResponse UpdateConnectionEmail(ctx, id).UpdateConnectionEmailImapRequest(updateConnectionEmailImapRequest).Execute()

Change an email connection: label, watchedPlatforms (null = every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    updateConnectionEmailImapRequest := *openapiclient.NewUpdateConnectionEmailImapRequest() // UpdateConnectionEmailImapRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.UpdateConnectionEmail(context.Background(), id).UpdateConnectionEmailImapRequest(updateConnectionEmailImapRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.UpdateConnectionEmail``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateConnectionEmail`: UpdateConnectionEmailResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.UpdateConnectionEmail`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateConnectionEmailRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateConnectionEmailImapRequest** | **UpdateConnectionEmailImapRequest** |  | 

### Return type

**UpdateConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateConnectionEmailImap

> UpdateConnectionEmailResponse UpdateConnectionEmailImap(ctx, id).UpdateConnectionEmailImapRequest(updateConnectionEmailImapRequest).Execute()

Change an email connection: label, watchedPlatforms (null = every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    updateConnectionEmailImapRequest := *openapiclient.NewUpdateConnectionEmailImapRequest() // UpdateConnectionEmailImapRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.UpdateConnectionEmailImap(context.Background(), id).UpdateConnectionEmailImapRequest(updateConnectionEmailImapRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.UpdateConnectionEmailImap``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateConnectionEmailImap`: UpdateConnectionEmailResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.UpdateConnectionEmailImap`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateConnectionEmailImapRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateConnectionEmailImapRequest** | **UpdateConnectionEmailImapRequest** |  | 

### Return type

**UpdateConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateConnectionOwnApp

> UpdateConnectionOwnAppResponse UpdateConnectionOwnApp(ctx, platform).UpdateConnectionOwnAppRequest(updateConnectionOwnAppRequest).Execute()

Save your own developer app for a marketplace (client id, secret and any required parameters).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    updateConnectionOwnAppRequest := *openapiclient.NewUpdateConnectionOwnAppRequest("ClientId_example") // UpdateConnectionOwnAppRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.UpdateConnectionOwnApp(context.Background(), platform).UpdateConnectionOwnAppRequest(updateConnectionOwnAppRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.UpdateConnectionOwnApp``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateConnectionOwnApp`: UpdateConnectionOwnAppResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.UpdateConnectionOwnApp`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateConnectionOwnAppRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateConnectionOwnAppRequest** | **UpdateConnectionOwnAppRequest** |  | 

### Return type

**UpdateConnectionOwnAppResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateConnectionPolicyManagement

> ListConnectionPolicyManagementItem UpdateConnectionPolicyManagement(ctx, connectionId).UpdateConnectionPolicyManagementRequest(updateConnectionPolicyManagementRequest).Execute()

Turn Crossly policy management on or off for one eBay or Etsy account.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    connectionId := "connectionId_example" // string | 
    updateConnectionPolicyManagementRequest := *openapiclient.NewUpdateConnectionPolicyManagementRequest(false) // UpdateConnectionPolicyManagementRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.UpdateConnectionPolicyManagement(context.Background(), connectionId).UpdateConnectionPolicyManagementRequest(updateConnectionPolicyManagementRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.UpdateConnectionPolicyManagement``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateConnectionPolicyManagement`: ListConnectionPolicyManagementItem
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.UpdateConnectionPolicyManagement`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**connectionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateConnectionPolicyManagementRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateConnectionPolicyManagementRequest** | **UpdateConnectionPolicyManagementRequest** |  | 

### Return type

**ListConnectionPolicyManagementItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateConnectionSetting

> GetConnectionSettingResponse UpdateConnectionSetting(ctx, accountId, panelId).RequestBody(requestBody).Execute()

Change some fields of a marketplace account's settings panel (null puts a field back to its default).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    accountId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | A marketplace account id (browser-session account or OAuth / key connection).
    panelId := "panelId_example" // string | The settings panel; which ones an account has depends on its marketplace.
    requestBody := map[string]map[string]interface{}{"key": map[string]interface{}(123)} // map[string]map[string]interface{} | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.UpdateConnectionSetting(context.Background(), accountId, panelId).RequestBody(requestBody).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.UpdateConnectionSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateConnectionSetting`: GetConnectionSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.UpdateConnectionSetting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** | A marketplace account id (browser-session account or OAuth / key connection). | 
**panelId** | **string** | The settings panel; which ones an account has depends on its marketplace. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateConnectionSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **requestBody** | **map[string]map[string]interface{}** |  | 

### Return type

**GetConnectionSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePlatformPreference

> UpdatePlatformPreferenceResponse UpdatePlatformPreference(ctx, platform).UpdatePlatformPreferenceRequest(updatePlatformPreferenceRequest).ConnectionId(connectionId).Execute()

Update per-platform connection preferences.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    updatePlatformPreferenceRequest := *openapiclient.NewUpdatePlatformPreferenceRequest() // UpdatePlatformPreferenceRequest | 
    connectionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AccountsApi.UpdatePlatformPreference(context.Background(), platform).UpdatePlatformPreferenceRequest(updatePlatformPreferenceRequest).ConnectionId(connectionId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AccountsApi.UpdatePlatformPreference``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePlatformPreference`: UpdatePlatformPreferenceResponse
    fmt.Fprintf(os.Stdout, "Response from `AccountsApi.UpdatePlatformPreference`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePlatformPreferenceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePlatformPreferenceRequest** | **UpdatePlatformPreferenceRequest** |  | 
 **connectionId** | **string** |  | 

### Return type

**UpdatePlatformPreferenceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

