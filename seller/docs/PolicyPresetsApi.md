# \PolicyPresetsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateGeoLocationCheck**](PolicyPresetsApi.md#CreateGeoLocationCheck) | **Post** /v1/geo/location-check | Check whether a shipping policy ships to an address.
[**CreatePolicyPreset**](PolicyPresetsApi.md#CreatePolicyPreset) | **Post** /v1/policy-presets | Create a return / shipping / payment / pricing policy preset.
[**CreatePolicyPresetDuplicate**](PolicyPresetsApi.md#CreatePolicyPresetDuplicate) | **Post** /v1/policy-presets/{id}/duplicate | Copy a policy preset (\&quot;&lt;name&gt; (copy)\&quot;, never the default; a pricing copy applies nowhere yet).
[**DeletePolicyPreset**](PolicyPresetsApi.md#DeletePolicyPreset) | **Delete** /v1/policy-presets/{id} | Delete a policy preset. Listings that used it switch to the default preset of its kind.
[**GetPolicy**](PolicyPresetsApi.md#GetPolicy) | **Get** /v1/policies | The store&#39;s shipping / return / payment policy presets by kind, with each kind&#39;s default (X-Storefront-Id, else the default store).
[**GetPolicyGeneral**](PolicyPresetsApi.md#GetPolicyGeneral) | **Get** /v1/policies/general | Settings that fit no policy kind: vacation mode (schedule, scope, message, auto-actions).
[**GetPolicyPreset**](PolicyPresetsApi.md#GetPolicyPreset) | **Get** /v1/policy-presets/{id} | One policy: its fields, how many listings use it, where it applies per platform account (use this policy / the marketplace&#39;s own setting / default for that marketplace) with what each marketplace receives, and its history.
[**ListPolicyPresetAccounts**](PolicyPresetsApi.md#ListPolicyPresetAccounts) | **Get** /v1/policy-presets/accounts | The connected platform accounts a policy can apply to (\&quot;Where this applies\&quot;).
[**ListPolicyPresets**](PolicyPresetsApi.md#ListPolicyPresets) | **Get** /v1/policy-presets | List the seller&#39;s return / shipping / payment / pricing policy presets (no kind &#x3D; the three listing kinds). meta.migrationNotices lists defaults the policy migration demoted (kind still has no default).
[**UpdatePolicyGeneral**](PolicyPresetsApi.md#UpdatePolicyGeneral) | **Put** /v1/policies/general | Save vacation mode: on now or scheduled, everywhere or chosen accounts, message, auto-actions.
[**UpdatePolicyPreset**](PolicyPresetsApi.md#UpdatePolicyPreset) | **Patch** /v1/policy-presets/{id} | Update a policy preset.
[**UpdatePolicyPresetApplication**](PolicyPresetsApi.md#UpdatePolicyPresetApplication) | **Put** /v1/policy-presets/{id}/applications | Replace where a policy applies: per platform account, push (use this policy), marketplace (the marketplace&#39;s own setting, optionally an eBay business policy id) or off (pricing), and isDefault (default for that marketplace).



## CreateGeoLocationCheck

> CreateGeoLocationCheckResponse CreateGeoLocationCheck(ctx).CreateGeoLocationCheckRequest(createGeoLocationCheckRequest).Execute()

Check whether a shipping policy ships to an address.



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
    createGeoLocationCheckRequest := *openapiclient.NewCreateGeoLocationCheckRequest(*openapiclient.NewCreateGeoLocationCheckRequestAddress("Country_example")) // CreateGeoLocationCheckRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.PolicyPresetsApi.CreateGeoLocationCheck(context.Background()).CreateGeoLocationCheckRequest(createGeoLocationCheckRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.CreateGeoLocationCheck``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateGeoLocationCheck`: CreateGeoLocationCheckResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.CreateGeoLocationCheck`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateGeoLocationCheckRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createGeoLocationCheckRequest** | **CreateGeoLocationCheckRequest** |  | 

### Return type

**CreateGeoLocationCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePolicyPreset

> CreatePolicyPresetResponse CreatePolicyPreset(ctx).CreatePolicyPresetRequest(createPolicyPresetRequest).Execute()

Create a return / shipping / payment / pricing policy preset.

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
    createPolicyPresetRequest := *openapiclient.NewCreatePolicyPresetRequest("Kind_example", "Name_example") // CreatePolicyPresetRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.PolicyPresetsApi.CreatePolicyPreset(context.Background()).CreatePolicyPresetRequest(createPolicyPresetRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.CreatePolicyPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePolicyPreset`: CreatePolicyPresetResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.CreatePolicyPreset`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePolicyPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPolicyPresetRequest** | **CreatePolicyPresetRequest** |  | 

### Return type

**CreatePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePolicyPresetDuplicate

> ListPolicyPresetsItem CreatePolicyPresetDuplicate(ctx, id).Execute()

Copy a policy preset (\"<name> (copy)\", never the default; a pricing copy applies nowhere yet).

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
    resp, r, err := apiClient.PolicyPresetsApi.CreatePolicyPresetDuplicate(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.CreatePolicyPresetDuplicate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePolicyPresetDuplicate`: ListPolicyPresetsItem
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.CreatePolicyPresetDuplicate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePolicyPresetDuplicateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListPolicyPresetsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeletePolicyPreset

> DeletePolicyPresetResponse DeletePolicyPreset(ctx, id).Execute()

Delete a policy preset. Listings that used it switch to the default preset of its kind.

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
    resp, r, err := apiClient.PolicyPresetsApi.DeletePolicyPreset(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.DeletePolicyPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeletePolicyPreset`: DeletePolicyPresetResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.DeletePolicyPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeletePolicyPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeletePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPolicy

> GetPolicyResponse GetPolicy(ctx).Execute()

The store's shipping / return / payment policy presets by kind, with each kind's default (X-Storefront-Id, else the default store).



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
    resp, r, err := apiClient.PolicyPresetsApi.GetPolicy(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.GetPolicy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPolicy`: GetPolicyResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.GetPolicy`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetPolicyRequest struct via the builder pattern


### Return type

**GetPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPolicyGeneral

> GetPolicyGeneralResponse GetPolicyGeneral(ctx).Execute()

Settings that fit no policy kind: vacation mode (schedule, scope, message, auto-actions).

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
    resp, r, err := apiClient.PolicyPresetsApi.GetPolicyGeneral(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.GetPolicyGeneral``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPolicyGeneral`: GetPolicyGeneralResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.GetPolicyGeneral`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetPolicyGeneralRequest struct via the builder pattern


### Return type

**GetPolicyGeneralResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPolicyPreset

> GetPolicyPresetResponse GetPolicyPreset(ctx, id).Execute()

One policy: its fields, how many listings use it, where it applies per platform account (use this policy / the marketplace's own setting / default for that marketplace) with what each marketplace receives, and its history.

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
    resp, r, err := apiClient.PolicyPresetsApi.GetPolicyPreset(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.GetPolicyPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPolicyPreset`: GetPolicyPresetResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.GetPolicyPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPolicyPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetPolicyPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListPolicyPresetAccounts

> ListPolicyPresetAccountsResponse ListPolicyPresetAccounts(ctx).Execute()

The connected platform accounts a policy can apply to (\"Where this applies\").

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
    resp, r, err := apiClient.PolicyPresetsApi.ListPolicyPresetAccounts(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.ListPolicyPresetAccounts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListPolicyPresetAccounts`: ListPolicyPresetAccountsResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.ListPolicyPresetAccounts`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListPolicyPresetAccountsRequest struct via the builder pattern


### Return type

**ListPolicyPresetAccountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListPolicyPresets

> ListPolicyPresetsResponse ListPolicyPresets(ctx).Kind(kind).Execute()

List the seller's return / shipping / payment / pricing policy presets (no kind = the three listing kinds). meta.migrationNotices lists defaults the policy migration demoted (kind still has no default).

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
    kind := "kind_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.PolicyPresetsApi.ListPolicyPresets(context.Background()).Kind(kind).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.ListPolicyPresets``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListPolicyPresets`: ListPolicyPresetsResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.ListPolicyPresets`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListPolicyPresetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | **string** |  | 

### Return type

**ListPolicyPresetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePolicyGeneral

> UpdatePolicyGeneralResponse UpdatePolicyGeneral(ctx).UpdatePolicyGeneralRequest(updatePolicyGeneralRequest).Execute()

Save vacation mode: on now or scheduled, everywhere or chosen accounts, message, auto-actions.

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
    updatePolicyGeneralRequest := *openapiclient.NewUpdatePolicyGeneralRequest(*openapiclient.NewUpdatePolicyGeneralRequestVacation(false)) // UpdatePolicyGeneralRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.PolicyPresetsApi.UpdatePolicyGeneral(context.Background()).UpdatePolicyGeneralRequest(updatePolicyGeneralRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.UpdatePolicyGeneral``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePolicyGeneral`: UpdatePolicyGeneralResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.UpdatePolicyGeneral`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePolicyGeneralRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePolicyGeneralRequest** | **UpdatePolicyGeneralRequest** |  | 

### Return type

**UpdatePolicyGeneralResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePolicyPreset

> CreatePolicyPresetResponse UpdatePolicyPreset(ctx, id).UpdatePolicyPresetRequest(updatePolicyPresetRequest).Execute()

Update a policy preset.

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
    updatePolicyPresetRequest := *openapiclient.NewUpdatePolicyPresetRequest() // UpdatePolicyPresetRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.PolicyPresetsApi.UpdatePolicyPreset(context.Background(), id).UpdatePolicyPresetRequest(updatePolicyPresetRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.UpdatePolicyPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePolicyPreset`: CreatePolicyPresetResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.UpdatePolicyPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePolicyPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePolicyPresetRequest** | **UpdatePolicyPresetRequest** |  | 

### Return type

**CreatePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePolicyPresetApplication

> UpdatePolicyPresetApplicationResponse UpdatePolicyPresetApplication(ctx, id).UpdatePolicyPresetApplicationRequest(updatePolicyPresetApplicationRequest).Execute()

Replace where a policy applies: per platform account, push (use this policy), marketplace (the marketplace's own setting, optionally an eBay business policy id) or off (pricing), and isDefault (default for that marketplace).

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
    updatePolicyPresetApplicationRequest := *openapiclient.NewUpdatePolicyPresetApplicationRequest([]openapiclient.UpdatePolicyPresetApplicationRequestApplications{*openapiclient.NewUpdatePolicyPresetApplicationRequestApplications("Platform_example", "Mode_example")}) // UpdatePolicyPresetApplicationRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.PolicyPresetsApi.UpdatePolicyPresetApplication(context.Background(), id).UpdatePolicyPresetApplicationRequest(updatePolicyPresetApplicationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `PolicyPresetsApi.UpdatePolicyPresetApplication``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePolicyPresetApplication`: UpdatePolicyPresetApplicationResponse
    fmt.Fprintf(os.Stdout, "Response from `PolicyPresetsApi.UpdatePolicyPresetApplication`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePolicyPresetApplicationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePolicyPresetApplicationRequest** | **UpdatePolicyPresetApplicationRequest** |  | 

### Return type

**UpdatePolicyPresetApplicationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

