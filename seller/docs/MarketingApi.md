# \MarketingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateMarketingCampaign**](MarketingApi.md#CreateMarketingCampaign) | **Post** /v1/marketing/campaigns | Create a draft campaign: &#x60;{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }&#x60;. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.
[**CreateMarketingCampaignCancel**](MarketingApi.md#CreateMarketingCampaignCancel) | **Post** /v1/marketing/campaigns/{id}/cancel | Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).
[**CreateMarketingCampaignPreview**](MarketingApi.md#CreateMarketingCampaignPreview) | **Post** /v1/marketing/campaigns/preview | Preview unsaved campaign content (&#x60;{ edits }&#x60;: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.
[**CreateMarketingCampaignPreviewById**](MarketingApi.md#CreateMarketingCampaignPreviewById) | **Post** /v1/marketing/campaigns/{id}/preview | Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). &#x60;{ edits? }&#x60; previews unsaved changes.
[**CreateMarketingCampaignSend**](MarketingApi.md#CreateMarketingCampaignSend) | **Post** /v1/marketing/campaigns/{id}/send | Send a draft now or schedule it: &#x60;{ scheduledAt? }&#x60; (ISO time, at most 60 days ahead; omitted &#x3D; now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.
[**CreateMarketingCampaignTest**](MarketingApi.md#CreateMarketingCampaignTest) | **Post** /v1/marketing/campaigns/{id}/test | Send the campaign to one address (&#x60;{ email }&#x60;), subject marked [Test], from the store’s own sender.
[**CreateMarketingSegment**](MarketingApi.md#CreateMarketingSegment) | **Post** /v1/marketing/segments | Create a segment: &#x60;{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }&#x60;. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.
[**CreateMarketingSegmentMember**](MarketingApi.md#CreateMarketingSegmentMember) | **Post** /v1/marketing/segments/{id}/members | Add customers to a segment by hand: &#x60;{ handles?: string[], emails?: string[] }&#x60; (≤ 500 each). They are members whatever the conditions say.
[**CreateMarketingSegmentPreview**](MarketingApi.md#CreateMarketingSegmentPreview) | **Post** /v1/marketing/segments/preview | Count who a rule set would hold, without saving it: &#x60;{ count, subscribedCount, sample, truncated }&#x60;.
[**CreateMarketingSubscriber**](MarketingApi.md#CreateMarketingSubscriber) | **Post** /v1/marketing/subscribers | Add one address to the store’s list: &#x60;{ email, name?, tags?, attested: true }&#x60;. &#x60;attested&#x60; confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.
[**CreateMarketingSubscriberImport**](MarketingApi.md#CreateMarketingSubscriberImport) | **Post** /v1/marketing/subscribers/import | Import up to 5,000 addresses: &#x60;{ rows: [{ email, name?, tags? }], tags?, attested: true }&#x60;. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).
[**CreateMarketingSubscriberUnsubscribe**](MarketingApi.md#CreateMarketingSubscriberUnsubscribe) | **Post** /v1/marketing/subscribers/{id}/unsubscribe | Take a subscriber off the store’s list. Only the person can join again, from the store’s site.
[**DeleteMarketingCampaign**](MarketingApi.md#DeleteMarketingCampaign) | **Delete** /v1/marketing/campaigns/{id} | Delete a draft or canceled campaign. A sent campaign keeps its results.
[**DeleteMarketingSegment**](MarketingApi.md#DeleteMarketingSegment) | **Delete** /v1/marketing/segments/{id} | Delete a segment. A discount code kept to it stops applying until another segment is picked.
[**GetMarketingCampaign**](MarketingApi.md#GetMarketingCampaign) | **Get** /v1/marketing/campaigns/{id} | One campaign: its content, audience, status and counts.
[**GetMarketingSegment**](MarketingApi.md#GetMarketingSegment) | **Get** /v1/marketing/segments/{id} | One segment.
[**ListMarketingCampaignSends**](MarketingApi.md#ListMarketingCampaignSends) | **Get** /v1/marketing/campaigns/{id}/sends | The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. &#x60;?status&amp;page&amp;pageSize&#x60; (≤ 200).
[**ListMarketingCampaigns**](MarketingApi.md#ListMarketingCampaigns) | **Get** /v1/marketing/campaigns | The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: &#x60;q&#x60; (name), &#x60;status&#x60;, &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**ListMarketingFlows**](MarketingApi.md#ListMarketingFlows) | **Get** /v1/marketing/flows | The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.
[**ListMarketingSegments**](MarketingApi.md#ListMarketingSegments) | **Get** /v1/marketing/segments | The store’s segments, newest first, each with its rules and last member count.
[**ListMarketingSubscribers**](MarketingApi.md#ListMarketingSubscribers) | **Get** /v1/marketing/subscribers | The store’s email list, newest first. Filters: &#x60;q&#x60; (email or name), &#x60;source&#x60;, &#x60;status&#x60; (subscribed | unsubscribed | all; default subscribed), &#x60;tag&#x60;, &#x60;sort&#x60; (newest | oldest | email), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**UpdateMarketingCampaign**](MarketingApi.md#UpdateMarketingCampaign) | **Put** /v1/marketing/campaigns/{id} | Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.
[**UpdateMarketingFlow**](MarketingApi.md#UpdateMarketingFlow) | **Put** /v1/marketing/flows/{kind} | Change a flow: &#x60;{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }&#x60;. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.
[**UpdateMarketingSegment**](MarketingApi.md#UpdateMarketingSegment) | **Put** /v1/marketing/segments/{id} | Rename a segment or replace its rules: &#x60;{ name?, rules? }&#x60;. The member count is refreshed.
[**UpdateMarketingSubscriberTag**](MarketingApi.md#UpdateMarketingSubscriberTag) | **Put** /v1/marketing/subscribers/{id}/tags | Replace a subscriber’s tags: &#x60;{ tags: string[] }&#x60; (≤ 20).



## CreateMarketingCampaign

> MarketingCampaignResponse CreateMarketingCampaign(ctx).Execute()

Create a draft campaign: `{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }`. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingCampaign(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingCampaign`: MarketingCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingCampaign`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingCampaignRequest struct via the builder pattern


### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingCampaignCancel

> MarketingCampaignResponse CreateMarketingCampaignCancel(ctx, id).Execute()

Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingCampaignCancel(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingCampaignCancel``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingCampaignCancel`: MarketingCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingCampaignCancel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingCampaignCancelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingCampaignPreview

> CreateMarketingCampaignPreviewResponse CreateMarketingCampaignPreview(ctx).CreateMarketingCampaignPreviewRequest(createMarketingCampaignPreviewRequest).Execute()

Preview unsaved campaign content (`{ edits }`: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.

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
    createMarketingCampaignPreviewRequest := *openapiclient.NewCreateMarketingCampaignPreviewRequest() // CreateMarketingCampaignPreviewRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.MarketingApi.CreateMarketingCampaignPreview(context.Background()).CreateMarketingCampaignPreviewRequest(createMarketingCampaignPreviewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingCampaignPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingCampaignPreview`: CreateMarketingCampaignPreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingCampaignPreview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingCampaignPreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMarketingCampaignPreviewRequest** | **CreateMarketingCampaignPreviewRequest** |  | 

### Return type

**CreateMarketingCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingCampaignPreviewById

> CreateMarketingCampaignPreviewResponse CreateMarketingCampaignPreviewById(ctx, id).CreateMarketingCampaignPreviewRequest(createMarketingCampaignPreviewRequest).Execute()

Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). `{ edits? }` previews unsaved changes.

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
    createMarketingCampaignPreviewRequest := *openapiclient.NewCreateMarketingCampaignPreviewRequest() // CreateMarketingCampaignPreviewRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.MarketingApi.CreateMarketingCampaignPreviewById(context.Background(), id).CreateMarketingCampaignPreviewRequest(createMarketingCampaignPreviewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingCampaignPreviewById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingCampaignPreviewById`: CreateMarketingCampaignPreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingCampaignPreviewById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingCampaignPreviewByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createMarketingCampaignPreviewRequest** | **CreateMarketingCampaignPreviewRequest** |  | 

### Return type

**CreateMarketingCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingCampaignSend

> MarketingCampaignResponse CreateMarketingCampaignSend(ctx, id).Execute()

Send a draft now or schedule it: `{ scheduledAt? }` (ISO time, at most 60 days ahead; omitted = now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingCampaignSend(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingCampaignSend``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingCampaignSend`: MarketingCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingCampaignSend`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingCampaignSendRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingCampaignTest

> CreateMarketingCampaignTestResponse CreateMarketingCampaignTest(ctx, id).Execute()

Send the campaign to one address (`{ email }`), subject marked [Test], from the store’s own sender.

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingCampaignTest(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingCampaignTest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingCampaignTest`: CreateMarketingCampaignTestResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingCampaignTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingCampaignTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateMarketingCampaignTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingSegment

> MarketingSegmentResponse CreateMarketingSegment(ctx).Execute()

Create a segment: `{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }`. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingSegment(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingSegment``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingSegment`: MarketingSegmentResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingSegment`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingSegmentRequest struct via the builder pattern


### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingSegmentMember

> MarketingSegmentResponse CreateMarketingSegmentMember(ctx, id).Execute()

Add customers to a segment by hand: `{ handles?: string[], emails?: string[] }` (≤ 500 each). They are members whatever the conditions say.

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingSegmentMember(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingSegmentMember``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingSegmentMember`: MarketingSegmentResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingSegmentMember`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingSegmentMemberRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingSegmentPreview

> CreateMarketingSegmentPreviewResponse CreateMarketingSegmentPreview(ctx).Execute()

Count who a rule set would hold, without saving it: `{ count, subscribedCount, sample, truncated }`.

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingSegmentPreview(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingSegmentPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingSegmentPreview`: CreateMarketingSegmentPreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingSegmentPreview`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingSegmentPreviewRequest struct via the builder pattern


### Return type

**CreateMarketingSegmentPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingSubscriber

> MarketingSubscriberResponse CreateMarketingSubscriber(ctx).Execute()

Add one address to the store’s list: `{ email, name?, tags?, attested: true }`. `attested` confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingSubscriber(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingSubscriber``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingSubscriber`: MarketingSubscriberResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingSubscriber`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingSubscriberRequest struct via the builder pattern


### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingSubscriberImport

> CreateMarketingSubscriberImportResponse CreateMarketingSubscriberImport(ctx).Execute()

Import up to 5,000 addresses: `{ rows: [{ email, name?, tags? }], tags?, attested: true }`. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingSubscriberImport(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingSubscriberImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingSubscriberImport`: CreateMarketingSubscriberImportResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingSubscriberImport`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingSubscriberImportRequest struct via the builder pattern


### Return type

**CreateMarketingSubscriberImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketingSubscriberUnsubscribe

> MarketingSubscriberResponse CreateMarketingSubscriberUnsubscribe(ctx, id).Execute()

Take a subscriber off the store’s list. Only the person can join again, from the store’s site.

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
    resp, r, err := apiClient.MarketingApi.CreateMarketingSubscriberUnsubscribe(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.CreateMarketingSubscriberUnsubscribe``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketingSubscriberUnsubscribe`: MarketingSubscriberResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.CreateMarketingSubscriberUnsubscribe`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketingSubscriberUnsubscribeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteMarketingCampaign

> DeleteMarketingCampaign(ctx, id).Execute()

Delete a draft or canceled campaign. A sent campaign keeps its results.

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
    resp, r, err := apiClient.MarketingApi.DeleteMarketingCampaign(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.DeleteMarketingCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMarketingCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteMarketingSegment

> DeleteMarketingSegment(ctx, id).Execute()

Delete a segment. A discount code kept to it stops applying until another segment is picked.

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
    resp, r, err := apiClient.MarketingApi.DeleteMarketingSegment(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.DeleteMarketingSegment``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMarketingSegmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMarketingCampaign

> MarketingCampaignResponse GetMarketingCampaign(ctx, id).Execute()

One campaign: its content, audience, status and counts.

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
    resp, r, err := apiClient.MarketingApi.GetMarketingCampaign(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.GetMarketingCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMarketingCampaign`: MarketingCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.GetMarketingCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMarketingCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMarketingSegment

> MarketingSegmentResponse GetMarketingSegment(ctx, id).Execute()

One segment.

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
    resp, r, err := apiClient.MarketingApi.GetMarketingSegment(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.GetMarketingSegment``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMarketingSegment`: MarketingSegmentResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.GetMarketingSegment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMarketingSegmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketingCampaignSends

> ListMarketingCampaignSendsResponse ListMarketingCampaignSends(ctx, id).Execute()

The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. `?status&page&pageSize` (≤ 200).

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
    resp, r, err := apiClient.MarketingApi.ListMarketingCampaignSends(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.ListMarketingCampaignSends``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketingCampaignSends`: ListMarketingCampaignSendsResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.ListMarketingCampaignSends`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMarketingCampaignSendsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListMarketingCampaignSendsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketingCampaigns

> ListMarketingCampaignsResponse ListMarketingCampaigns(ctx).Execute()

The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: `q` (name), `status`, `page`, `pageSize` (≤ 100).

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
    resp, r, err := apiClient.MarketingApi.ListMarketingCampaigns(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.ListMarketingCampaigns``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketingCampaigns`: ListMarketingCampaignsResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.ListMarketingCampaigns`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListMarketingCampaignsRequest struct via the builder pattern


### Return type

**ListMarketingCampaignsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketingFlows

> ListMarketingFlowsResponse ListMarketingFlows(ctx).Execute()

The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.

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
    resp, r, err := apiClient.MarketingApi.ListMarketingFlows(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.ListMarketingFlows``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketingFlows`: ListMarketingFlowsResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.ListMarketingFlows`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListMarketingFlowsRequest struct via the builder pattern


### Return type

**ListMarketingFlowsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketingSegments

> ListMarketingSegmentsResponse ListMarketingSegments(ctx).Execute()

The store’s segments, newest first, each with its rules and last member count.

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
    resp, r, err := apiClient.MarketingApi.ListMarketingSegments(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.ListMarketingSegments``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketingSegments`: ListMarketingSegmentsResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.ListMarketingSegments`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListMarketingSegmentsRequest struct via the builder pattern


### Return type

**ListMarketingSegmentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketingSubscribers

> ListMarketingSubscribersResponse ListMarketingSubscribers(ctx).Execute()

The store’s email list, newest first. Filters: `q` (email or name), `source`, `status` (subscribed | unsubscribed | all; default subscribed), `tag`, `sort` (newest | oldest | email), `page`, `pageSize` (≤ 100).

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
    resp, r, err := apiClient.MarketingApi.ListMarketingSubscribers(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.ListMarketingSubscribers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketingSubscribers`: ListMarketingSubscribersResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.ListMarketingSubscribers`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListMarketingSubscribersRequest struct via the builder pattern


### Return type

**ListMarketingSubscribersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateMarketingCampaign

> MarketingCampaignResponse UpdateMarketingCampaign(ctx, id).Execute()

Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.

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
    resp, r, err := apiClient.MarketingApi.UpdateMarketingCampaign(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.UpdateMarketingCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateMarketingCampaign`: MarketingCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.UpdateMarketingCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMarketingCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateMarketingFlow

> UpdateMarketingFlowResponse UpdateMarketingFlow(ctx, kind).Execute()

Change a flow: `{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }`. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.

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
    kind := "kind_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.MarketingApi.UpdateMarketingFlow(context.Background(), kind).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.UpdateMarketingFlow``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateMarketingFlow`: UpdateMarketingFlowResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.UpdateMarketingFlow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**kind** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMarketingFlowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdateMarketingFlowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateMarketingSegment

> MarketingSegmentResponse UpdateMarketingSegment(ctx, id).Execute()

Rename a segment or replace its rules: `{ name?, rules? }`. The member count is refreshed.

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
    resp, r, err := apiClient.MarketingApi.UpdateMarketingSegment(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.UpdateMarketingSegment``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateMarketingSegment`: MarketingSegmentResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.UpdateMarketingSegment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMarketingSegmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingSegmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateMarketingSubscriberTag

> MarketingSubscriberResponse UpdateMarketingSubscriberTag(ctx, id).Execute()

Replace a subscriber’s tags: `{ tags: string[] }` (≤ 20).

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
    resp, r, err := apiClient.MarketingApi.UpdateMarketingSubscriberTag(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `MarketingApi.UpdateMarketingSubscriberTag``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateMarketingSubscriberTag`: MarketingSubscriberResponse
    fmt.Fprintf(os.Stdout, "Response from `MarketingApi.UpdateMarketingSubscriberTag`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMarketingSubscriberTagRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketingSubscriberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

