# \SellerProfilesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetProfileInsight**](SellerProfilesApi.md#GetProfileInsight) | **Get** /v1/profile/insights/{timeframe} | Your seller profile&#39;s views, share actions and link previews (Discord, X, iMessage…) per day.
[**GetSellerShareTarget**](SellerProfilesApi.md#GetSellerShareTarget) | **Get** /v1/sellers/{handle}/share-targets | What a public seller profile can be shared as: its shown stats and earned milestones, each with its share page and card image.



## GetProfileInsight

> GetProfileInsightResponse GetProfileInsight(ctx, timeframe).Execute()

Your seller profile's views, share actions and link previews (Discord, X, iMessage…) per day.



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
    timeframe := "timeframe_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SellerProfilesApi.GetProfileInsight(context.Background(), timeframe).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SellerProfilesApi.GetProfileInsight``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetProfileInsight`: GetProfileInsightResponse
    fmt.Fprintf(os.Stdout, "Response from `SellerProfilesApi.GetProfileInsight`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**timeframe** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProfileInsightRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetProfileInsightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSellerShareTarget

> GetSellerShareTargetResponse GetSellerShareTarget(ctx, handle).Execute()

What a public seller profile can be shared as: its shown stats and earned milestones, each with its share page and card image.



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
    handle := "handle_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.SellerProfilesApi.GetSellerShareTarget(context.Background(), handle).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `SellerProfilesApi.GetSellerShareTarget``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSellerShareTarget`: GetSellerShareTargetResponse
    fmt.Fprintf(os.Stdout, "Response from `SellerProfilesApi.GetSellerShareTarget`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSellerShareTargetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetSellerShareTargetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

