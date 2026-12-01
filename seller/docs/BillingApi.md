# \BillingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateBillingUpgrade**](BillingApi.md#CreateBillingUpgrade) | **Post** /v1/billing/upgrade | Start an upgrade of a store&#39;s plan.
[**GetBillingUsage**](BillingApi.md#GetBillingUsage) | **Get** /v1/billing/usage | A store&#39;s plan and its usage against the plan&#39;s limits (used of limit, per metered limit).
[**GetBillingUsagePolicy**](BillingApi.md#GetBillingUsagePolicy) | **Get** /v1/billing/usage-policy | A store&#39;s usage policy: what happens at 100% of a monthly plan limit.
[**ListBillingAppAllowances**](BillingApi.md#ListBillingAppAllowances) | **Get** /v1/billing/app-allowances | Your listing allowances through OAuth apps (used of limit, per app, with its platform scope).
[**ListBillingInvoices**](BillingApi.md#ListBillingInvoices) | **Get** /v1/billing/invoices | List a store&#39;s plan invoices, newest first, with search and filters.
[**ListBillingPlans**](BillingApi.md#ListBillingPlans) | **Get** /v1/billing/plans | List the plans with their prices, limits and features.
[**UpdateBillingUsagePolicy**](BillingApi.md#UpdateBillingUsagePolicy) | **Put** /v1/billing/usage-policy | Set a store&#39;s usage policy: what happens at 100% of a monthly plan limit.



## CreateBillingUpgrade

> CreateBillingUpgradeResponse CreateBillingUpgrade(ctx).CreateBillingUpgradeRequest(createBillingUpgradeRequest).Execute()

Start an upgrade of a store's plan.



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
    createBillingUpgradeRequest := *openapiclient.NewCreateBillingUpgradeRequest("Tier_example") // CreateBillingUpgradeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BillingApi.CreateBillingUpgrade(context.Background()).CreateBillingUpgradeRequest(createBillingUpgradeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BillingApi.CreateBillingUpgrade``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBillingUpgrade`: CreateBillingUpgradeResponse
    fmt.Fprintf(os.Stdout, "Response from `BillingApi.CreateBillingUpgrade`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateBillingUpgradeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createBillingUpgradeRequest** | **CreateBillingUpgradeRequest** |  | 

### Return type

**CreateBillingUpgradeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetBillingUsage

> GetBillingUsageResponse GetBillingUsage(ctx).Execute()

A store's plan and its usage against the plan's limits (used of limit, per metered limit).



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
    resp, r, err := apiClient.BillingApi.GetBillingUsage(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BillingApi.GetBillingUsage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetBillingUsage`: GetBillingUsageResponse
    fmt.Fprintf(os.Stdout, "Response from `BillingApi.GetBillingUsage`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetBillingUsageRequest struct via the builder pattern


### Return type

**GetBillingUsageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetBillingUsagePolicy

> GetBillingUsagePolicyResponse GetBillingUsagePolicy(ctx).Execute()

A store's usage policy: what happens at 100% of a monthly plan limit.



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
    resp, r, err := apiClient.BillingApi.GetBillingUsagePolicy(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BillingApi.GetBillingUsagePolicy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetBillingUsagePolicy`: GetBillingUsagePolicyResponse
    fmt.Fprintf(os.Stdout, "Response from `BillingApi.GetBillingUsagePolicy`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetBillingUsagePolicyRequest struct via the builder pattern


### Return type

**GetBillingUsagePolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListBillingAppAllowances

> ListBillingAppAllowancesResponse ListBillingAppAllowances(ctx).Execute()

Your listing allowances through OAuth apps (used of limit, per app, with its platform scope).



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
    resp, r, err := apiClient.BillingApi.ListBillingAppAllowances(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BillingApi.ListBillingAppAllowances``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListBillingAppAllowances`: ListBillingAppAllowancesResponse
    fmt.Fprintf(os.Stdout, "Response from `BillingApi.ListBillingAppAllowances`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListBillingAppAllowancesRequest struct via the builder pattern


### Return type

**ListBillingAppAllowancesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListBillingInvoices

> ListBillingInvoicesResponse ListBillingInvoices(ctx).Cursor(cursor).Status(status).From(from).To(to).Min(min).Max(max).Q(q).Limit(limit).Execute()

List a store's plan invoices, newest first, with search and filters.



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
    cursor := "cursor_example" // string |  (optional)
    status := "status_example" // string |  (optional)
    from := "from_example" // string |  (optional)
    to := "to_example" // string |  (optional)
    min := int32(56) // int32 |  (optional)
    max := int32(56) // int32 |  (optional)
    q := "q_example" // string |  (optional)
    limit := int32(56) // int32 |  (optional) (default to 25)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BillingApi.ListBillingInvoices(context.Background()).Cursor(cursor).Status(status).From(from).To(to).Min(min).Max(max).Q(q).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BillingApi.ListBillingInvoices``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListBillingInvoices`: ListBillingInvoicesResponse
    fmt.Fprintf(os.Stdout, "Response from `BillingApi.ListBillingInvoices`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListBillingInvoicesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **string** |  | 
 **status** | **string** |  | 
 **from** | **string** |  | 
 **to** | **string** |  | 
 **min** | **int32** |  | 
 **max** | **int32** |  | 
 **q** | **string** |  | 
 **limit** | **int32** |  | [default to 25]

### Return type

**ListBillingInvoicesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListBillingPlans

> ListBillingPlansResponse ListBillingPlans(ctx).Execute()

List the plans with their prices, limits and features.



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
    resp, r, err := apiClient.BillingApi.ListBillingPlans(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BillingApi.ListBillingPlans``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListBillingPlans`: ListBillingPlansResponse
    fmt.Fprintf(os.Stdout, "Response from `BillingApi.ListBillingPlans`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListBillingPlansRequest struct via the builder pattern


### Return type

**ListBillingPlansResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateBillingUsagePolicy

> GetBillingUsagePolicyResponse UpdateBillingUsagePolicy(ctx).UpdateBillingUsagePolicyRequest(updateBillingUsagePolicyRequest).Execute()

Set a store's usage policy: what happens at 100% of a monthly plan limit.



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
    updateBillingUsagePolicyRequest := *openapiclient.NewUpdateBillingUsagePolicyRequest("AtLimit_example") // UpdateBillingUsagePolicyRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BillingApi.UpdateBillingUsagePolicy(context.Background()).UpdateBillingUsagePolicyRequest(updateBillingUsagePolicyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BillingApi.UpdateBillingUsagePolicy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateBillingUsagePolicy`: GetBillingUsagePolicyResponse
    fmt.Fprintf(os.Stdout, "Response from `BillingApi.UpdateBillingUsagePolicy`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateBillingUsagePolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateBillingUsagePolicyRequest** | **UpdateBillingUsagePolicyRequest** |  | 

### Return type

**GetBillingUsagePolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

