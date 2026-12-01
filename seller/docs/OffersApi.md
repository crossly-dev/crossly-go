# \OffersApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateOfferRespond**](OffersApi.md#CreateOfferRespond) | **Post** /v1/offers/{id}/respond | Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.
[**CreateOfferRule**](OffersApi.md#CreateOfferRule) | **Post** /v1/offer-rules | Make offer rules for a marketplace.
[**CreateOfferRuleCopy**](OffersApi.md#CreateOfferRuleCopy) | **Post** /v1/offer-rules/{id}/copy | Copy offer rules to other marketplaces.
[**DeleteOfferRule**](OffersApi.md#DeleteOfferRule) | **Delete** /v1/offer-rules/{id} | Remove offer rules. Their past runs stay in the workflow history.
[**GetListingOfferFloor**](OffersApi.md#GetListingOfferFloor) | **Get** /v1/listings/{id}/offer-floor | The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.
[**GetOffer**](OffersApi.md#GetOffer) | **Get** /v1/offers | List buyer offers on your Crossly marketplace listings, including bundles.
[**GetOfferRule**](OffersApi.md#GetOfferRule) | **Get** /v1/offer-rules/{id} | One offer rule set.
[**ListOfferRuleActivity**](OffersApi.md#ListOfferRuleActivity) | **Get** /v1/offer-rules/activity | What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.
[**ListOfferRules**](OffersApi.md#ListOfferRules) | **Get** /v1/offer-rules | List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.
[**UpdateOfferRule**](OffersApi.md#UpdateOfferRule) | **Patch** /v1/offer-rules/{id} | Change offer rules (name, the whole config) or turn them on / off with &#x60;active&#x60;.



## CreateOfferRespond

> CreateOfferRespondResponse CreateOfferRespond(ctx, id).CreateOfferRespondRequest(createOfferRespondRequest).Execute()

Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.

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
    id := "id_example" // string | Offer UUID.
    createOfferRespondRequest := *openapiclient.NewCreateOfferRespondRequest("Action_example") // CreateOfferRespondRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.CreateOfferRespond(context.Background(), id).CreateOfferRespondRequest(createOfferRespondRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.CreateOfferRespond``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateOfferRespond`: CreateOfferRespondResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.CreateOfferRespond`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | Offer UUID. | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateOfferRespondRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createOfferRespondRequest** | **CreateOfferRespondRequest** |  | 

### Return type

**CreateOfferRespondResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateOfferRule

> CreateOfferRuleResponse CreateOfferRule(ctx).CreateOfferRuleRequest(createOfferRuleRequest).Execute()

Make offer rules for a marketplace.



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
    createOfferRuleRequest := *openapiclient.NewCreateOfferRuleRequest("Platform_example", *openapiclient.NewCreateOfferRuleRequestConfig([]openapiclient.CreateOfferRuleRequestConfigBands{*openapiclient.NewCreateOfferRuleRequestConfigBands(float32(123), NullableFloat32(123), float32(123))})) // CreateOfferRuleRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.CreateOfferRule(context.Background()).CreateOfferRuleRequest(createOfferRuleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.CreateOfferRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateOfferRule`: CreateOfferRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.CreateOfferRule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateOfferRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createOfferRuleRequest** | **CreateOfferRuleRequest** |  | 

### Return type

**CreateOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateOfferRuleCopy

> CreateOfferRuleCopyResponse CreateOfferRuleCopy(ctx, id).CreateOfferRuleCopyRequest(createOfferRuleCopyRequest).Execute()

Copy offer rules to other marketplaces.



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
    id := "id_example" // string | 
    createOfferRuleCopyRequest := *openapiclient.NewCreateOfferRuleCopyRequest([]string{"Platforms_example"}) // CreateOfferRuleCopyRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.CreateOfferRuleCopy(context.Background(), id).CreateOfferRuleCopyRequest(createOfferRuleCopyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.CreateOfferRuleCopy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateOfferRuleCopy`: CreateOfferRuleCopyResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.CreateOfferRuleCopy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateOfferRuleCopyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createOfferRuleCopyRequest** | **CreateOfferRuleCopyRequest** |  | 

### Return type

**CreateOfferRuleCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteOfferRule

> DeleteStoryResponse DeleteOfferRule(ctx, id).Execute()

Remove offer rules. Their past runs stay in the workflow history.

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
    id := "id_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.DeleteOfferRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.DeleteOfferRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteOfferRule`: DeleteStoryResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.DeleteOfferRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteOfferRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingOfferFloor

> GetListingOfferFloorResponse GetListingOfferFloor(ctx, id).Platform(platform).Execute()

The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.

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
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.GetListingOfferFloor(context.Background(), id).Platform(platform).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.GetListingOfferFloor``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingOfferFloor`: GetListingOfferFloorResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.GetListingOfferFloor`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingOfferFloorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string** |  | 


### Return type

**GetListingOfferFloorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetOffer

> GetOfferResponse GetOffer(ctx).Status(status).Limit(limit).Execute()

List buyer offers on your Crossly marketplace listings, including bundles.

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
    status := "status_example" // string | Filter to one status. Omit for all. (optional)
    limit := int32(56) // int32 |  (optional) (default to 50)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.GetOffer(context.Background()).Status(status).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.GetOffer``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetOffer`: GetOfferResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.GetOffer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetOfferRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** | Filter to one status. Omit for all. | 
 **limit** | **int32** |  | [default to 50]

### Return type

**GetOfferResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetOfferRule

> GetOfferRuleResponse GetOfferRule(ctx, id).Execute()

One offer rule set.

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
    id := "id_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.GetOfferRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.GetOfferRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetOfferRule`: GetOfferRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.GetOfferRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetOfferRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListOfferRuleActivity

> ListOfferRuleActivityResponse ListOfferRuleActivity(ctx).RuleSetId(ruleSetId).Limit(limit).Execute()

What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.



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
    ruleSetId := "ruleSetId_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.ListOfferRuleActivity(context.Background()).RuleSetId(ruleSetId).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.ListOfferRuleActivity``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListOfferRuleActivity`: ListOfferRuleActivityResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.ListOfferRuleActivity`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListOfferRuleActivityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ruleSetId** | **string** |  | 
 **limit** | **float32** |  | 

### Return type

**ListOfferRuleActivityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListOfferRules

> ListOfferRulesResponse ListOfferRules(ctx).Execute()

List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.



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
    resp, r, err := apiClient.OffersApi.ListOfferRules(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.ListOfferRules``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListOfferRules`: ListOfferRulesResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.ListOfferRules`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListOfferRulesRequest struct via the builder pattern


### Return type

**ListOfferRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateOfferRule

> CreateOfferRuleResponse UpdateOfferRule(ctx, id).UpdateOfferRuleRequest(updateOfferRuleRequest).Execute()

Change offer rules (name, the whole config) or turn them on / off with `active`.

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
    id := "id_example" // string | 
    updateOfferRuleRequest := *openapiclient.NewUpdateOfferRuleRequest() // UpdateOfferRuleRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.OffersApi.UpdateOfferRule(context.Background(), id).UpdateOfferRuleRequest(updateOfferRuleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `OffersApi.UpdateOfferRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateOfferRule`: CreateOfferRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `OffersApi.UpdateOfferRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateOfferRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateOfferRuleRequest** | **UpdateOfferRuleRequest** |  | 

### Return type

**CreateOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

