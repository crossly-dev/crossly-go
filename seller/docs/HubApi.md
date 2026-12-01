# \HubApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateHubAgentChange**](HubApi.md#CreateHubAgentChange) | **Post** /v1/hub/agent-changes | Stage a Hub write for the seller to approve instead of running it: &#x60;tool&#x60; (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), &#x60;params&#x60; (path ids the tool needs), &#x60;fields&#x60; (the body its own /v1 route takes), &#x60;summary&#x60; (one line the seller reads) and &#x60;reason&#x60;. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.
[**CreateHubAgentChangeApply**](HubApi.md#CreateHubAgentChangeApply) | **Post** /v1/hub/agent-changes/{id}/apply | Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). &#x60;statusCode&#x60; and &#x60;response&#x60; are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.
[**CreateHubAgentChangeWithdraw**](HubApi.md#CreateHubAgentChangeWithdraw) | **Post** /v1/hub/agent-changes/{id}/withdraw | Withdraw an agent change nobody applied yet (pending or approved): it never runs.
[**GetHubAgentChange**](HubApi.md#GetHubAgentChange) | **Get** /v1/hub/agent-changes/{id} | One agent change: what it does, its status, the decision and, once applied, the route’s answer.
[**GetHubAgentGuardrail**](HubApi.md#GetHubAgentGuardrail) | **Get** /v1/hub/agent-guardrails | The store’s agent guardrails: &#x60;maxDiscountPct&#x60; (the biggest discount an agent may stage), &#x60;offerFloorPct&#x60; (no price under this % of list), &#x60;maxBatchItems&#x60; (most items one change touches), &#x60;expiryHours&#x60; (how long a change waits for a decision). The seller sets them in the app.
[**ListHubAgentChanges**](HubApi.md#ListHubAgentChanges) | **Get** /v1/hub/agent-changes | The store’s agent changes, newest first: &#x60;status&#x60; open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). This is the Hub’s attention queue for agents.



## CreateHubAgentChange

> HubAgentChangeResponse CreateHubAgentChange(ctx).CreateHubAgentChangeRequest(createHubAgentChangeRequest).Execute()

Stage a Hub write for the seller to approve instead of running it: `tool` (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), `params` (path ids the tool needs), `fields` (the body its own /v1 route takes), `summary` (one line the seller reads) and `reason`. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.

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
    createHubAgentChangeRequest := *openapiclient.NewCreateHubAgentChangeRequest("Tool_example", "Summary_example") // CreateHubAgentChangeRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.HubApi.CreateHubAgentChange(context.Background()).CreateHubAgentChangeRequest(createHubAgentChangeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `HubApi.CreateHubAgentChange``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateHubAgentChange`: HubAgentChangeResponse
    fmt.Fprintf(os.Stdout, "Response from `HubApi.CreateHubAgentChange`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateHubAgentChangeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createHubAgentChangeRequest** | **CreateHubAgentChangeRequest** |  | 

### Return type

**HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateHubAgentChangeApply

> CreateHubAgentChangeApplyResponse CreateHubAgentChangeApply(ctx, id).Execute()

Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). `statusCode` and `response` are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.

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
    resp, r, err := apiClient.HubApi.CreateHubAgentChangeApply(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `HubApi.CreateHubAgentChangeApply``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateHubAgentChangeApply`: CreateHubAgentChangeApplyResponse
    fmt.Fprintf(os.Stdout, "Response from `HubApi.CreateHubAgentChangeApply`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateHubAgentChangeApplyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateHubAgentChangeApplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateHubAgentChangeWithdraw

> HubAgentChangeResponse CreateHubAgentChangeWithdraw(ctx, id).Execute()

Withdraw an agent change nobody applied yet (pending or approved): it never runs.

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
    resp, r, err := apiClient.HubApi.CreateHubAgentChangeWithdraw(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `HubApi.CreateHubAgentChangeWithdraw``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateHubAgentChangeWithdraw`: HubAgentChangeResponse
    fmt.Fprintf(os.Stdout, "Response from `HubApi.CreateHubAgentChangeWithdraw`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateHubAgentChangeWithdrawRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetHubAgentChange

> HubAgentChangeResponse GetHubAgentChange(ctx, id).Execute()

One agent change: what it does, its status, the decision and, once applied, the route’s answer.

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
    resp, r, err := apiClient.HubApi.GetHubAgentChange(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `HubApi.GetHubAgentChange``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetHubAgentChange`: HubAgentChangeResponse
    fmt.Fprintf(os.Stdout, "Response from `HubApi.GetHubAgentChange`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetHubAgentChangeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetHubAgentGuardrail

> GetHubAgentGuardrailResponse GetHubAgentGuardrail(ctx).Execute()

The store’s agent guardrails: `maxDiscountPct` (the biggest discount an agent may stage), `offerFloorPct` (no price under this % of list), `maxBatchItems` (most items one change touches), `expiryHours` (how long a change waits for a decision). The seller sets them in the app.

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
    resp, r, err := apiClient.HubApi.GetHubAgentGuardrail(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `HubApi.GetHubAgentGuardrail``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetHubAgentGuardrail`: GetHubAgentGuardrailResponse
    fmt.Fprintf(os.Stdout, "Response from `HubApi.GetHubAgentGuardrail`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetHubAgentGuardrailRequest struct via the builder pattern


### Return type

**GetHubAgentGuardrailResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListHubAgentChanges

> ListHubAgentChangesResponse ListHubAgentChanges(ctx).Status(status).Page(page).PageSize(pageSize).Execute()

The store’s agent changes, newest first: `status` open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; `page`, `pageSize` (≤ 100). This is the Hub’s attention queue for agents.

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
    status := "status_example" // string | open = pending + approved (default), all, or one status. (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.HubApi.ListHubAgentChanges(context.Background()).Status(status).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `HubApi.ListHubAgentChanges``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListHubAgentChanges`: ListHubAgentChangesResponse
    fmt.Fprintf(os.Stdout, "Response from `HubApi.ListHubAgentChanges`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListHubAgentChangesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** | open &#x3D; pending + approved (default), all, or one status. | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListHubAgentChangesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

