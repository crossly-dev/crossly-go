# \StoreSettingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateStoreSettingCopy**](StoreSettingsApi.md#CreateStoreSettingCopy) | **Post** /v1/store-settings/copy | Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
[**CreateStoreSettingImport**](StoreSettingsApi.md#CreateStoreSettingImport) | **Post** /v1/store-settings/import | Import a settings file (from the export) into one of your stores.
[**CreateStoreSettingImportPreview**](StoreSettingsApi.md#CreateStoreSettingImportPreview) | **Post** /v1/store-settings/import/preview | Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
[**GetStoreSettingCopyPreview**](StoreSettingsApi.md#GetStoreSettingCopyPreview) | **Get** /v1/store-settings/copy/preview | Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
[**GetStoreSettingExport**](StoreSettingsApi.md#GetStoreSettingExport) | **Get** /v1/store-settings/export | Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.



## CreateStoreSettingCopy

> CreateStoreSettingCopyResponse CreateStoreSettingCopy(ctx).CreateStoreSettingCopyRequest(createStoreSettingCopyRequest).Execute()

Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.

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
    createStoreSettingCopyRequest := *openapiclient.NewCreateStoreSettingCopyRequest("FromStorefrontId_example", []string{"ToStorefrontIds_example"}) // CreateStoreSettingCopyRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StoreSettingsApi.CreateStoreSettingCopy(context.Background()).CreateStoreSettingCopyRequest(createStoreSettingCopyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StoreSettingsApi.CreateStoreSettingCopy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStoreSettingCopy`: CreateStoreSettingCopyResponse
    fmt.Fprintf(os.Stdout, "Response from `StoreSettingsApi.CreateStoreSettingCopy`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStoreSettingCopyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoreSettingCopyRequest** | **CreateStoreSettingCopyRequest** |  | 

### Return type

**CreateStoreSettingCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStoreSettingImport

> CreateStoreSettingImportResponse CreateStoreSettingImport(ctx).CreateStoreSettingImportRequest(createStoreSettingImportRequest).Execute()

Import a settings file (from the export) into one of your stores.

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
    createStoreSettingImportRequest := *openapiclient.NewCreateStoreSettingImportRequest("StorefrontId_example", *openapiclient.NewCreateStoreSettingImportRequestDocument("Format_example", int32(123), map[string]map[string]interface{}{"key": map[string]interface{}(123)})) // CreateStoreSettingImportRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StoreSettingsApi.CreateStoreSettingImport(context.Background()).CreateStoreSettingImportRequest(createStoreSettingImportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StoreSettingsApi.CreateStoreSettingImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStoreSettingImport`: CreateStoreSettingImportResponse
    fmt.Fprintf(os.Stdout, "Response from `StoreSettingsApi.CreateStoreSettingImport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStoreSettingImportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoreSettingImportRequest** | **CreateStoreSettingImportRequest** |  | 

### Return type

**CreateStoreSettingImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStoreSettingImportPreview

> CreateStoreSettingImportResponse CreateStoreSettingImportPreview(ctx).CreateStoreSettingImportRequest(createStoreSettingImportRequest).Execute()

Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.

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
    createStoreSettingImportRequest := *openapiclient.NewCreateStoreSettingImportRequest("StorefrontId_example", *openapiclient.NewCreateStoreSettingImportRequestDocument("Format_example", int32(123), map[string]map[string]interface{}{"key": map[string]interface{}(123)})) // CreateStoreSettingImportRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StoreSettingsApi.CreateStoreSettingImportPreview(context.Background()).CreateStoreSettingImportRequest(createStoreSettingImportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StoreSettingsApi.CreateStoreSettingImportPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStoreSettingImportPreview`: CreateStoreSettingImportResponse
    fmt.Fprintf(os.Stdout, "Response from `StoreSettingsApi.CreateStoreSettingImportPreview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStoreSettingImportPreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoreSettingImportRequest** | **CreateStoreSettingImportRequest** |  | 

### Return type

**CreateStoreSettingImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStoreSettingCopyPreview

> CreateStoreSettingCopyResponse GetStoreSettingCopyPreview(ctx).FromStorefrontId(fromStorefrontId).ToStorefrontIds(toStorefrontIds).Families(families).Mode(mode).Execute()

Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.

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
    fromStorefrontId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    toStorefrontIds := "toStorefrontIds_example" // string | Target store ids, comma-separated (at most 50).
    families := "families_example" // string | Comma-separated groups, or 'all' (default). (optional)
    mode := "mode_example" // string |  (optional) (default to "merge")

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StoreSettingsApi.GetStoreSettingCopyPreview(context.Background()).FromStorefrontId(fromStorefrontId).ToStorefrontIds(toStorefrontIds).Families(families).Mode(mode).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StoreSettingsApi.GetStoreSettingCopyPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStoreSettingCopyPreview`: CreateStoreSettingCopyResponse
    fmt.Fprintf(os.Stdout, "Response from `StoreSettingsApi.GetStoreSettingCopyPreview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetStoreSettingCopyPreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fromStorefrontId** | **string** |  | 
 **toStorefrontIds** | **string** | Target store ids, comma-separated (at most 50). | 
 **families** | **string** | Comma-separated groups, or &#39;all&#39; (default). | 
 **mode** | **string** |  | [default to &quot;merge&quot;]

### Return type

**CreateStoreSettingCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStoreSettingExport

> GetStoreSettingExportResponse GetStoreSettingExport(ctx).StorefrontId(storefrontId).Families(families).Execute()

Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.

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
    storefrontId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    families := "families_example" // string | Comma-separated groups, or 'all' (default). (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StoreSettingsApi.GetStoreSettingExport(context.Background()).StorefrontId(storefrontId).Families(families).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StoreSettingsApi.GetStoreSettingExport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStoreSettingExport`: GetStoreSettingExportResponse
    fmt.Fprintf(os.Stdout, "Response from `StoreSettingsApi.GetStoreSettingExport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetStoreSettingExportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefrontId** | **string** |  | 
 **families** | **string** | Comma-separated groups, or &#39;all&#39; (default). | 

### Return type

**GetStoreSettingExportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

