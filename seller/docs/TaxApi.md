# \TaxApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateMileage**](TaxApi.md#CreateMileage) | **Post** /v1/mileage | Create a mileage entry. roundTrip doubles miles (miles is then one way); fromPlaceId/toPlaceId name saved places (miles may be left out when the pair was driven before); repeatWeeklyUntil writes one trip per week up to that date (not past today); sourcingLogRef ties the trip to a sourcing receipt (one trip per receipt, else 409).
[**CreateMileageFromSourcing**](TaxApi.md#CreateMileageFromSourcing) | **Post** /v1/mileage/from-sourcing | Suggested round trips for sourcing-log receipts that name a vendor: each with a ready POST /v1/mileage draft (from the home place to the saved place the vendor names) and the trip already logged for it, if any. Writes nothing.
[**CreateMileagePlace**](TaxApi.md#CreateMileagePlace) | **Post** /v1/mileage/places | Save a mileage place (name, address, optional lat/lng; isHome makes it the one home).
[**DeleteMileage**](TaxApi.md#DeleteMileage) | **Delete** /v1/mileage/{id} | Delete a mileage entry.
[**DeleteMileagePlace**](TaxApi.md#DeleteMileagePlace) | **Delete** /v1/mileage/places/{id} | Delete a saved mileage place.
[**GetMileagePlace**](TaxApi.md#GetMileagePlace) | **Get** /v1/mileage/places/{id} | One saved mileage place.
[**GetMileagePlaceRoute**](TaxApi.md#GetMileagePlaceRoute) | **Get** /v1/mileage/places/route | The one-way miles of the newest trip logged between two saved places (either direction); legMiles null when never driven.
[**GetMileageSummary**](TaxApi.md#GetMileageSummary) | **Get** /v1/mileage/summary | Annual mileage totals + IRS deduction. Each trip is priced at the IRS rate on its own date (2026 has two rates, listed in &#x60;rates&#x60;); &#x60;ratePerMile&#x60; is the January rate.
[**GetTaxSalesTax**](TaxApi.md#GetTaxSalesTax) | **Get** /v1/tax/sales-tax | Crossly marketplace sales Crossly did not collect sales tax on, by jurisdiction.
[**GetTaxScheduleC**](TaxApi.md#GetTaxScheduleC) | **Get** /v1/tax/schedule-c | Schedule C JSON for a tax year (default the current year), from the same P&amp;L as GET /v1/books: line 1 gross receipts before refunds, line 2 refunds, COGS in Part III, completed sales only. GET /v1/books has the full P&amp;L by period.
[**ListMileage**](TaxApi.md#ListMileage) | **Get** /v1/mileage | List mileage entries, newest trip first, paged (limit up to 500). Narrow by year and/or an inclusive from/to date range.
[**ListMileagePlaces**](TaxApi.md#ListMileagePlaces) | **Get** /v1/mileage/places | List saved mileage places (home first).
[**ListTaxCrosslyCollects**](TaxApi.md#ListTaxCrosslyCollects) | **Get** /v1/tax/crossly-collects | Where Crossly collects sales tax today (its active Stripe Tax registrations).
[**ListTaxSalesTaxNotCollected**](TaxApi.md#ListTaxSalesTaxNotCollected) | **Get** /v1/tax/sales-tax/not-collected | The individual Crossly sales Crossly did not collect sales tax on, newest first.
[**UpdateMileage**](TaxApi.md#UpdateMileage) | **Patch** /v1/mileage/{id} | Update a mileage entry. Toggling roundTrip without miles keeps the one-way leg and recomputes the total.
[**UpdateMileagePlace**](TaxApi.md#UpdateMileagePlace) | **Patch** /v1/mileage/places/{id} | Update a saved mileage place.



## CreateMileage

> CreateMileageResponse CreateMileage(ctx).CreateMileageRequest(createMileageRequest).Execute()

Create a mileage entry. roundTrip doubles miles (miles is then one way); fromPlaceId/toPlaceId name saved places (miles may be left out when the pair was driven before); repeatWeeklyUntil writes one trip per week up to that date (not past today); sourcingLogRef ties the trip to a sourcing receipt (one trip per receipt, else 409).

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
    createMileageRequest := *openapiclient.NewCreateMileageRequest("Date_example", "Purpose_example") // CreateMileageRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.CreateMileage(context.Background()).CreateMileageRequest(createMileageRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.CreateMileage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMileage`: CreateMileageResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.CreateMileage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateMileageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMileageRequest** | **CreateMileageRequest** |  | 

### Return type

**CreateMileageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMileageFromSourcing

> CreateMileageFromSourcingResponse CreateMileageFromSourcing(ctx).CreateMileageFromSourcingRequest(createMileageFromSourcingRequest).Execute()

Suggested round trips for sourcing-log receipts that name a vendor: each with a ready POST /v1/mileage draft (from the home place to the saved place the vendor names) and the trip already logged for it, if any. Writes nothing.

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
    createMileageFromSourcingRequest := *openapiclient.NewCreateMileageFromSourcingRequest() // CreateMileageFromSourcingRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.CreateMileageFromSourcing(context.Background()).CreateMileageFromSourcingRequest(createMileageFromSourcingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.CreateMileageFromSourcing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMileageFromSourcing`: CreateMileageFromSourcingResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.CreateMileageFromSourcing`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateMileageFromSourcingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMileageFromSourcingRequest** | **CreateMileageFromSourcingRequest** |  | 

### Return type

**CreateMileageFromSourcingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMileagePlace

> ListMileagePlacesItem CreateMileagePlace(ctx).CreateMileagePlaceRequest(createMileagePlaceRequest).Execute()

Save a mileage place (name, address, optional lat/lng; isHome makes it the one home).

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
    createMileagePlaceRequest := *openapiclient.NewCreateMileagePlaceRequest("Name_example") // CreateMileagePlaceRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.CreateMileagePlace(context.Background()).CreateMileagePlaceRequest(createMileagePlaceRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.CreateMileagePlace``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMileagePlace`: ListMileagePlacesItem
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.CreateMileagePlace`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateMileagePlaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMileagePlaceRequest** | **CreateMileagePlaceRequest** |  | 

### Return type

**ListMileagePlacesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteMileage

> OkResponse DeleteMileage(ctx, id).Execute()

Delete a mileage entry.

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
    resp, r, err := apiClient.TaxApi.DeleteMileage(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.DeleteMileage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteMileage`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.DeleteMileage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMileageRequest struct via the builder pattern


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


## DeleteMileagePlace

> OkResponse DeleteMileagePlace(ctx, id).Execute()

Delete a saved mileage place.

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
    resp, r, err := apiClient.TaxApi.DeleteMileagePlace(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.DeleteMileagePlace``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteMileagePlace`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.DeleteMileagePlace`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMileagePlaceRequest struct via the builder pattern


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


## GetMileagePlace

> ListMileagePlacesItem GetMileagePlace(ctx, id).Execute()

One saved mileage place.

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
    resp, r, err := apiClient.TaxApi.GetMileagePlace(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.GetMileagePlace``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMileagePlace`: ListMileagePlacesItem
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.GetMileagePlace`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMileagePlaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListMileagePlacesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMileagePlaceRoute

> GetMileagePlaceRouteResponse GetMileagePlaceRoute(ctx).FromPlaceId(fromPlaceId).ToPlaceId(toPlaceId).Execute()

The one-way miles of the newest trip logged between two saved places (either direction); legMiles null when never driven.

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
    fromPlaceId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    toPlaceId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.GetMileagePlaceRoute(context.Background()).FromPlaceId(fromPlaceId).ToPlaceId(toPlaceId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.GetMileagePlaceRoute``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMileagePlaceRoute`: GetMileagePlaceRouteResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.GetMileagePlaceRoute`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetMileagePlaceRouteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **fromPlaceId** | **string** |  | 
 **toPlaceId** | **string** |  | 

### Return type

**GetMileagePlaceRouteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMileageSummary

> GetMileageSummaryResponse GetMileageSummary(ctx).Year(year).Execute()

Annual mileage totals + IRS deduction. Each trip is priced at the IRS rate on its own date (2026 has two rates, listed in `rates`); `ratePerMile` is the January rate.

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
    year := int32(56) // int32 | Calendar tax year. Default the current year. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.GetMileageSummary(context.Background()).Year(year).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.GetMileageSummary``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMileageSummary`: GetMileageSummaryResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.GetMileageSummary`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetMileageSummaryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **int32** | Calendar tax year. Default the current year. | 

### Return type

**GetMileageSummaryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTaxSalesTax

> GetTaxSalesTaxResponse GetTaxSalesTax(ctx).From(from).To(to).Execute()

Crossly marketplace sales Crossly did not collect sales tax on, by jurisdiction.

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
    from := "from_example" // string | YYYY-MM-DD, inclusive. Default 1 January this year. (optional)
    to := "to_example" // string | YYYY-MM-DD, inclusive. Default now. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.GetTaxSalesTax(context.Background()).From(from).To(to).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.GetTaxSalesTax``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTaxSalesTax`: GetTaxSalesTaxResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.GetTaxSalesTax`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetTaxSalesTaxRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string** | YYYY-MM-DD, inclusive. Default 1 January this year. | 
 **to** | **string** | YYYY-MM-DD, inclusive. Default now. | 

### Return type

**GetTaxSalesTaxResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetTaxScheduleC

> GetTaxScheduleCResponse GetTaxScheduleC(ctx).Year(year).Execute()

Schedule C JSON for a tax year (default the current year), from the same P&L as GET /v1/books: line 1 gross receipts before refunds, line 2 refunds, COGS in Part III, completed sales only. GET /v1/books has the full P&L by period.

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
    year := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.GetTaxScheduleC(context.Background()).Year(year).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.GetTaxScheduleC``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetTaxScheduleC`: GetTaxScheduleCResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.GetTaxScheduleC`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetTaxScheduleCRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **float32** |  | 

### Return type

**GetTaxScheduleCResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMileage

> ListMileageResponse ListMileage(ctx).Year(year).From(from).To(to).Page(page).Limit(limit).Execute()

List mileage entries, newest trip first, paged (limit up to 500). Narrow by year and/or an inclusive from/to date range.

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
    year := int32(56) // int32 | Only trips dated in this calendar year. (optional)
    from := "from_example" // string | YYYY-MM-DD, inclusive. Only trips on or after this date. Combines with year. (optional)
    to := "to_example" // string | YYYY-MM-DD, inclusive. Only trips on or before this date; from <= to. (optional)
    page := int32(56) // int32 | 1-indexed page. Default 1. (optional)
    limit := int32(56) // int32 | Rows per page, default 100, clamped to 500. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.ListMileage(context.Background()).Year(year).From(from).To(to).Page(page).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.ListMileage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMileage`: ListMileageResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.ListMileage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListMileageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **int32** | Only trips dated in this calendar year. | 
 **from** | **string** | YYYY-MM-DD, inclusive. Only trips on or after this date. Combines with year. | 
 **to** | **string** | YYYY-MM-DD, inclusive. Only trips on or before this date; from &lt;&#x3D; to. | 
 **page** | **int32** | 1-indexed page. Default 1. | 
 **limit** | **int32** | Rows per page, default 100, clamped to 500. | 

### Return type

**ListMileageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMileagePlaces

> ListMileagePlacesResponse ListMileagePlaces(ctx).Execute()

List saved mileage places (home first).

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
    resp, r, err := apiClient.TaxApi.ListMileagePlaces(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.ListMileagePlaces``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMileagePlaces`: ListMileagePlacesResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.ListMileagePlaces`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListMileagePlacesRequest struct via the builder pattern


### Return type

**ListMileagePlacesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListTaxCrosslyCollects

> ListTaxCrosslyCollectsResponse ListTaxCrosslyCollects(ctx).Execute()

Where Crossly collects sales tax today (its active Stripe Tax registrations).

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
    resp, r, err := apiClient.TaxApi.ListTaxCrosslyCollects(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.ListTaxCrosslyCollects``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListTaxCrosslyCollects`: ListTaxCrosslyCollectsResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.ListTaxCrosslyCollects`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListTaxCrosslyCollectsRequest struct via the builder pattern


### Return type

**ListTaxCrosslyCollectsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListTaxSalesTaxNotCollected

> ListTaxSalesTaxNotCollectedResponse ListTaxSalesTaxNotCollected(ctx).From(from).To(to).Page(page).Limit(limit).Execute()

The individual Crossly sales Crossly did not collect sales tax on, newest first.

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
    from := "from_example" // string |  (optional)
    to := "to_example" // string |  (optional)
    page := int32(56) // int32 |  (optional)
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.ListTaxSalesTaxNotCollected(context.Background()).From(from).To(to).Page(page).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.ListTaxSalesTaxNotCollected``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListTaxSalesTaxNotCollected`: ListTaxSalesTaxNotCollectedResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.ListTaxSalesTaxNotCollected`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListTaxSalesTaxNotCollectedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string** |  | 
 **to** | **string** |  | 
 **page** | **int32** |  | 
 **limit** | **int32** |  | 

### Return type

**ListTaxSalesTaxNotCollectedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateMileage

> UpdateMileageResponse UpdateMileage(ctx, id).UpdateMileageRequest(updateMileageRequest).Execute()

Update a mileage entry. Toggling roundTrip without miles keeps the one-way leg and recomputes the total.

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
    updateMileageRequest := *openapiclient.NewUpdateMileageRequest() // UpdateMileageRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.UpdateMileage(context.Background(), id).UpdateMileageRequest(updateMileageRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.UpdateMileage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateMileage`: UpdateMileageResponse
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.UpdateMileage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMileageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateMileageRequest** | **UpdateMileageRequest** |  | 

### Return type

**UpdateMileageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateMileagePlace

> ListMileagePlacesItem UpdateMileagePlace(ctx, id).UpdateMileagePlaceRequest(updateMileagePlaceRequest).Execute()

Update a saved mileage place.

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
    updateMileagePlaceRequest := *openapiclient.NewUpdateMileagePlaceRequest() // UpdateMileagePlaceRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TaxApi.UpdateMileagePlace(context.Background(), id).UpdateMileagePlaceRequest(updateMileagePlaceRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TaxApi.UpdateMileagePlace``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateMileagePlace`: ListMileagePlacesItem
    fmt.Fprintf(os.Stdout, "Response from `TaxApi.UpdateMileagePlace`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMileagePlaceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateMileagePlaceRequest** | **UpdateMileagePlaceRequest** |  | 

### Return type

**ListMileagePlacesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

