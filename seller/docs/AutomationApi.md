# \AutomationApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAutomationPause**](AutomationApi.md#CreateAutomationPause) | **Post** /v1/automation/pause | Pause every automation of the store.
[**CreateAutomationResume**](AutomationApi.md#CreateAutomationResume) | **Post** /v1/automation/resume | Resume the store&#39;s automations.
[**CreateAutomationRule**](AutomationApi.md#CreateAutomationRule) | **Post** /v1/automation/rules | Create an automation rule.
[**CreateAutomationRuleImport**](AutomationApi.md#CreateAutomationRuleImport) | **Post** /v1/automation/rules/import | Import one or more rules from recipe JSON (single or bundle).
[**CreateAutomationRuleRunNow**](AutomationApi.md#CreateAutomationRuleRunNow) | **Post** /v1/automation/rules/{id}/run-now | Fire an automation rule immediately.
[**CreateAutomationRuleToggle**](AutomationApi.md#CreateAutomationRuleToggle) | **Post** /v1/automation/rules/{id}/toggle | Flip an automation rule between active and inactive.
[**CreateAutomationRuleValidateRecipe**](AutomationApi.md#CreateAutomationRuleValidateRecipe) | **Post** /v1/automation/rules/validate-recipe | Dry-run validate one or more recipes against the live catalog.
[**CreateAutomationSharingSchedule**](AutomationApi.md#CreateAutomationSharingSchedule) | **Post** /v1/automation/sharing-schedules | Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 &#x3D; Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.
[**CreateAutomationSharingScheduleRun**](AutomationApi.md#CreateAutomationSharingScheduleRun) | **Post** /v1/automation/sharing-schedules/{id}/run | Share now: run one round of the schedule right away (the store&#39;s automation guardrails still apply).
[**CreateRepriceEventApprove**](AutomationApi.md#CreateRepriceEventApprove) | **Post** /v1/reprice-events/{id}/approve | Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.
[**CreateRepriceEventSkip**](AutomationApi.md#CreateRepriceEventSkip) | **Post** /v1/reprice-events/{id}/skip | Skip a pending reprice proposal; the price stays as it is.
[**CreateRepricingAssignment**](AutomationApi.md#CreateRepricingAssignment) | **Post** /v1/repricing/assignments | Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \&quot;ask\&quot; records each change for approval instead of applying it.
[**DeleteAutomationRule**](AutomationApi.md#DeleteAutomationRule) | **Delete** /v1/automation/rules/{id} | Delete an automation rule.
[**DeleteAutomationSharingSchedule**](AutomationApi.md#DeleteAutomationSharingSchedule) | **Delete** /v1/automation/sharing-schedules/{id} | Remove a sharing schedule. Its workflow is archived; its runs stay readable.
[**DeleteRepricingAssignment**](AutomationApi.md#DeleteRepricingAssignment) | **Delete** /v1/repricing/assignments/{id} | Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.
[**GetAutomationActivity**](AutomationApi.md#GetAutomationActivity) | **Get** /v1/automation/activity | What your sharing and engagement bots did, what runs next, and today&#39;s cap usage.
[**GetAutomationActivityOutcome**](AutomationApi.md#GetAutomationActivityOutcome) | **Get** /v1/automation/activity/outcomes | What sharing and relisting earned: likes, offers and sales in the 72 hours after.
[**GetAutomationCatalog**](AutomationApi.md#GetAutomationCatalog) | **Get** /v1/automation/catalog | Supported triggerType / actionType / conditionType values for automation rules.
[**GetAutomationGuardrail**](AutomationApi.md#GetAutomationGuardrail) | **Get** /v1/automation/guardrails | Get the store&#39;s automation guardrails.
[**GetAutomationGuardrailUsage**](AutomationApi.md#GetAutomationGuardrailUsage) | **Get** /v1/automation/guardrails/usage | Get today&#39;s automation usage against the daily limits.
[**GetAutomationRule**](AutomationApi.md#GetAutomationRule) | **Get** /v1/automation/rules/{id} | Get a single automation rule.
[**GetAutomationRuleExport**](AutomationApi.md#GetAutomationRuleExport) | **Get** /v1/automation/rules/export | Export the user&#39;s full rule library as a portable recipe bundle.
[**GetAutomationRuleExportById**](AutomationApi.md#GetAutomationRuleExportById) | **Get** /v1/automation/rules/{id}/export | Export a single automation rule as a portable recipe.
[**GetAutomationSharingSchedule**](AutomationApi.md#GetAutomationSharingSchedule) | **Get** /v1/automation/sharing-schedules/{id} | One sharing schedule.
[**GetRepricingStrategy**](AutomationApi.md#GetRepricingStrategy) | **Get** /v1/repricing/strategies | The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.
[**ListAutomationActivityEvents**](AutomationApi.md#ListAutomationActivityEvents) | **Get** /v1/automation/activity/events | The activity tracker: every share, relist, bump, offer and follow your automations made.
[**ListAutomationRules**](AutomationApi.md#ListAutomationRules) | **Get** /v1/automation/rules | List automation rules.
[**ListAutomationRuns**](AutomationApi.md#ListAutomationRuns) | **Get** /v1/automation/runs | Per-fire history for automation rules and workflow chain runs.
[**ListAutomationSharingScheduleOptions**](AutomationApi.md#ListAutomationSharingScheduleOptions) | **Get** /v1/automation/sharing-schedules/options | Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.
[**ListAutomationSharingSchedules**](AutomationApi.md#ListAutomationSharingSchedules) | **Get** /v1/automation/sharing-schedules | Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.
[**ListRepriceEvents**](AutomationApi.md#ListRepriceEvents) | **Get** /v1/reprice-events | Reprice decisions, newest first: applied, held at a floor, or pending approval (pending&#x3D;true for only those waiting).
[**ListRepricingAssignments**](AutomationApi.md#ListRepricingAssignments) | **Get** /v1/repricing/assignments | Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.
[**UpdateAutomationGuardrail**](AutomationApi.md#UpdateAutomationGuardrail) | **Put** /v1/automation/guardrails | Update the store&#39;s automation guardrails.
[**UpdateAutomationRule**](AutomationApi.md#UpdateAutomationRule) | **Put** /v1/automation/rules/{id} | Update an automation rule (full replace).
[**UpdateAutomationSharingSchedule**](AutomationApi.md#UpdateAutomationSharingSchedule) | **Patch** /v1/automation/sharing-schedules/{id} | Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.
[**UpdateRepricingAssignment**](AutomationApi.md#UpdateRepricingAssignment) | **Patch** /v1/repricing/assignments/{id} | Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.



## CreateAutomationPause

> AutomationResponse CreateAutomationPause(ctx).CreateAutomationPauseRequest(createAutomationPauseRequest).Execute()

Pause every automation of the store.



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
    createAutomationPauseRequest := *openapiclient.NewCreateAutomationPauseRequest() // CreateAutomationPauseRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.CreateAutomationPause(context.Background()).CreateAutomationPauseRequest(createAutomationPauseRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationPause``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationPause`: AutomationResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationPause`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationPauseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomationPauseRequest** | **CreateAutomationPauseRequest** |  | 

### Return type

**AutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomationResume

> AutomationResponse CreateAutomationResume(ctx).Execute()

Resume the store's automations.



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
    resp, r, err := apiClient.AutomationApi.CreateAutomationResume(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationResume``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationResume`: AutomationResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationResume`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationResumeRequest struct via the builder pattern


### Return type

**AutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomationRule

> ListAutomationRulesItem CreateAutomationRule(ctx).Execute()

Create an automation rule.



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
    resp, r, err := apiClient.AutomationApi.CreateAutomationRule(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationRule`: ListAutomationRulesItem
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationRule`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationRuleRequest struct via the builder pattern


### Return type

**ListAutomationRulesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomationRuleImport

> CreateAutomationRuleImportResponse CreateAutomationRuleImport(ctx).CreateAutomationRuleImportRequest(createAutomationRuleImportRequest).Activate(activate).Execute()

Import one or more rules from recipe JSON (single or bundle).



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
    createAutomationRuleImportRequest := *openapiclient.NewCreateAutomationRuleImportRequest(float32(123)) // CreateAutomationRuleImportRequest | 
    activate := true // bool |  (optional) (default to false)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.CreateAutomationRuleImport(context.Background()).CreateAutomationRuleImportRequest(createAutomationRuleImportRequest).Activate(activate).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationRuleImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationRuleImport`: CreateAutomationRuleImportResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationRuleImport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationRuleImportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomationRuleImportRequest** | **CreateAutomationRuleImportRequest** |  | 
 **activate** | **bool** |  | [default to false]

### Return type

**CreateAutomationRuleImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomationRuleRunNow

> CreateAutomationRuleRunNowResponse CreateAutomationRuleRunNow(ctx, id).Execute()

Fire an automation rule immediately.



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
    resp, r, err := apiClient.AutomationApi.CreateAutomationRuleRunNow(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationRuleRunNow``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationRuleRunNow`: CreateAutomationRuleRunNowResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationRuleRunNow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationRuleRunNowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateAutomationRuleRunNowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomationRuleToggle

> GetAutomationRuleResponse CreateAutomationRuleToggle(ctx, id).Execute()

Flip an automation rule between active and inactive.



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
    resp, r, err := apiClient.AutomationApi.CreateAutomationRuleToggle(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationRuleToggle``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationRuleToggle`: GetAutomationRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationRuleToggle`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationRuleToggleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomationRuleValidateRecipe

> CreateAutomationRuleValidateRecipeResponse CreateAutomationRuleValidateRecipe(ctx).CreateAutomationRuleValidateRecipeRequest(createAutomationRuleValidateRecipeRequest).Execute()

Dry-run validate one or more recipes against the live catalog.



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
    createAutomationRuleValidateRecipeRequest := *openapiclient.NewCreateAutomationRuleValidateRecipeRequest(float32(123)) // CreateAutomationRuleValidateRecipeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.CreateAutomationRuleValidateRecipe(context.Background()).CreateAutomationRuleValidateRecipeRequest(createAutomationRuleValidateRecipeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationRuleValidateRecipe``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationRuleValidateRecipe`: CreateAutomationRuleValidateRecipeResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationRuleValidateRecipe`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationRuleValidateRecipeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomationRuleValidateRecipeRequest** | **CreateAutomationRuleValidateRecipeRequest** |  | 

### Return type

**CreateAutomationRuleValidateRecipeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomationSharingSchedule

> AutomationSharingScheduleResponse CreateAutomationSharingSchedule(ctx).CreateAutomationSharingScheduleRequest(createAutomationSharingScheduleRequest).Execute()

Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 = Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.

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
    createAutomationSharingScheduleRequest := *openapiclient.NewCreateAutomationSharingScheduleRequest("Platform_example") // CreateAutomationSharingScheduleRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.CreateAutomationSharingSchedule(context.Background()).CreateAutomationSharingScheduleRequest(createAutomationSharingScheduleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationSharingSchedule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationSharingSchedule`: AutomationSharingScheduleResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationSharingSchedule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationSharingScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAutomationSharingScheduleRequest** | **CreateAutomationSharingScheduleRequest** |  | 

### Return type

**AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAutomationSharingScheduleRun

> CreateAutomationSharingScheduleRunResponse CreateAutomationSharingScheduleRun(ctx, id).Execute()

Share now: run one round of the schedule right away (the store's automation guardrails still apply).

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
    resp, r, err := apiClient.AutomationApi.CreateAutomationSharingScheduleRun(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateAutomationSharingScheduleRun``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAutomationSharingScheduleRun`: CreateAutomationSharingScheduleRunResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateAutomationSharingScheduleRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAutomationSharingScheduleRunRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateAutomationSharingScheduleRunResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateRepriceEventApprove

> CreateRepriceEventSkipResponse CreateRepriceEventApprove(ctx, id).Execute()

Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.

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
    resp, r, err := apiClient.AutomationApi.CreateRepriceEventApprove(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateRepriceEventApprove``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateRepriceEventApprove`: CreateRepriceEventSkipResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateRepriceEventApprove`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateRepriceEventApproveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateRepriceEventSkipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateRepriceEventSkip

> CreateRepriceEventSkipResponse CreateRepriceEventSkip(ctx, id).Execute()

Skip a pending reprice proposal; the price stays as it is.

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
    resp, r, err := apiClient.AutomationApi.CreateRepriceEventSkip(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateRepriceEventSkip``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateRepriceEventSkip`: CreateRepriceEventSkipResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateRepriceEventSkip`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateRepriceEventSkipRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateRepriceEventSkipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateRepricingAssignment

> CreateRepricingAssignmentResponse CreateRepricingAssignment(ctx).CreateRepricingAssignmentRequest(createRepricingAssignmentRequest).Execute()

Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \"ask\" records each change for approval instead of applying it.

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
    createRepricingAssignmentRequest := *openapiclient.NewCreateRepricingAssignmentRequest(*openapiclient.NewCreateRepricingAssignmentRequestScope("Kind_example"), "Strategy_example") // CreateRepricingAssignmentRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.CreateRepricingAssignment(context.Background()).CreateRepricingAssignmentRequest(createRepricingAssignmentRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.CreateRepricingAssignment``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateRepricingAssignment`: CreateRepricingAssignmentResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.CreateRepricingAssignment`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateRepricingAssignmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createRepricingAssignmentRequest** | **CreateRepricingAssignmentRequest** |  | 

### Return type

**CreateRepricingAssignmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteAutomationRule

> OkResponse DeleteAutomationRule(ctx, id).Execute()

Delete an automation rule.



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
    resp, r, err := apiClient.AutomationApi.DeleteAutomationRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.DeleteAutomationRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteAutomationRule`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.DeleteAutomationRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAutomationRuleRequest struct via the builder pattern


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


## DeleteAutomationSharingSchedule

> DeleteStoryResponse DeleteAutomationSharingSchedule(ctx, id).Execute()

Remove a sharing schedule. Its workflow is archived; its runs stay readable.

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
    resp, r, err := apiClient.AutomationApi.DeleteAutomationSharingSchedule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.DeleteAutomationSharingSchedule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteAutomationSharingSchedule`: DeleteStoryResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.DeleteAutomationSharingSchedule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAutomationSharingScheduleRequest struct via the builder pattern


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


## DeleteRepricingAssignment

> DeleteStoryResponse DeleteRepricingAssignment(ctx, id).Execute()

Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.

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
    resp, r, err := apiClient.AutomationApi.DeleteRepricingAssignment(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.DeleteRepricingAssignment``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteRepricingAssignment`: DeleteStoryResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.DeleteRepricingAssignment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteRepricingAssignmentRequest struct via the builder pattern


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


## GetAutomationActivity

> GetAutomationActivityResponse GetAutomationActivity(ctx).Range_(range_).Execute()

What your sharing and engagement bots did, what runs next, and today's cap usage.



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
    range_ := "range__example" // string | The window: last 24 hours, 7 days or 30 days. (optional) (default to "24h")

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.GetAutomationActivity(context.Background()).Range_(range_).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationActivity``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationActivity`: GetAutomationActivityResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationActivity`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationActivityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range_** | **string** | The window: last 24 hours, 7 days or 30 days. | [default to &quot;24h&quot;]

### Return type

**GetAutomationActivityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAutomationActivityOutcome

> GetAutomationActivityOutcomeResponse GetAutomationActivityOutcome(ctx).Range_(range_).Execute()

What sharing and relisting earned: likes, offers and sales in the 72 hours after.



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
    range_ := "range__example" // string | The window: last 24 hours, 7 days or 30 days. (optional) (default to "24h")

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.GetAutomationActivityOutcome(context.Background()).Range_(range_).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationActivityOutcome``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationActivityOutcome`: GetAutomationActivityOutcomeResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationActivityOutcome`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationActivityOutcomeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range_** | **string** | The window: last 24 hours, 7 days or 30 days. | [default to &quot;24h&quot;]

### Return type

**GetAutomationActivityOutcomeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAutomationCatalog

> GetAutomationCatalogResponse GetAutomationCatalog(ctx).Execute()

Supported triggerType / actionType / conditionType values for automation rules.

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
    resp, r, err := apiClient.AutomationApi.GetAutomationCatalog(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationCatalog``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationCatalog`: GetAutomationCatalogResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationCatalog`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationCatalogRequest struct via the builder pattern


### Return type

**GetAutomationCatalogResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAutomationGuardrail

> AutomationResponse GetAutomationGuardrail(ctx).Execute()

Get the store's automation guardrails.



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
    resp, r, err := apiClient.AutomationApi.GetAutomationGuardrail(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationGuardrail``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationGuardrail`: AutomationResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationGuardrail`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationGuardrailRequest struct via the builder pattern


### Return type

**AutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAutomationGuardrailUsage

> GetAutomationGuardrailUsageResponse GetAutomationGuardrailUsage(ctx).Execute()

Get today's automation usage against the daily limits.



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
    resp, r, err := apiClient.AutomationApi.GetAutomationGuardrailUsage(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationGuardrailUsage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationGuardrailUsage`: GetAutomationGuardrailUsageResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationGuardrailUsage`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationGuardrailUsageRequest struct via the builder pattern


### Return type

**GetAutomationGuardrailUsageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAutomationRule

> GetAutomationRuleResponse GetAutomationRule(ctx, id).Execute()

Get a single automation rule.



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
    resp, r, err := apiClient.AutomationApi.GetAutomationRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationRule`: GetAutomationRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAutomationRuleExport

> GetAutomationRuleExportResponse GetAutomationRuleExport(ctx).Execute()

Export the user's full rule library as a portable recipe bundle.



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
    resp, r, err := apiClient.AutomationApi.GetAutomationRuleExport(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationRuleExport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationRuleExport`: GetAutomationRuleExportResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationRuleExport`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationRuleExportRequest struct via the builder pattern


### Return type

**GetAutomationRuleExportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAutomationRuleExportById

> GetAutomationRuleExportByIdResponse GetAutomationRuleExportById(ctx, id).Execute()

Export a single automation rule as a portable recipe.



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
    resp, r, err := apiClient.AutomationApi.GetAutomationRuleExportById(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationRuleExportById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationRuleExportById`: GetAutomationRuleExportByIdResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationRuleExportById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationRuleExportByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetAutomationRuleExportByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAutomationSharingSchedule

> AutomationSharingScheduleResponse GetAutomationSharingSchedule(ctx, id).Execute()

One sharing schedule.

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
    resp, r, err := apiClient.AutomationApi.GetAutomationSharingSchedule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetAutomationSharingSchedule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAutomationSharingSchedule`: AutomationSharingScheduleResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetAutomationSharingSchedule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAutomationSharingScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetRepricingStrategy

> GetRepricingStrategyResponse GetRepricingStrategy(ctx).Execute()

The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.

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
    resp, r, err := apiClient.AutomationApi.GetRepricingStrategy(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.GetRepricingStrategy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRepricingStrategy`: GetRepricingStrategyResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.GetRepricingStrategy`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetRepricingStrategyRequest struct via the builder pattern


### Return type

**GetRepricingStrategyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListAutomationActivityEvents

> ListAutomationActivityEventsResponse ListAutomationActivityEvents(ctx).Range_(range_).View(view).Action(action).Platform(platform).Status(status).WorkflowId(workflowId).Page(page).Limit(limit).Execute()

The activity tracker: every share, relist, bump, offer and follow your automations made.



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
    range_ := "range__example" // string | The window: last 24 hours, 7 days or 30 days. (optional) (default to "24h")
    view := "view_example" // string | Only one family of actions. (optional)
    action := "action_example" // string |  (optional)
    platform := "platform_example" // string | A marketplace id, e.g. poshmark. (optional)
    status := "status_example" // string |  (optional)
    workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
    page := int32(56) // int32 |  (optional) (default to 1)
    limit := int32(56) // int32 |  (optional) (default to 25)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.ListAutomationActivityEvents(context.Background()).Range_(range_).View(view).Action(action).Platform(platform).Status(status).WorkflowId(workflowId).Page(page).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.ListAutomationActivityEvents``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListAutomationActivityEvents`: ListAutomationActivityEventsResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.ListAutomationActivityEvents`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAutomationActivityEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range_** | **string** | The window: last 24 hours, 7 days or 30 days. | [default to &quot;24h&quot;]
 **view** | **string** | Only one family of actions. | 
 **action** | **string** |  | 
 **platform** | **string** | A marketplace id, e.g. poshmark. | 
 **status** | **string** |  | 
 **workflowId** | **string** |  | 
 **page** | **int32** |  | [default to 1]
 **limit** | **int32** |  | [default to 25]

### Return type

**ListAutomationActivityEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListAutomationRules

> ListAutomationRulesResponse ListAutomationRules(ctx).Execute()

List automation rules.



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
    resp, r, err := apiClient.AutomationApi.ListAutomationRules(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.ListAutomationRules``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListAutomationRules`: ListAutomationRulesResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.ListAutomationRules`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListAutomationRulesRequest struct via the builder pattern


### Return type

**ListAutomationRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListAutomationRuns

> ListAutomationRunsResponse ListAutomationRuns(ctx).RuleId(ruleId).ChainId(chainId).Limit(limit).Execute()

Per-fire history for automation rules and workflow chain runs.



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
    ruleId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
    chainId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
    limit := int32(56) // int32 |  (optional) (default to 100)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.ListAutomationRuns(context.Background()).RuleId(ruleId).ChainId(chainId).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.ListAutomationRuns``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListAutomationRuns`: ListAutomationRunsResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.ListAutomationRuns`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListAutomationRunsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ruleId** | **string** |  | 
 **chainId** | **string** |  | 
 **limit** | **int32** |  | [default to 100]

### Return type

**ListAutomationRunsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListAutomationSharingScheduleOptions

> ListAutomationSharingScheduleOptionsResponse ListAutomationSharingScheduleOptions(ctx).Execute()

Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.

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
    resp, r, err := apiClient.AutomationApi.ListAutomationSharingScheduleOptions(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.ListAutomationSharingScheduleOptions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListAutomationSharingScheduleOptions`: ListAutomationSharingScheduleOptionsResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.ListAutomationSharingScheduleOptions`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListAutomationSharingScheduleOptionsRequest struct via the builder pattern


### Return type

**ListAutomationSharingScheduleOptionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListAutomationSharingSchedules

> ListAutomationSharingSchedulesResponse ListAutomationSharingSchedules(ctx).Execute()

Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.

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
    resp, r, err := apiClient.AutomationApi.ListAutomationSharingSchedules(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.ListAutomationSharingSchedules``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListAutomationSharingSchedules`: ListAutomationSharingSchedulesResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.ListAutomationSharingSchedules`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListAutomationSharingSchedulesRequest struct via the builder pattern


### Return type

**ListAutomationSharingSchedulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListRepriceEvents

> ListRepriceEventsResponse ListRepriceEvents(ctx).Pending(pending).ListingId(listingId).Limit(limit).Execute()

Reprice decisions, newest first: applied, held at a floor, or pending approval (pending=true for only those waiting).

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
    pending := "pending_example" // string |  (optional)
    listingId := "listingId_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.ListRepriceEvents(context.Background()).Pending(pending).ListingId(listingId).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.ListRepriceEvents``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListRepriceEvents`: ListRepriceEventsResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.ListRepriceEvents`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListRepriceEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pending** | **string** |  | 
 **listingId** | **string** |  | 
 **limit** | **float32** |  | 

### Return type

**ListRepriceEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListRepricingAssignments

> ListRepricingAssignmentsResponse ListRepricingAssignments(ctx).Execute()

Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.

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
    resp, r, err := apiClient.AutomationApi.ListRepricingAssignments(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.ListRepricingAssignments``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListRepricingAssignments`: ListRepricingAssignmentsResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.ListRepricingAssignments`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListRepricingAssignmentsRequest struct via the builder pattern


### Return type

**ListRepricingAssignmentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAutomationGuardrail

> AutomationResponse UpdateAutomationGuardrail(ctx).UpdateAutomationGuardrailRequest(updateAutomationGuardrailRequest).Execute()

Update the store's automation guardrails.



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
    updateAutomationGuardrailRequest := *openapiclient.NewUpdateAutomationGuardrailRequest() // UpdateAutomationGuardrailRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.UpdateAutomationGuardrail(context.Background()).UpdateAutomationGuardrailRequest(updateAutomationGuardrailRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.UpdateAutomationGuardrail``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAutomationGuardrail`: AutomationResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.UpdateAutomationGuardrail`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAutomationGuardrailRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAutomationGuardrailRequest** | **UpdateAutomationGuardrailRequest** |  | 

### Return type

**AutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAutomationRule

> GetAutomationRuleResponse UpdateAutomationRule(ctx, id).Execute()

Update an automation rule (full replace).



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
    resp, r, err := apiClient.AutomationApi.UpdateAutomationRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.UpdateAutomationRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAutomationRule`: GetAutomationRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.UpdateAutomationRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAutomationRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAutomationSharingSchedule

> AutomationSharingScheduleResponse UpdateAutomationSharingSchedule(ctx, id).UpdateAutomationSharingScheduleRequest(updateAutomationSharingScheduleRequest).Execute()

Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.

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
    updateAutomationSharingScheduleRequest := *openapiclient.NewUpdateAutomationSharingScheduleRequest() // UpdateAutomationSharingScheduleRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.UpdateAutomationSharingSchedule(context.Background(), id).UpdateAutomationSharingScheduleRequest(updateAutomationSharingScheduleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.UpdateAutomationSharingSchedule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAutomationSharingSchedule`: AutomationSharingScheduleResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.UpdateAutomationSharingSchedule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAutomationSharingScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateAutomationSharingScheduleRequest** | **UpdateAutomationSharingScheduleRequest** |  | 

### Return type

**AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateRepricingAssignment

> CreateRepricingAssignmentResponse UpdateRepricingAssignment(ctx, id).UpdateRepricingAssignmentRequest(updateRepricingAssignmentRequest).Execute()

Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.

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
    updateRepricingAssignmentRequest := *openapiclient.NewUpdateRepricingAssignmentRequest() // UpdateRepricingAssignmentRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AutomationApi.UpdateRepricingAssignment(context.Background(), id).UpdateRepricingAssignmentRequest(updateRepricingAssignmentRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AutomationApi.UpdateRepricingAssignment``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateRepricingAssignment`: CreateRepricingAssignmentResponse
    fmt.Fprintf(os.Stdout, "Response from `AutomationApi.UpdateRepricingAssignment`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateRepricingAssignmentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateRepricingAssignmentRequest** | **UpdateRepricingAssignmentRequest** |  | 

### Return type

**CreateRepricingAssignmentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

