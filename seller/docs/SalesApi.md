# \SalesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateSaleBulkDelete**](SalesApi.md#CreateSaleBulkDelete) | **Post** /v1/sales/bulk-delete | Bulk soft-delete sales rows.
[**ListSales**](SalesApi.md#ListSales) | **Get** /v1/sales | List sales (each unique sale event).



## CreateSaleBulkDelete

> CreateSaleBulkDeleteResponse CreateSaleBulkDelete(ctx).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()

Bulk soft-delete sales rows.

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
    createSaleBulkDeleteRequest := *openapiclient.NewCreateSaleBulkDeleteRequest([]string{"Ids_example"}) // CreateSaleBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SalesApi.CreateSaleBulkDelete(context.Background()).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SalesApi.CreateSaleBulkDelete``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSaleBulkDelete`: CreateSaleBulkDeleteResponse
    fmt.Fprintf(os.Stdout, "Response from `SalesApi.CreateSaleBulkDelete`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSaleBulkDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest** |  | 

### Return type

**CreateSaleBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSales

> ListSalesResponse ListSales(ctx).Page(page).Limit(limit).Execute()

List sales (each unique sale event).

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
    page := int32(56) // int32 |  (optional) (default to 1)
    limit := int32(56) // int32 |  (optional) (default to 25)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SalesApi.ListSales(context.Background()).Page(page).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SalesApi.ListSales``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSales`: ListSalesResponse
    fmt.Fprintf(os.Stdout, "Response from `SalesApi.ListSales`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSalesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int32** |  | [default to 1]
 **limit** | **int32** |  | [default to 25]

### Return type

**ListSalesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

