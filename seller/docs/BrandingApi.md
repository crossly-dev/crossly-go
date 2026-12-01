# \BrandingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateBrandingDrop**](BrandingApi.md#CreateBrandingDrop) | **Post** /v1/branding/drops | Create a drop as a draft. &#x60;config&#x60; is the full drop config (what, where: shop|world|live|storefront|featured, format, access, limits, pricing, schedule, promotion, fulfilment, release {platforms, crosslyLeadMinutes, endRule delist|keep|reprice, repriceCents}: drop everywhere). Returns rule problems to fix before publishing. The drop carries releasePlatforms; one drop read also carries releases (per-marketplace state).
[**CreateBrandingDropControl**](BrandingApi.md#CreateBrandingDropControl) | **Post** /v1/branding/drops/{id}/controls/{control} | Live controls: pause, resume, extend (body endsAt), release-wave, end, draw (raffle).
[**CreateBrandingDropPublish**](BrandingApi.md#CreateBrandingDropPublish) | **Post** /v1/branding/drops/{id}/publish | Publish: scheduled, or pending_review for a brand partner without self-publish. Brand partners need a verified business on Stripe (403 business_verification_required).
[**CreateBrandingDropReleaseRetry**](BrandingApi.md#CreateBrandingDropReleaseRetry) | **Post** /v1/branding/drops/{id}/releases/{platform}/retry | Drop everywhere: resend one marketplace&#39;s failed publishes of a released drop (config.release.platforms). Only listings not already selling there are sent. The drop&#39;s &#x60;releases&#x60; rows show each marketplace&#39;s state. 409 before the marketplaces&#39; turn or after the drop is over.
[**CreateBrandingDropRestockRun**](BrandingApi.md#CreateBrandingDropRestockRun) | **Post** /v1/branding/drops/{id}/restock-run | Restock run for a sold-out or ended drop: a link-only group buy on one of its restocked listings ({ platformListingId?, tiers, goalQty?, minQtyToProceed?, perBuyerMax?, days?, paymentMode?, priorityHours?, title?, description?, shareCopy? }). Waitlisted, raffle-losing and notify entrants of the drop are told and join first for priorityHours. One run per drop (409 after).
[**CreateBrandingEventCancel**](BrandingApi.md#CreateBrandingEventCancel) | **Post** /v1/branding/events/{id}/cancel | Cancel a published event with the reason attendees see.
[**CreateBrandingEventCheckIn**](BrandingApi.md#CreateBrandingEventCheckIn) | **Post** /v1/branding/events/{id}/check-in | Check a ticket in at the door by its QR token.
[**CreateBrandingEventMessage**](BrandingApi.md#CreateBrandingEventMessage) | **Post** /v1/branding/events/{id}/messages | Message the event&#39;s attendees: all, going, or ticketed.
[**DeleteBrandingDrop**](BrandingApi.md#DeleteBrandingDrop) | **Delete** /v1/branding/drops/{id} | Delete a draft, or cancel a scheduled drop. A live drop is ended with the end control.
[**GetBrandingBrand**](BrandingApi.md#GetBrandingBrand) | **Get** /v1/branding/brand | Your brand profile (approved brand partners).
[**GetBrandingBrandTerm**](BrandingApi.md#GetBrandingBrandTerm) | **Get** /v1/branding/brand/terms | Your partner terms (fee, drops per month, units per drop, self-publish, pre-bids, promotion tier), this month&#39;s drop usage and the terms history.
[**GetBrandingBusinessVerification**](BrandingApi.md#GetBrandingBusinessVerification) | **Get** /v1/branding/business-verification | Whether your Stripe account is a verified business (company, EIN/tax id verified, payouts on), with reasons and the page to fix it.
[**GetBrandingDrop**](BrandingApi.md#GetBrandingDrop) | **Get** /v1/branding/drops/{id} | One of your drops.
[**GetBrandingEvent**](BrandingApi.md#GetBrandingEvent) | **Get** /v1/branding/events | Your events: upcoming grouped by date (today, this_week, later), or past.
[**GetBrandingSetting**](BrandingApi.md#GetBrandingSetting) | **Get** /v1/branding/settings | The store’s Branding defaults new drops start from: timezone, notifyFollowers, botQueue, botCaptcha, cartHoldMinutes, leftovers.
[**ListBrandingBrandSellerSearch**](BrandingApi.md#ListBrandingBrandSellerSearch) | **Get** /v1/branding/brand/sellers/search | Find a store to authorise by its name or slug (?q&#x3D;, at least 2 characters).
[**ListBrandingBrandSellers**](BrandingApi.md#ListBrandingBrandSellers) | **Get** /v1/branding/brand/sellers | Your authorised sellers (approved brand partners), each with its store name and status.
[**ListBrandingDropBuyers**](BrandingApi.md#ListBrandingDropBuyers) | **Get** /v1/branding/drops/{id}/buyers | A drop&#39;s buyers: public username, units claimed, order id and when, oldest first.
[**ListBrandingDropVaultFulfilment**](BrandingApi.md#ListBrandingDropVaultFulfilment) | **Get** /v1/branding/drops/{id}/vault-fulfilment | A vault-held drop&#39;s sales the Crossly vault ships, oldest first: each order, whether the vault is shipping it (vault_ships), waits for its ship fee (awaiting_payment) or shipped it, with the tracking.
[**ListBrandingDrops**](BrandingApi.md#ListBrandingDrops) | **Get** /v1/branding/drops | Your drops, newest first, with config, waves, counts (entries, holding, sold, buyers) and phase. ?scope&#x3D;upcoming|live|past|drafts|all.
[**UpdateBrandingBrand**](BrandingApi.md#UpdateBrandingBrand) | **Patch** /v1/branding/brand | Edit your brand profile: logoUrl, bannerUrl, story, links.
[**UpdateBrandingBrandSeller**](BrandingApi.md#UpdateBrandingBrandSeller) | **Put** /v1/branding/brand/sellers | Authorise a seller to sell your brand, or revoke them: { sellerUserId, status: active|revoked, note? }.
[**UpdateBrandingDrop**](BrandingApi.md#UpdateBrandingDrop) | **Patch** /v1/branding/drops/{id} | Edit a drop that is not live yet. A published drop refuses rule problems (400 drop_config_problems).
[**UpdateBrandingEventSetting**](BrandingApi.md#UpdateBrandingEventSetting) | **Put** /v1/branding/events/{id}/settings | Save an event&#39;s full settings (where, access, reminders, check-in, recording, linked drops) and ticket tiers.
[**UpdateBrandingSetting**](BrandingApi.md#UpdateBrandingSetting) | **Patch** /v1/branding/settings | Change the store’s Branding defaults (any subset of the fields).



## CreateBrandingDrop

> CreateBrandingDropResponse CreateBrandingDrop(ctx).CreateBrandingDropRequest(createBrandingDropRequest).Execute()

Create a drop as a draft. `config` is the full drop config (what, where: shop|world|live|storefront|featured, format, access, limits, pricing, schedule, promotion, fulfilment, release {platforms, crosslyLeadMinutes, endRule delist|keep|reprice, repriceCents}: drop everywhere). Returns rule problems to fix before publishing. The drop carries releasePlatforms; one drop read also carries releases (per-marketplace state).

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
    createBrandingDropRequest := *openapiclient.NewCreateBrandingDropRequest("Name_example", map[string]interface{}{"key": interface{}(123)}) // CreateBrandingDropRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.CreateBrandingDrop(context.Background()).CreateBrandingDropRequest(createBrandingDropRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.CreateBrandingDrop``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBrandingDrop`: CreateBrandingDropResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.CreateBrandingDrop`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateBrandingDropRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createBrandingDropRequest** | **CreateBrandingDropRequest** |  | 

### Return type

**CreateBrandingDropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateBrandingDropControl

> GetBrandingDropResponse CreateBrandingDropControl(ctx, id, control).CreateBrandingDropControlRequest(createBrandingDropControlRequest).Execute()

Live controls: pause, resume, extend (body endsAt), release-wave, end, draw (raffle).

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
    control := "control_example" // string | 
    createBrandingDropControlRequest := *openapiclient.NewCreateBrandingDropControlRequest() // CreateBrandingDropControlRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.CreateBrandingDropControl(context.Background(), id, control).CreateBrandingDropControlRequest(createBrandingDropControlRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.CreateBrandingDropControl``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBrandingDropControl`: GetBrandingDropResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.CreateBrandingDropControl`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**control** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBrandingDropControlRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createBrandingDropControlRequest** | **CreateBrandingDropControlRequest** |  | 

### Return type

**GetBrandingDropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateBrandingDropPublish

> CreateBrandingDropPublishResponse CreateBrandingDropPublish(ctx, id).Execute()

Publish: scheduled, or pending_review for a brand partner without self-publish. Brand partners need a verified business on Stripe (403 business_verification_required).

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
    resp, r, err := apiClient.BrandingApi.CreateBrandingDropPublish(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.CreateBrandingDropPublish``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBrandingDropPublish`: CreateBrandingDropPublishResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.CreateBrandingDropPublish`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBrandingDropPublishRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateBrandingDropPublishResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateBrandingDropReleaseRetry

> CreateBrandingDropReleaseRetryResponse CreateBrandingDropReleaseRetry(ctx, id, platform).Execute()

Drop everywhere: resend one marketplace's failed publishes of a released drop (config.release.platforms). Only listings not already selling there are sent. The drop's `releases` rows show each marketplace's state. 409 before the marketplaces' turn or after the drop is over.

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
    platform := "platform_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.CreateBrandingDropReleaseRetry(context.Background(), id, platform).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.CreateBrandingDropReleaseRetry``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBrandingDropReleaseRetry`: CreateBrandingDropReleaseRetryResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.CreateBrandingDropReleaseRetry`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBrandingDropReleaseRetryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**CreateBrandingDropReleaseRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateBrandingDropRestockRun

> CreateBrandingDropRestockRunResponse CreateBrandingDropRestockRun(ctx, id).CreateBrandingDropRestockRunRequest(createBrandingDropRestockRunRequest).Execute()

Restock run for a sold-out or ended drop: a link-only group buy on one of its restocked listings ({ platformListingId?, tiers, goalQty?, minQtyToProceed?, perBuyerMax?, days?, paymentMode?, priorityHours?, title?, description?, shareCopy? }). Waitlisted, raffle-losing and notify entrants of the drop are told and join first for priorityHours. One run per drop (409 after).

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
    createBrandingDropRestockRunRequest := *openapiclient.NewCreateBrandingDropRestockRunRequest([]openapiclient.MinQtyPriceCents{*openapiclient.NewMinQtyPriceCents(float32(123), float32(123))}) // CreateBrandingDropRestockRunRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.CreateBrandingDropRestockRun(context.Background(), id).CreateBrandingDropRestockRunRequest(createBrandingDropRestockRunRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.CreateBrandingDropRestockRun``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBrandingDropRestockRun`: CreateBrandingDropRestockRunResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.CreateBrandingDropRestockRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBrandingDropRestockRunRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createBrandingDropRestockRunRequest** | **CreateBrandingDropRestockRunRequest** |  | 

### Return type

**CreateBrandingDropRestockRunResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateBrandingEventCancel

> CreateBrandingEventCancelResponse CreateBrandingEventCancel(ctx, id).ReasonRequest(reasonRequest).Execute()

Cancel a published event with the reason attendees see.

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
    reasonRequest := *openapiclient.NewReasonRequest("Reason_example") // ReasonRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.CreateBrandingEventCancel(context.Background(), id).ReasonRequest(reasonRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.CreateBrandingEventCancel``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBrandingEventCancel`: CreateBrandingEventCancelResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.CreateBrandingEventCancel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBrandingEventCancelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **reasonRequest** | **ReasonRequest** |  | 

### Return type

**CreateBrandingEventCancelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateBrandingEventCheckIn

> CreateBrandingEventCheckInResponse CreateBrandingEventCheckIn(ctx, id).CreateBrandingEventCheckInRequest(createBrandingEventCheckInRequest).Execute()

Check a ticket in at the door by its QR token.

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
    createBrandingEventCheckInRequest := *openapiclient.NewCreateBrandingEventCheckInRequest("QrToken_example") // CreateBrandingEventCheckInRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.CreateBrandingEventCheckIn(context.Background(), id).CreateBrandingEventCheckInRequest(createBrandingEventCheckInRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.CreateBrandingEventCheckIn``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBrandingEventCheckIn`: CreateBrandingEventCheckInResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.CreateBrandingEventCheckIn`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBrandingEventCheckInRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createBrandingEventCheckInRequest** | **CreateBrandingEventCheckInRequest** |  | 

### Return type

**CreateBrandingEventCheckInResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateBrandingEventMessage

> CreateBrandingEventMessageResponse CreateBrandingEventMessage(ctx, id).CreateBrandingEventMessageRequest(createBrandingEventMessageRequest).Execute()

Message the event's attendees: all, going, or ticketed.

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
    createBrandingEventMessageRequest := *openapiclient.NewCreateBrandingEventMessageRequest("Body_example") // CreateBrandingEventMessageRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.CreateBrandingEventMessage(context.Background(), id).CreateBrandingEventMessageRequest(createBrandingEventMessageRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.CreateBrandingEventMessage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateBrandingEventMessage`: CreateBrandingEventMessageResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.CreateBrandingEventMessage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateBrandingEventMessageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createBrandingEventMessageRequest** | **CreateBrandingEventMessageRequest** |  | 

### Return type

**CreateBrandingEventMessageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteBrandingDrop

> DeleteBrandingDropResponse DeleteBrandingDrop(ctx, id).Execute()

Delete a draft, or cancel a scheduled drop. A live drop is ended with the end control.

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
    resp, r, err := apiClient.BrandingApi.DeleteBrandingDrop(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.DeleteBrandingDrop``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteBrandingDrop`: DeleteBrandingDropResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.DeleteBrandingDrop`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteBrandingDropRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteBrandingDropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetBrandingBrand

> GetBrandingBrandResponse GetBrandingBrand(ctx).Execute()

Your brand profile (approved brand partners).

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
    resp, r, err := apiClient.BrandingApi.GetBrandingBrand(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.GetBrandingBrand``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetBrandingBrand`: GetBrandingBrandResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.GetBrandingBrand`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetBrandingBrandRequest struct via the builder pattern


### Return type

**GetBrandingBrandResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetBrandingBrandTerm

> GetBrandingBrandTermResponse GetBrandingBrandTerm(ctx).Execute()

Your partner terms (fee, drops per month, units per drop, self-publish, pre-bids, promotion tier), this month's drop usage and the terms history.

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
    resp, r, err := apiClient.BrandingApi.GetBrandingBrandTerm(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.GetBrandingBrandTerm``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetBrandingBrandTerm`: GetBrandingBrandTermResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.GetBrandingBrandTerm`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetBrandingBrandTermRequest struct via the builder pattern


### Return type

**GetBrandingBrandTermResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetBrandingBusinessVerification

> GetBrandingBusinessVerificationResponse GetBrandingBusinessVerification(ctx).Execute()

Whether your Stripe account is a verified business (company, EIN/tax id verified, payouts on), with reasons and the page to fix it.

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
    resp, r, err := apiClient.BrandingApi.GetBrandingBusinessVerification(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.GetBrandingBusinessVerification``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetBrandingBusinessVerification`: GetBrandingBusinessVerificationResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.GetBrandingBusinessVerification`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetBrandingBusinessVerificationRequest struct via the builder pattern


### Return type

**GetBrandingBusinessVerificationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetBrandingDrop

> GetBrandingDropResponse GetBrandingDrop(ctx, id).Execute()

One of your drops.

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
    resp, r, err := apiClient.BrandingApi.GetBrandingDrop(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.GetBrandingDrop``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetBrandingDrop`: GetBrandingDropResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.GetBrandingDrop`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBrandingDropRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetBrandingDropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetBrandingEvent

> GetBrandingEventResponse GetBrandingEvent(ctx).Scope(scope).Execute()

Your events: upcoming grouped by date (today, this_week, later), or past.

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
    scope := "scope_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.GetBrandingEvent(context.Background()).Scope(scope).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.GetBrandingEvent``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetBrandingEvent`: GetBrandingEventResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.GetBrandingEvent`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetBrandingEventRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **string** |  | 

### Return type

**GetBrandingEventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetBrandingSetting

> GetBrandingSettingResponse GetBrandingSetting(ctx).Execute()

The store’s Branding defaults new drops start from: timezone, notifyFollowers, botQueue, botCaptcha, cartHoldMinutes, leftovers.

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
    resp, r, err := apiClient.BrandingApi.GetBrandingSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.GetBrandingSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetBrandingSetting`: GetBrandingSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.GetBrandingSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetBrandingSettingRequest struct via the builder pattern


### Return type

**GetBrandingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListBrandingBrandSellerSearch

> ListBrandingBrandSellerSearchResponse ListBrandingBrandSellerSearch(ctx).Q(q).Execute()

Find a store to authorise by its name or slug (?q=, at least 2 characters).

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
    q := "q_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.ListBrandingBrandSellerSearch(context.Background()).Q(q).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.ListBrandingBrandSellerSearch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListBrandingBrandSellerSearch`: ListBrandingBrandSellerSearchResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.ListBrandingBrandSellerSearch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListBrandingBrandSellerSearchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 

### Return type

**ListBrandingBrandSellerSearchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListBrandingBrandSellers

> ListBrandingBrandSellersResponse ListBrandingBrandSellers(ctx).Execute()

Your authorised sellers (approved brand partners), each with its store name and status.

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
    resp, r, err := apiClient.BrandingApi.ListBrandingBrandSellers(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.ListBrandingBrandSellers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListBrandingBrandSellers`: ListBrandingBrandSellersResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.ListBrandingBrandSellers`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListBrandingBrandSellersRequest struct via the builder pattern


### Return type

**ListBrandingBrandSellersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListBrandingDropBuyers

> ListBrandingDropBuyersResponse ListBrandingDropBuyers(ctx, id).Execute()

A drop's buyers: public username, units claimed, order id and when, oldest first.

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
    resp, r, err := apiClient.BrandingApi.ListBrandingDropBuyers(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.ListBrandingDropBuyers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListBrandingDropBuyers`: ListBrandingDropBuyersResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.ListBrandingDropBuyers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListBrandingDropBuyersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListBrandingDropBuyersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListBrandingDropVaultFulfilment

> ListLiveStreamVaultFulfilmentResponse ListBrandingDropVaultFulfilment(ctx, id).Execute()

A vault-held drop's sales the Crossly vault ships, oldest first: each order, whether the vault is shipping it (vault_ships), waits for its ship fee (awaiting_payment) or shipped it, with the tracking.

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
    resp, r, err := apiClient.BrandingApi.ListBrandingDropVaultFulfilment(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.ListBrandingDropVaultFulfilment``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListBrandingDropVaultFulfilment`: ListLiveStreamVaultFulfilmentResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.ListBrandingDropVaultFulfilment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListBrandingDropVaultFulfilmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListLiveStreamVaultFulfilmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListBrandingDrops

> ListBrandingDropsResponse ListBrandingDrops(ctx).Scope(scope).Limit(limit).Cursor(cursor).Execute()

Your drops, newest first, with config, waves, counts (entries, holding, sold, buyers) and phase. ?scope=upcoming|live|past|drafts|all.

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
    scope := "scope_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)
    cursor := "cursor_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.ListBrandingDrops(context.Background()).Scope(scope).Limit(limit).Cursor(cursor).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.ListBrandingDrops``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListBrandingDrops`: ListBrandingDropsResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.ListBrandingDrops`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListBrandingDropsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **string** |  | 
 **limit** | **float32** |  | 
 **cursor** | **string** |  | 

### Return type

**ListBrandingDropsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateBrandingBrand

> GetBrandingBrandResponse UpdateBrandingBrand(ctx).Execute()

Edit your brand profile: logoUrl, bannerUrl, story, links.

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
    resp, r, err := apiClient.BrandingApi.UpdateBrandingBrand(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.UpdateBrandingBrand``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateBrandingBrand`: GetBrandingBrandResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.UpdateBrandingBrand`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateBrandingBrandRequest struct via the builder pattern


### Return type

**GetBrandingBrandResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateBrandingBrandSeller

> UpdateBrandingBrandSellerResponse UpdateBrandingBrandSeller(ctx).UpdateBrandingBrandSellerRequest(updateBrandingBrandSellerRequest).Execute()

Authorise a seller to sell your brand, or revoke them: { sellerUserId, status: active|revoked, note? }.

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
    updateBrandingBrandSellerRequest := *openapiclient.NewUpdateBrandingBrandSellerRequest("SellerUserId_example", "Status_example") // UpdateBrandingBrandSellerRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.UpdateBrandingBrandSeller(context.Background()).UpdateBrandingBrandSellerRequest(updateBrandingBrandSellerRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.UpdateBrandingBrandSeller``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateBrandingBrandSeller`: UpdateBrandingBrandSellerResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.UpdateBrandingBrandSeller`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateBrandingBrandSellerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateBrandingBrandSellerRequest** | **UpdateBrandingBrandSellerRequest** |  | 

### Return type

**UpdateBrandingBrandSellerResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateBrandingDrop

> CreateBrandingDropResponse UpdateBrandingDrop(ctx, id).UpdateBrandingDropRequest(updateBrandingDropRequest).Execute()

Edit a drop that is not live yet. A published drop refuses rule problems (400 drop_config_problems).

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
    updateBrandingDropRequest := *openapiclient.NewUpdateBrandingDropRequest() // UpdateBrandingDropRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.UpdateBrandingDrop(context.Background(), id).UpdateBrandingDropRequest(updateBrandingDropRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.UpdateBrandingDrop``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateBrandingDrop`: CreateBrandingDropResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.UpdateBrandingDrop`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateBrandingDropRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateBrandingDropRequest** | **UpdateBrandingDropRequest** |  | 

### Return type

**CreateBrandingDropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateBrandingEventSetting

> UpdateBrandingEventSettingResponse UpdateBrandingEventSetting(ctx, id).UpdateBrandingEventSettingRequest(updateBrandingEventSettingRequest).Execute()

Save an event's full settings (where, access, reminders, check-in, recording, linked drops) and ticket tiers.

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
    updateBrandingEventSettingRequest := *openapiclient.NewUpdateBrandingEventSettingRequest(map[string]interface{}{"key": interface{}(123)}) // UpdateBrandingEventSettingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.UpdateBrandingEventSetting(context.Background(), id).UpdateBrandingEventSettingRequest(updateBrandingEventSettingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.UpdateBrandingEventSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateBrandingEventSetting`: UpdateBrandingEventSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.UpdateBrandingEventSetting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateBrandingEventSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateBrandingEventSettingRequest** | **UpdateBrandingEventSettingRequest** |  | 

### Return type

**UpdateBrandingEventSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateBrandingSetting

> GetBrandingSettingResponse UpdateBrandingSetting(ctx).UpdateBrandingSettingRequest(updateBrandingSettingRequest).Execute()

Change the store’s Branding defaults (any subset of the fields).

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
    updateBrandingSettingRequest := *openapiclient.NewUpdateBrandingSettingRequest() // UpdateBrandingSettingRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.BrandingApi.UpdateBrandingSetting(context.Background()).UpdateBrandingSettingRequest(updateBrandingSettingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `BrandingApi.UpdateBrandingSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateBrandingSetting`: GetBrandingSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `BrandingApi.UpdateBrandingSetting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateBrandingSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateBrandingSettingRequest** | **UpdateBrandingSettingRequest** |  | 

### Return type

**GetBrandingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

