# \SkuPresetsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateSkuPreset**](SkuPresetsApi.md#CreateSkuPreset) | **Post** /v1/sku-presets | Create a named SKU preset in the store (optionally the default).
[**CreateSkuPresetPreview**](SkuPresetsApi.md#CreateSkuPresetPreview) | **Post** /v1/sku-presets/preview | Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.
[**DeleteSkuPreset**](SkuPresetsApi.md#DeleteSkuPreset) | **Delete** /v1/sku-presets/{id} | Delete a SKU preset of the store.
[**GetSkuPreset**](SkuPresetsApi.md#GetSkuPreset) | **Get** /v1/sku-presets/{id} | Get one SKU preset of the store.
[**ListSkuPresets**](SkuPresetsApi.md#ListSkuPresets) | **Get** /v1/sku-presets | List the store&#39;s SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).
[**UpdateSkuPreset**](SkuPresetsApi.md#UpdateSkuPreset) | **Patch** /v1/sku-presets/{id} | Rename a SKU preset, change its template, or make it the store&#39;s default.
[**UpdateSkuPresetDefault**](SkuPresetsApi.md#UpdateSkuPresetDefault) | **Put** /v1/sku-presets/default | Choose the store&#39;s default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).



## CreateSkuPreset

> ListSkuPresetsItem CreateSkuPreset(ctx).CreateSkuPresetRequest(createSkuPresetRequest).Execute()

Create a named SKU preset in the store (optionally the default).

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
    createSkuPresetRequest := *openapiclient.NewCreateSkuPresetRequest("Name_example", "Template_example") // CreateSkuPresetRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SkuPresetsApi.CreateSkuPreset(context.Background()).CreateSkuPresetRequest(createSkuPresetRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SkuPresetsApi.CreateSkuPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSkuPreset`: ListSkuPresetsItem
    fmt.Fprintf(os.Stdout, "Response from `SkuPresetsApi.CreateSkuPreset`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSkuPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSkuPresetRequest** | **CreateSkuPresetRequest** |  | 

### Return type

**ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSkuPresetPreview

> CreateSkuPresetPreviewResponse CreateSkuPresetPreview(ctx).CreateSkuPresetPreviewRequest(createSkuPresetPreviewRequest).Execute()

Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.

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
    createSkuPresetPreviewRequest := *openapiclient.NewCreateSkuPresetPreviewRequest() // CreateSkuPresetPreviewRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SkuPresetsApi.CreateSkuPresetPreview(context.Background()).CreateSkuPresetPreviewRequest(createSkuPresetPreviewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SkuPresetsApi.CreateSkuPresetPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSkuPresetPreview`: CreateSkuPresetPreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `SkuPresetsApi.CreateSkuPresetPreview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSkuPresetPreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSkuPresetPreviewRequest** | **CreateSkuPresetPreviewRequest** |  | 

### Return type

**CreateSkuPresetPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteSkuPreset

> DeleteSkuPresetResponse DeleteSkuPreset(ctx, id).Execute()

Delete a SKU preset of the store.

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
    resp, r, err := apiClient.SkuPresetsApi.DeleteSkuPreset(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SkuPresetsApi.DeleteSkuPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteSkuPreset`: DeleteSkuPresetResponse
    fmt.Fprintf(os.Stdout, "Response from `SkuPresetsApi.DeleteSkuPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSkuPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteSkuPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSkuPreset

> ListSkuPresetsItem GetSkuPreset(ctx, id).Execute()

Get one SKU preset of the store.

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
    resp, r, err := apiClient.SkuPresetsApi.GetSkuPreset(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SkuPresetsApi.GetSkuPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSkuPreset`: ListSkuPresetsItem
    fmt.Fprintf(os.Stdout, "Response from `SkuPresetsApi.GetSkuPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSkuPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSkuPresets

> ListSkuPresetsResponse ListSkuPresets(ctx).Execute()

List the store's SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).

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
    resp, r, err := apiClient.SkuPresetsApi.ListSkuPresets(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SkuPresetsApi.ListSkuPresets``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSkuPresets`: ListSkuPresetsResponse
    fmt.Fprintf(os.Stdout, "Response from `SkuPresetsApi.ListSkuPresets`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSkuPresetsRequest struct via the builder pattern


### Return type

**ListSkuPresetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSkuPreset

> ListSkuPresetsItem UpdateSkuPreset(ctx, id).UpdateSkuPresetRequest(updateSkuPresetRequest).Execute()

Rename a SKU preset, change its template, or make it the store's default.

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
    updateSkuPresetRequest := *openapiclient.NewUpdateSkuPresetRequest() // UpdateSkuPresetRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SkuPresetsApi.UpdateSkuPreset(context.Background(), id).UpdateSkuPresetRequest(updateSkuPresetRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SkuPresetsApi.UpdateSkuPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSkuPreset`: ListSkuPresetsItem
    fmt.Fprintf(os.Stdout, "Response from `SkuPresetsApi.UpdateSkuPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSkuPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateSkuPresetRequest** | **UpdateSkuPresetRequest** |  | 

### Return type

**ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSkuPresetDefault

> UpdateSkuPresetDefaultResponse UpdateSkuPresetDefault(ctx).UpdateSkuPresetDefaultRequest(updateSkuPresetDefaultRequest).Execute()

Choose the store's default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).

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
    updateSkuPresetDefaultRequest := *openapiclient.NewUpdateSkuPresetDefaultRequest("PresetId_example") // UpdateSkuPresetDefaultRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SkuPresetsApi.UpdateSkuPresetDefault(context.Background()).UpdateSkuPresetDefaultRequest(updateSkuPresetDefaultRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SkuPresetsApi.UpdateSkuPresetDefault``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSkuPresetDefault`: UpdateSkuPresetDefaultResponse
    fmt.Fprintf(os.Stdout, "Response from `SkuPresetsApi.UpdateSkuPresetDefault`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSkuPresetDefaultRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateSkuPresetDefaultRequest** | **UpdateSkuPresetDefaultRequest** |  | 

### Return type

**UpdateSkuPresetDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

