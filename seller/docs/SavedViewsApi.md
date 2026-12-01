# \SavedViewsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateSavedView**](SavedViewsApi.md#CreateSavedView) | **Post** /v1/saved-views | Create a saved view in the store (private or shared, optionally pinned).
[**DeleteSavedView**](SavedViewsApi.md#DeleteSavedView) | **Delete** /v1/saved-views/{id} | Delete a saved view.
[**ListSavedViews**](SavedViewsApi.md#ListSavedViews) | **Get** /v1/saved-views | List the seller&#39;s saved views in the store (private ones of the caller + the store&#39;s shared ones).
[**UpdateSavedView**](SavedViewsApi.md#UpdateSavedView) | **Patch** /v1/saved-views/{id} | Update a saved view, or set it as your default.



## CreateSavedView

> ListSavedViewsItem CreateSavedView(ctx).CreateSavedViewRequest(createSavedViewRequest).Execute()

Create a saved view in the store (private or shared, optionally pinned).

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
    createSavedViewRequest := *openapiclient.NewCreateSavedViewRequest("Resource_example", "Name_example") // CreateSavedViewRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SavedViewsApi.CreateSavedView(context.Background()).CreateSavedViewRequest(createSavedViewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SavedViewsApi.CreateSavedView``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSavedView`: ListSavedViewsItem
    fmt.Fprintf(os.Stdout, "Response from `SavedViewsApi.CreateSavedView`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSavedViewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSavedViewRequest** | **CreateSavedViewRequest** |  | 

### Return type

**ListSavedViewsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteSavedView

> OkResponse DeleteSavedView(ctx, id).Execute()

Delete a saved view.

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
    resp, r, err := apiClient.SavedViewsApi.DeleteSavedView(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SavedViewsApi.DeleteSavedView``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteSavedView`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `SavedViewsApi.DeleteSavedView`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSavedViewRequest struct via the builder pattern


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


## ListSavedViews

> ListSavedViewsResponse ListSavedViews(ctx).Resource(resource).Execute()

List the seller's saved views in the store (private ones of the caller + the store's shared ones).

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
    resource := "resource_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SavedViewsApi.ListSavedViews(context.Background()).Resource(resource).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SavedViewsApi.ListSavedViews``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSavedViews`: ListSavedViewsResponse
    fmt.Fprintf(os.Stdout, "Response from `SavedViewsApi.ListSavedViews`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSavedViewsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resource** | **string** |  | 

### Return type

**ListSavedViewsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSavedView

> ListSavedViewsItem UpdateSavedView(ctx, id).UpdateSavedViewRequest(updateSavedViewRequest).Execute()

Update a saved view, or set it as your default.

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
    updateSavedViewRequest := *openapiclient.NewUpdateSavedViewRequest() // UpdateSavedViewRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SavedViewsApi.UpdateSavedView(context.Background(), id).UpdateSavedViewRequest(updateSavedViewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SavedViewsApi.UpdateSavedView``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSavedView`: ListSavedViewsItem
    fmt.Fprintf(os.Stdout, "Response from `SavedViewsApi.UpdateSavedView`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSavedViewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateSavedViewRequest** | **UpdateSavedViewRequest** |  | 

### Return type

**ListSavedViewsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

