# \ChannelInventoryApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteChannelAccountSetting**](ChannelInventoryApi.md#DeleteChannelAccountSetting) | **Delete** /v1/channel-accounts/{accountId}/settings | Reset a platform account&#39;s settings in the store to the defaults (no cap, no buffer, sync on, end on sell-out, republish automatically).
[**DeleteChannelInventory**](ChannelInventoryApi.md#DeleteChannelInventory) | **Delete** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of DELETE /api/v1/channel-accounts/:accountId/settings (removed next release).
[**GetChannelAccountDefault**](ChannelInventoryApi.md#GetChannelAccountDefault) | **Get** /v1/channel-accounts/defaults | Get the store&#39;s channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.
[**GetChannelAccountSetting**](ChannelInventoryApi.md#GetChannelAccountSetting) | **Get** /v1/channel-accounts/{accountId}/settings | Get one platform account&#39;s inventory and restock settings in the store.
[**GetChannelInventory**](ChannelInventoryApi.md#GetChannelInventory) | **Get** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of GET /api/v1/channel-accounts/:accountId/settings (removed next release).
[**ListChannelAccounts**](ChannelInventoryApi.md#ListChannelAccounts) | **Get** /v1/channel-accounts | List every platform account of the store with its inventory and restock settings.
[**ListChannelInventory**](ChannelInventoryApi.md#ListChannelInventory) | **Get** /v1/channel-inventory | Deprecated alias of GET /api/v1/channel-accounts (removed next release).
[**UpdateChannelAccountDefault**](ChannelInventoryApi.md#UpdateChannelAccountDefault) | **Put** /v1/channel-accounts/defaults | Set the store&#39;s channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.
[**UpdateChannelAccountSetting**](ChannelInventoryApi.md#UpdateChannelAccountSetting) | **Put** /v1/channel-accounts/{accountId}/settings | Set a platform account&#39;s quantity cap, buffer, sync toggle, out-of-stock action, exclusions, restock auto-republish and stockPush (always | ask | never; null &#x3D; the store default) in the store (merge write).
[**UpdateChannelInventory**](ChannelInventoryApi.md#UpdateChannelInventory) | **Put** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of PUT /api/v1/channel-accounts/:accountId/settings (removed next release).



## DeleteChannelAccountSetting

> ListChannelAccountsItem DeleteChannelAccountSetting(ctx, accountId).Execute()

Reset a platform account's settings in the store to the defaults (no cap, no buffer, sync on, end on sell-out, republish automatically).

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
    resp, r, err := apiClient.ChannelInventoryApi.DeleteChannelAccountSetting(context.Background(), accountId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.DeleteChannelAccountSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteChannelAccountSetting`: ListChannelAccountsItem
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.DeleteChannelAccountSetting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteChannelAccountSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteChannelInventory

> ListChannelAccountsItem DeleteChannelInventory(ctx, platform, slot).Execute()

Deprecated alias of DELETE /api/v1/channel-accounts/:accountId/settings (removed next release).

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
    slot := int32(56) // int32 | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ChannelInventoryApi.DeleteChannelInventory(context.Background(), platform, slot).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.DeleteChannelInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteChannelInventory`: ListChannelAccountsItem
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.DeleteChannelInventory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**slot** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteChannelInventoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetChannelAccountDefault

> GetChannelAccountDefaultResponse GetChannelAccountDefault(ctx).Execute()

Get the store's channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.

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
    resp, r, err := apiClient.ChannelInventoryApi.GetChannelAccountDefault(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.GetChannelAccountDefault``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetChannelAccountDefault`: GetChannelAccountDefaultResponse
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.GetChannelAccountDefault`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetChannelAccountDefaultRequest struct via the builder pattern


### Return type

**GetChannelAccountDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetChannelAccountSetting

> ListChannelAccountsItem GetChannelAccountSetting(ctx, accountId).Execute()

Get one platform account's inventory and restock settings in the store.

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
    resp, r, err := apiClient.ChannelInventoryApi.GetChannelAccountSetting(context.Background(), accountId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.GetChannelAccountSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetChannelAccountSetting`: ListChannelAccountsItem
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.GetChannelAccountSetting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetChannelAccountSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetChannelInventory

> ListChannelAccountsItem GetChannelInventory(ctx, platform, slot).Execute()

Deprecated alias of GET /api/v1/channel-accounts/:accountId/settings (removed next release).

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
    slot := int32(56) // int32 | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ChannelInventoryApi.GetChannelInventory(context.Background(), platform, slot).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.GetChannelInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetChannelInventory`: ListChannelAccountsItem
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.GetChannelInventory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**slot** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetChannelInventoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListChannelAccounts

> ListChannelAccountsResponse ListChannelAccounts(ctx).Execute()

List every platform account of the store with its inventory and restock settings.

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
    resp, r, err := apiClient.ChannelInventoryApi.ListChannelAccounts(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.ListChannelAccounts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListChannelAccounts`: ListChannelAccountsResponse
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.ListChannelAccounts`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListChannelAccountsRequest struct via the builder pattern


### Return type

**ListChannelAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListChannelInventory

> ListChannelAccountsResponse ListChannelInventory(ctx).Execute()

Deprecated alias of GET /api/v1/channel-accounts (removed next release).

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
    resp, r, err := apiClient.ChannelInventoryApi.ListChannelInventory(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.ListChannelInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListChannelInventory`: ListChannelAccountsResponse
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.ListChannelInventory`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListChannelInventoryRequest struct via the builder pattern


### Return type

**ListChannelAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateChannelAccountDefault

> GetChannelAccountDefaultResponse UpdateChannelAccountDefault(ctx).UpdateChannelAccountDefaultRequest(updateChannelAccountDefaultRequest).Execute()

Set the store's channel defaults: stockPush (always | ask | never), what a manual stock edit does on every platform account without its own choice.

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
    updateChannelAccountDefaultRequest := *openapiclient.NewUpdateChannelAccountDefaultRequest("StockPush_example") // UpdateChannelAccountDefaultRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ChannelInventoryApi.UpdateChannelAccountDefault(context.Background()).UpdateChannelAccountDefaultRequest(updateChannelAccountDefaultRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.UpdateChannelAccountDefault``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateChannelAccountDefault`: GetChannelAccountDefaultResponse
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.UpdateChannelAccountDefault`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateChannelAccountDefaultRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateChannelAccountDefaultRequest** | **UpdateChannelAccountDefaultRequest** |  | 

### Return type

**GetChannelAccountDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateChannelAccountSetting

> ListChannelAccountsItem UpdateChannelAccountSetting(ctx, accountId).UpdateChannelInventoryRequest(updateChannelInventoryRequest).Execute()

Set a platform account's quantity cap, buffer, sync toggle, out-of-stock action, exclusions, restock auto-republish and stockPush (always | ask | never; null = the store default) in the store (merge write).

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
    updateChannelInventoryRequest := *openapiclient.NewUpdateChannelInventoryRequest() // UpdateChannelInventoryRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ChannelInventoryApi.UpdateChannelAccountSetting(context.Background(), accountId).UpdateChannelInventoryRequest(updateChannelInventoryRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.UpdateChannelAccountSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateChannelAccountSetting`: ListChannelAccountsItem
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.UpdateChannelAccountSetting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accountId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateChannelAccountSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateChannelInventoryRequest** | **UpdateChannelInventoryRequest** |  | 

### Return type

**ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateChannelInventory

> ListChannelAccountsItem UpdateChannelInventory(ctx, platform, slot).UpdateChannelInventoryRequest(updateChannelInventoryRequest).Execute()

Deprecated alias of PUT /api/v1/channel-accounts/:accountId/settings (removed next release).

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
    slot := int32(56) // int32 | 
    updateChannelInventoryRequest := *openapiclient.NewUpdateChannelInventoryRequest() // UpdateChannelInventoryRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ChannelInventoryApi.UpdateChannelInventory(context.Background(), platform, slot).UpdateChannelInventoryRequest(updateChannelInventoryRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ChannelInventoryApi.UpdateChannelInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateChannelInventory`: ListChannelAccountsItem
    fmt.Fprintf(os.Stdout, "Response from `ChannelInventoryApi.UpdateChannelInventory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**slot** | **int32** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateChannelInventoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateChannelInventoryRequest** | **UpdateChannelInventoryRequest** |  | 

### Return type

**ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

