# \DiscountsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAutomaticDiscount**](DiscountsApi.md#CreateAutomaticDiscount) | **Post** /v1/automatic-discounts | Create an automatic discount.
[**CreateAutomaticDiscountPreview**](DiscountsApi.md#CreateAutomaticDiscountPreview) | **Post** /v1/automatic-discounts/preview | Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.
[**CreateDiscountCode**](DiscountsApi.md#CreateDiscountCode) | **Post** /v1/discount-codes | Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.
[**CreateDiscountCodeGenerate**](DiscountsApi.md#CreateDiscountCodeGenerate) | **Post** /v1/discount-codes/{id}/generate | Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).
[**CreateDiscountCodePauseAll**](DiscountsApi.md#CreateDiscountCodePauseAll) | **Post** /v1/discount-codes/pause-all | Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.
[**CreateDiscountCodeStatus**](DiscountsApi.md#CreateDiscountCodeStatus) | **Post** /v1/discount-codes/{id}/status | Pause, resume (active) or archive a discount code.
[**CreateDiscountGiftCard**](DiscountsApi.md#CreateDiscountGiftCard) | **Post** /v1/discounts/gift-cards | Issue a store gift card (no payment): &#x60;{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }&#x60;. The code is emailed to the recipient and redeems to credit at the store.
[**CreateDiscountGiftCardResend**](DiscountsApi.md#CreateDiscountGiftCardResend) | **Post** /v1/discounts/gift-cards/{id}/resend | Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.
[**CreateDiscountGiftCardVoid**](DiscountsApi.md#CreateDiscountGiftCardVoid) | **Post** /v1/discounts/gift-cards/{id}/void | Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.
[**CreateDiscountHolder**](DiscountsApi.md#CreateDiscountHolder) | **Post** /v1/discounts/holders | Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).
[**CreateDiscountOfferRuleSendNow**](DiscountsApi.md#CreateDiscountOfferRuleSendNow) | **Post** /v1/discounts/offer-rules/send-now | Crossly shop: send a percent-off offer to the watchers of every watched live listing (or &#x60;listingIds&#x60;).
[**CreateDiscountSale**](DiscountsApi.md#CreateDiscountSale) | **Post** /v1/discounts/sales | Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.
[**CreateDiscountSaleEnd**](DiscountsApi.md#CreateDiscountSaleEnd) | **Post** /v1/discounts/sales/{id}/end | End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.
[**CreatePromoRule**](DiscountsApi.md#CreatePromoRule) | **Post** /v1/promo-rules | Create a store promo rule.
[**CreatePromoRulePreview**](DiscountsApi.md#CreatePromoRulePreview) | **Post** /v1/promo-rules/preview | Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.
[**CreatePromoRuleStatus**](DiscountsApi.md#CreatePromoRuleStatus) | **Post** /v1/promo-rules/{id}/status | Pause, resume or archive a store promo rule.
[**DeleteAutomaticDiscount**](DiscountsApi.md#DeleteAutomaticDiscount) | **Delete** /v1/automatic-discounts/{id} | Delete an automatic discount.
[**DeleteDiscountHolder**](DiscountsApi.md#DeleteDiscountHolder) | **Delete** /v1/discounts/holders/{id} | Delete a Collection holders deal. Returns &#x60;{ ok }&#x60;.
[**DeletePromoRule**](DiscountsApi.md#DeletePromoRule) | **Delete** /v1/promo-rules/{id} | Delete a store promo rule; carts stop getting it at once.
[**GetDiscountCode**](DiscountsApi.md#GetDiscountCode) | **Get** /v1/discount-codes/{id} | One discount code with its rules and usage.
[**GetDiscountCodeShare**](DiscountsApi.md#GetDiscountCodeShare) | **Get** /v1/discount-codes/{id}/share | The share link that pre-applies the code at checkout (the store page with ?code&#x3D;) and a QR code of it as a PNG data URL.
[**GetDiscountGiftCardSetting**](DiscountsApi.md#GetDiscountGiftCardSetting) | **Get** /v1/discounts/gift-cards/settings | The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null &#x3D; never).
[**GetDiscountHolder**](DiscountsApi.md#GetDiscountHolder) | **Get** /v1/discounts/holders/{id} | One Collection holders deal with its usage (uses, cents given).
[**GetDiscountOfferRule**](DiscountsApi.md#GetDiscountOfferRule) | **Get** /v1/discounts/offer-rules | Your \&quot;send offers to interested buyers\&quot; rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.
[**GetPromoRule**](DiscountsApi.md#GetPromoRule) | **Get** /v1/promo-rules/{id} | One store promo rule.
[**ListAutomaticDiscounts**](DiscountsApi.md#ListAutomaticDiscounts) | **Get** /v1/automatic-discounts | Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.
[**ListDiscountCodeRedemptions**](DiscountsApi.md#ListDiscountCodeRedemptions) | **Get** /v1/discount-codes/{id}/redemptions | A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.
[**ListDiscountCodes**](DiscountsApi.md#ListDiscountCodes) | **Get** /v1/discount-codes | Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.
[**ListDiscountGiftCards**](DiscountsApi.md#ListDiscountGiftCards) | **Get** /v1/discounts/gift-cards | The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with &#x60;meta.summary&#x60;: sold, issued, redeemed and the balance outstanding. Codes are never returned.
[**ListDiscountHolders**](DiscountsApi.md#ListDiscountHolders) | **Get** /v1/discounts/holders | The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.
[**ListDiscountOfferRuleActivity**](DiscountsApi.md#ListDiscountOfferRuleActivity) | **Get** /v1/discounts/offer-rules/activity | Run history of the offer-rule workflows (&#x60;page&#x60;, &#x60;pageSize&#x60;).
[**ListDiscountSales**](DiscountsApi.md#ListDiscountSales) | **Get** /v1/discounts/sales | Your timed sales, newest first: live, scheduled or ended (&#x60;status&#x60; filters), with the workflow that runs each.
[**ListPromoRules**](DiscountsApi.md#ListPromoRules) | **Get** /v1/promo-rules | Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.
[**UpdateAutomaticDiscount**](DiscountsApi.md#UpdateAutomaticDiscount) | **Put** /v1/automatic-discounts/{id} | Replace an automatic discount.
[**UpdateDiscountCode**](DiscountsApi.md#UpdateDiscountCode) | **Patch** /v1/discount-codes/{id} | Update a discount code. The code itself can be renamed only until it is first used.
[**UpdateDiscountGiftCardSetting**](DiscountsApi.md#UpdateDiscountGiftCardSetting) | **Put** /v1/discounts/gift-cards/settings | Patch the store’s gift card settings: &#x60;{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }&#x60;.
[**UpdateDiscountHolder**](DiscountsApi.md#UpdateDiscountHolder) | **Put** /v1/discounts/holders/{id} | Replace a Collection holders deal.
[**UpdateDiscountOfferRule**](DiscountsApi.md#UpdateDiscountOfferRule) | **Put** /v1/discounts/offer-rules | Save the offer rules.
[**UpdatePromoRule**](DiscountsApi.md#UpdatePromoRule) | **Put** /v1/promo-rules/{id} | Replace a store promo rule.



## CreateAutomaticDiscount

> CreateAutomaticDiscountResponse CreateAutomaticDiscount(ctx).CreateAutomaticDiscountRequest(createAutomaticDiscountRequest).Execute()

Create an automatic discount.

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
    createAutomaticDiscountRequest := *openapiclient.NewCreateAutomaticDiscountRequest("Name_example", "Kind_example", []openapiclient.MinQtyPercentBps{*openapiclient.NewMinQtyPercentBps(float32(123), float32(123))}) // CreateAutomaticDiscountRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreateAutomaticDiscount(context.Background()).CreateAutomaticDiscountRequest(createAutomaticDiscountRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateAutomaticDiscount``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomaticDiscount`: CreateAutomaticDiscountResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateAutomaticDiscount`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomaticDiscountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomaticDiscountRequest** | **CreateAutomaticDiscountRequest** |  | 

### Return type

**CreateAutomaticDiscountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomaticDiscountPreview

> CreateAutomaticDiscountPreviewResponse CreateAutomaticDiscountPreview(ctx).CreateAutomaticDiscountPreviewRequest(createAutomaticDiscountPreviewRequest).Execute()

Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.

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
    createAutomaticDiscountPreviewRequest := *openapiclient.NewCreateAutomaticDiscountPreviewRequest([]openapiclient.CreateAutomaticDiscountPreviewRequestCart{*openapiclient.NewCreateAutomaticDiscountPreviewRequestCart("PlatformListingId_example", float32(123))}) // CreateAutomaticDiscountPreviewRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreateAutomaticDiscountPreview(context.Background()).CreateAutomaticDiscountPreviewRequest(createAutomaticDiscountPreviewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateAutomaticDiscountPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomaticDiscountPreview`: CreateAutomaticDiscountPreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateAutomaticDiscountPreview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomaticDiscountPreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomaticDiscountPreviewRequest** | **CreateAutomaticDiscountPreviewRequest** |  | 

### Return type

**CreateAutomaticDiscountPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountCode

> DiscountCodeResponse CreateDiscountCode(ctx).CreateDiscountCodeRequest(createDiscountCodeRequest).Execute()

Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.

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
    createDiscountCodeRequest := *openapiclient.NewCreateDiscountCodeRequest("Code_example", "Kind_example") // CreateDiscountCodeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreateDiscountCode(context.Background()).CreateDiscountCodeRequest(createDiscountCodeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountCode``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountCode`: DiscountCodeResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountCode`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountCodeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createDiscountCodeRequest** | **CreateDiscountCodeRequest** |  | 

### Return type

**DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountCodeGenerate

> CreateDiscountCodeGenerateResponse CreateDiscountCodeGenerate(ctx, id).CreateDiscountCodeGenerateRequest(createDiscountCodeGenerateRequest).Execute()

Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).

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
    createDiscountCodeGenerateRequest := *openapiclient.NewCreateDiscountCodeGenerateRequest(float32(123)) // CreateDiscountCodeGenerateRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreateDiscountCodeGenerate(context.Background(), id).CreateDiscountCodeGenerateRequest(createDiscountCodeGenerateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountCodeGenerate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountCodeGenerate`: CreateDiscountCodeGenerateResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountCodeGenerate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountCodeGenerateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createDiscountCodeGenerateRequest** | **CreateDiscountCodeGenerateRequest** |  | 

### Return type

**CreateDiscountCodeGenerateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountCodePauseAll

> CreateDiscountCodePauseAllResponse CreateDiscountCodePauseAll(ctx).CreateDiscountCodePauseAllRequest(createDiscountCodePauseAllRequest).Execute()

Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.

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
    createDiscountCodePauseAllRequest := *openapiclient.NewCreateDiscountCodePauseAllRequest(false) // CreateDiscountCodePauseAllRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreateDiscountCodePauseAll(context.Background()).CreateDiscountCodePauseAllRequest(createDiscountCodePauseAllRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountCodePauseAll``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountCodePauseAll`: CreateDiscountCodePauseAllResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountCodePauseAll`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountCodePauseAllRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createDiscountCodePauseAllRequest** | **CreateDiscountCodePauseAllRequest** |  | 

### Return type

**CreateDiscountCodePauseAllResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountCodeStatus

> DiscountCodeResponse CreateDiscountCodeStatus(ctx, id).CreatePromoRuleStatusRequest(createPromoRuleStatusRequest).Execute()

Pause, resume (active) or archive a discount code.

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
    createPromoRuleStatusRequest := *openapiclient.NewCreatePromoRuleStatusRequest("Status_example") // CreatePromoRuleStatusRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreateDiscountCodeStatus(context.Background(), id).CreatePromoRuleStatusRequest(createPromoRuleStatusRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountCodeStatus``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountCodeStatus`: DiscountCodeResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountCodeStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountCodeStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createPromoRuleStatusRequest** | **CreatePromoRuleStatusRequest** |  | 

### Return type

**DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountGiftCard

> DiscountGiftCardResponse CreateDiscountGiftCard(ctx).Execute()

Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.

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
    resp, r, err := apiClient.DiscountsApi.CreateDiscountGiftCard(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountGiftCard``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountGiftCard`: DiscountGiftCardResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountGiftCard`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountGiftCardRequest struct via the builder pattern


### Return type

**DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountGiftCardResend

> DiscountGiftCardResponse CreateDiscountGiftCardResend(ctx, id).Execute()

Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.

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
    resp, r, err := apiClient.DiscountsApi.CreateDiscountGiftCardResend(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountGiftCardResend``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountGiftCardResend`: DiscountGiftCardResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountGiftCardResend`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountGiftCardResendRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountGiftCardVoid

> DiscountGiftCardResponse CreateDiscountGiftCardVoid(ctx, id).Execute()

Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.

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
    resp, r, err := apiClient.DiscountsApi.CreateDiscountGiftCardVoid(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountGiftCardVoid``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountGiftCardVoid`: DiscountGiftCardResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountGiftCardVoid`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountGiftCardVoidRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountHolder

> CreateDiscountHolderResponse CreateDiscountHolder(ctx).Execute()

Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).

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
    resp, r, err := apiClient.DiscountsApi.CreateDiscountHolder(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountHolder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountHolder`: CreateDiscountHolderResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountHolder`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountHolderRequest struct via the builder pattern


### Return type

**CreateDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountOfferRuleSendNow

> CreateDiscountOfferRuleSendNowResponse CreateDiscountOfferRuleSendNow(ctx).Execute()

Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).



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
    resp, r, err := apiClient.DiscountsApi.CreateDiscountOfferRuleSendNow(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountOfferRuleSendNow``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountOfferRuleSendNow`: CreateDiscountOfferRuleSendNowResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountOfferRuleSendNow`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountOfferRuleSendNowRequest struct via the builder pattern


### Return type

**CreateDiscountOfferRuleSendNowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountSale

> CreateDiscountSaleResponse CreateDiscountSale(ctx).Execute()

Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.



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
    resp, r, err := apiClient.DiscountsApi.CreateDiscountSale(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountSale``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountSale`: CreateDiscountSaleResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountSale`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountSaleRequest struct via the builder pattern


### Return type

**CreateDiscountSaleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDiscountSaleEnd

> CreateDiscountSaleEndResponse CreateDiscountSaleEnd(ctx, id).Execute()

End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.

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
    resp, r, err := apiClient.DiscountsApi.CreateDiscountSaleEnd(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreateDiscountSaleEnd``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDiscountSaleEnd`: CreateDiscountSaleEndResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreateDiscountSaleEnd`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateDiscountSaleEndRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateDiscountSaleEndResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePromoRule

> PromoRuleResponse CreatePromoRule(ctx).CreatePromoRuleRequest(createPromoRuleRequest).Execute()

Create a store promo rule.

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
    createPromoRuleRequest := *openapiclient.NewCreatePromoRuleRequest("Name_example", "Kind_example", *openapiclient.NewCreatePromoRuleRequestReward()) // CreatePromoRuleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreatePromoRule(context.Background()).CreatePromoRuleRequest(createPromoRuleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreatePromoRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePromoRule`: PromoRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreatePromoRule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePromoRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPromoRuleRequest** | **CreatePromoRuleRequest** |  | 

### Return type

**PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePromoRulePreview

> CreatePromoRulePreviewResponse CreatePromoRulePreview(ctx).CreatePromoRulePreviewRequest(createPromoRulePreviewRequest).Execute()

Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.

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
    createPromoRulePreviewRequest := *openapiclient.NewCreatePromoRulePreviewRequest([]openapiclient.CreateAutomaticDiscountPreviewRequestCart{*openapiclient.NewCreateAutomaticDiscountPreviewRequestCart("PlatformListingId_example", float32(123))}) // CreatePromoRulePreviewRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreatePromoRulePreview(context.Background()).CreatePromoRulePreviewRequest(createPromoRulePreviewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreatePromoRulePreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePromoRulePreview`: CreatePromoRulePreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreatePromoRulePreview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePromoRulePreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPromoRulePreviewRequest** | **CreatePromoRulePreviewRequest** |  | 

### Return type

**CreatePromoRulePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePromoRuleStatus

> PromoRuleResponse CreatePromoRuleStatus(ctx, id).CreatePromoRuleStatusRequest(createPromoRuleStatusRequest).Execute()

Pause, resume or archive a store promo rule.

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
    createPromoRuleStatusRequest := *openapiclient.NewCreatePromoRuleStatusRequest("Status_example") // CreatePromoRuleStatusRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.CreatePromoRuleStatus(context.Background(), id).CreatePromoRuleStatusRequest(createPromoRuleStatusRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.CreatePromoRuleStatus``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePromoRuleStatus`: PromoRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.CreatePromoRuleStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePromoRuleStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createPromoRuleStatusRequest** | **CreatePromoRuleStatusRequest** |  | 

### Return type

**PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteAutomaticDiscount

> DeleteLiveClipResponse DeleteAutomaticDiscount(ctx, id).Execute()

Delete an automatic discount.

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
    resp, r, err := apiClient.DiscountsApi.DeleteAutomaticDiscount(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.DeleteAutomaticDiscount``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteAutomaticDiscount`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.DeleteAutomaticDiscount`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAutomaticDiscountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteDiscountHolder

> OkResponse DeleteDiscountHolder(ctx, id).Execute()

Delete a Collection holders deal. Returns `{ ok }`.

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
    resp, r, err := apiClient.DiscountsApi.DeleteDiscountHolder(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.DeleteDiscountHolder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteDiscountHolder`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.DeleteDiscountHolder`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteDiscountHolderRequest struct via the builder pattern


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


## DeletePromoRule

> DeleteLiveClipResponse DeletePromoRule(ctx, id).Execute()

Delete a store promo rule; carts stop getting it at once.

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
    resp, r, err := apiClient.DiscountsApi.DeletePromoRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.DeletePromoRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeletePromoRule`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.DeletePromoRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeletePromoRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetDiscountCode

> GetDiscountCodeResponse GetDiscountCode(ctx, id).Execute()

One discount code with its rules and usage.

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
    resp, r, err := apiClient.DiscountsApi.GetDiscountCode(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.GetDiscountCode``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetDiscountCode`: GetDiscountCodeResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.GetDiscountCode`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDiscountCodeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetDiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetDiscountCodeShare

> GetDiscountCodeShareResponse GetDiscountCodeShare(ctx, id).Execute()

The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.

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
    resp, r, err := apiClient.DiscountsApi.GetDiscountCodeShare(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.GetDiscountCodeShare``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetDiscountCodeShare`: GetDiscountCodeShareResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.GetDiscountCodeShare`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDiscountCodeShareRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetDiscountCodeShareResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetDiscountGiftCardSetting

> GetDiscountGiftCardSettingResponse GetDiscountGiftCardSetting(ctx).Execute()

The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).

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
    resp, r, err := apiClient.DiscountsApi.GetDiscountGiftCardSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.GetDiscountGiftCardSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetDiscountGiftCardSetting`: GetDiscountGiftCardSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.GetDiscountGiftCardSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetDiscountGiftCardSettingRequest struct via the builder pattern


### Return type

**GetDiscountGiftCardSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetDiscountHolder

> GetDiscountHolderResponse GetDiscountHolder(ctx, id).Execute()

One Collection holders deal with its usage (uses, cents given).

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
    resp, r, err := apiClient.DiscountsApi.GetDiscountHolder(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.GetDiscountHolder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetDiscountHolder`: GetDiscountHolderResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.GetDiscountHolder`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDiscountHolderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetDiscountOfferRule

> GetDiscountOfferRuleResponse GetDiscountOfferRule(ctx).Execute()

Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.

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
    resp, r, err := apiClient.DiscountsApi.GetDiscountOfferRule(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.GetDiscountOfferRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetDiscountOfferRule`: GetDiscountOfferRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.GetDiscountOfferRule`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetDiscountOfferRuleRequest struct via the builder pattern


### Return type

**GetDiscountOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPromoRule

> PromoRuleResponse GetPromoRule(ctx, id).Execute()

One store promo rule.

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
    resp, r, err := apiClient.DiscountsApi.GetPromoRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.GetPromoRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPromoRule`: PromoRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.GetPromoRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPromoRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListAutomaticDiscounts

> ListAutomaticDiscountsResponse ListAutomaticDiscounts(ctx).Q(q).Status(status).Page(page).PageSize(pageSize).Execute()

Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.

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
    status := "status_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.ListAutomaticDiscounts(context.Background()).Q(q).Status(status).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.ListAutomaticDiscounts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListAutomaticDiscounts`: ListAutomaticDiscountsResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.ListAutomaticDiscounts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAutomaticDiscountsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **status** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListAutomaticDiscountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListDiscountCodeRedemptions

> ListDiscountCodeRedemptionsResponse ListDiscountCodeRedemptions(ctx, id).Limit(limit).Offset(offset).Execute()

A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.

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
    limit := float32(8.14) // float32 |  (optional)
    offset := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.ListDiscountCodeRedemptions(context.Background(), id).Limit(limit).Offset(offset).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.ListDiscountCodeRedemptions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListDiscountCodeRedemptions`: ListDiscountCodeRedemptionsResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.ListDiscountCodeRedemptions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListDiscountCodeRedemptionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **float32** |  | 
 **offset** | **float32** |  | 

### Return type

**ListDiscountCodeRedemptionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListDiscountCodes

> ListDiscountCodesResponse ListDiscountCodes(ctx).Q(q).Status(status).Page(page).PageSize(pageSize).Execute()

Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.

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
    status := "status_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.ListDiscountCodes(context.Background()).Q(q).Status(status).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.ListDiscountCodes``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListDiscountCodes`: ListDiscountCodesResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.ListDiscountCodes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListDiscountCodesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **status** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListDiscountCodesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListDiscountGiftCards

> ListDiscountGiftCardsResponse ListDiscountGiftCards(ctx).Execute()

The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.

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
    resp, r, err := apiClient.DiscountsApi.ListDiscountGiftCards(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.ListDiscountGiftCards``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListDiscountGiftCards`: ListDiscountGiftCardsResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.ListDiscountGiftCards`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListDiscountGiftCardsRequest struct via the builder pattern


### Return type

**ListDiscountGiftCardsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListDiscountHolders

> ListDiscountHoldersResponse ListDiscountHolders(ctx).Q(q).Status(status).Page(page).PageSize(pageSize).Execute()

The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.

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
    status := "status_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.ListDiscountHolders(context.Background()).Q(q).Status(status).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.ListDiscountHolders``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListDiscountHolders`: ListDiscountHoldersResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.ListDiscountHolders`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListDiscountHoldersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **status** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListDiscountHoldersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListDiscountOfferRuleActivity

> ListWorkflowRunsResponse ListDiscountOfferRuleActivity(ctx).Execute()

Run history of the offer-rule workflows (`page`, `pageSize`).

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
    resp, r, err := apiClient.DiscountsApi.ListDiscountOfferRuleActivity(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.ListDiscountOfferRuleActivity``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListDiscountOfferRuleActivity`: ListWorkflowRunsResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.ListDiscountOfferRuleActivity`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListDiscountOfferRuleActivityRequest struct via the builder pattern


### Return type

**ListWorkflowRunsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListDiscountSales

> ListDiscountSalesResponse ListDiscountSales(ctx).Status(status).Execute()

Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.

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
    status := "status_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.ListDiscountSales(context.Background()).Status(status).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.ListDiscountSales``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListDiscountSales`: ListDiscountSalesResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.ListDiscountSales`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListDiscountSalesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** |  | 

### Return type

**ListDiscountSalesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListPromoRules

> ListPromoRulesResponse ListPromoRules(ctx).Archived(archived).Execute()

Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.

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
    archived := true // bool |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.ListPromoRules(context.Background()).Archived(archived).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.ListPromoRules``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListPromoRules`: ListPromoRulesResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.ListPromoRules`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListPromoRulesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **archived** | **bool** |  | 

### Return type

**ListPromoRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAutomaticDiscount

> CreateAutomaticDiscountResponse UpdateAutomaticDiscount(ctx, id).CreateAutomaticDiscountRequest(createAutomaticDiscountRequest).Execute()

Replace an automatic discount.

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
    createAutomaticDiscountRequest := *openapiclient.NewCreateAutomaticDiscountRequest("Name_example", "Kind_example", []openapiclient.MinQtyPercentBps{*openapiclient.NewMinQtyPercentBps(float32(123), float32(123))}) // CreateAutomaticDiscountRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.UpdateAutomaticDiscount(context.Background(), id).CreateAutomaticDiscountRequest(createAutomaticDiscountRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.UpdateAutomaticDiscount``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAutomaticDiscount`: CreateAutomaticDiscountResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.UpdateAutomaticDiscount`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAutomaticDiscountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createAutomaticDiscountRequest** | **CreateAutomaticDiscountRequest** |  | 

### Return type

**CreateAutomaticDiscountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateDiscountCode

> DiscountCodeResponse UpdateDiscountCode(ctx, id).UpdateDiscountCodeRequest(updateDiscountCodeRequest).Execute()

Update a discount code. The code itself can be renamed only until it is first used.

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
    updateDiscountCodeRequest := *openapiclient.NewUpdateDiscountCodeRequest() // UpdateDiscountCodeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.UpdateDiscountCode(context.Background(), id).UpdateDiscountCodeRequest(updateDiscountCodeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.UpdateDiscountCode``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateDiscountCode`: DiscountCodeResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.UpdateDiscountCode`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateDiscountCodeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateDiscountCodeRequest** | **UpdateDiscountCodeRequest** |  | 

### Return type

**DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateDiscountGiftCardSetting

> GetDiscountGiftCardSettingResponse UpdateDiscountGiftCardSetting(ctx).Execute()

Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.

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
    resp, r, err := apiClient.DiscountsApi.UpdateDiscountGiftCardSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.UpdateDiscountGiftCardSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateDiscountGiftCardSetting`: GetDiscountGiftCardSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.UpdateDiscountGiftCardSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateDiscountGiftCardSettingRequest struct via the builder pattern


### Return type

**GetDiscountGiftCardSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateDiscountHolder

> CreateDiscountHolderResponse UpdateDiscountHolder(ctx, id).Execute()

Replace a Collection holders deal.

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
    resp, r, err := apiClient.DiscountsApi.UpdateDiscountHolder(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.UpdateDiscountHolder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateDiscountHolder`: CreateDiscountHolderResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.UpdateDiscountHolder`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateDiscountHolderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateDiscountOfferRule

> GetDiscountOfferRuleResponse UpdateDiscountOfferRule(ctx).Execute()

Save the offer rules.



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
    resp, r, err := apiClient.DiscountsApi.UpdateDiscountOfferRule(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.UpdateDiscountOfferRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateDiscountOfferRule`: GetDiscountOfferRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.UpdateDiscountOfferRule`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateDiscountOfferRuleRequest struct via the builder pattern


### Return type

**GetDiscountOfferRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePromoRule

> PromoRuleResponse UpdatePromoRule(ctx, id).CreatePromoRuleRequest(createPromoRuleRequest).Execute()

Replace a store promo rule.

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
    createPromoRuleRequest := *openapiclient.NewCreatePromoRuleRequest("Name_example", "Kind_example", *openapiclient.NewCreatePromoRuleRequestReward()) // CreatePromoRuleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.DiscountsApi.UpdatePromoRule(context.Background(), id).CreatePromoRuleRequest(createPromoRuleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `DiscountsApi.UpdatePromoRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePromoRule`: PromoRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `DiscountsApi.UpdatePromoRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePromoRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createPromoRuleRequest** | **CreatePromoRuleRequest** |  | 

### Return type

**PromoRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

