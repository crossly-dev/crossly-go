# \TemplatesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateMeTemplate**](TemplatesApi.md#CreateMeTemplate) | **Post** /v1/me/templates | Create a template.
[**CreateMeTemplateApplyBulk**](TemplatesApi.md#CreateMeTemplateApplyBulk) | **Post** /v1/me/templates/{id}/apply-bulk | Apply a template to many listings.
[**CreateMeTemplateImport**](TemplatesApi.md#CreateMeTemplateImport) | **Post** /v1/me/templates/import | Bulk-create templates from an exported payload.
[**CreateMeTemplateRender**](TemplatesApi.md#CreateMeTemplateRender) | **Post** /v1/me/templates/{id}/render | Render a template&#39;s title + description against a context.
[**CreateMeTemplateShare**](TemplatesApi.md#CreateMeTemplateShare) | **Post** /v1/me/templates/{id}/share | Mint or return an existing share token for a template.
[**DeleteMeTemplate**](TemplatesApi.md#DeleteMeTemplate) | **Delete** /v1/me/templates/{id} | Delete a template.
[**DeleteMeTemplateShare**](TemplatesApi.md#DeleteMeTemplateShare) | **Delete** /v1/me/templates/{id}/share | Revoke a template share link.
[**GetMeTemplate**](TemplatesApi.md#GetMeTemplate) | **Get** /v1/me/templates/{id} | Fetch one template in full.
[**GetMeTemplateSuggest**](TemplatesApi.md#GetMeTemplateSuggest) | **Get** /v1/me/templates/suggest | The seller&#39;s default template for a category (no category: the default for all new listings).
[**GetPublicTemplate**](TemplatesApi.md#GetPublicTemplate) | **Get** /v1/public/templates/{token} | A shared template by its share token (public, no auth).
[**ListMeTemplates**](TemplatesApi.md#ListMeTemplates) | **Get** /v1/me/templates | List the seller&#39;s templates.
[**UpdateMeTemplate**](TemplatesApi.md#UpdateMeTemplate) | **Patch** /v1/me/templates/{id} | Patch a template.



## CreateMeTemplate

> ListMeTemplatesItem CreateMeTemplate(ctx).CreateMeTemplateRequest(createMeTemplateRequest).Execute()

Create a template.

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
    createMeTemplateRequest := *openapiclient.NewCreateMeTemplateRequest() // CreateMeTemplateRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TemplatesApi.CreateMeTemplate(context.Background()).CreateMeTemplateRequest(createMeTemplateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.CreateMeTemplate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMeTemplate`: ListMeTemplatesItem
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.CreateMeTemplate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateMeTemplateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMeTemplateRequest** | **CreateMeTemplateRequest** |  | 

### Return type

**ListMeTemplatesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMeTemplateApplyBulk

> CreateMeTemplateApplyBulkResponse CreateMeTemplateApplyBulk(ctx, id).CreateMeTemplateApplyBulkRequest(createMeTemplateApplyBulkRequest).Execute()

Apply a template to many listings.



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
    createMeTemplateApplyBulkRequest := *openapiclient.NewCreateMeTemplateApplyBulkRequest([]string{"Ids_example"}) // CreateMeTemplateApplyBulkRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TemplatesApi.CreateMeTemplateApplyBulk(context.Background(), id).CreateMeTemplateApplyBulkRequest(createMeTemplateApplyBulkRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.CreateMeTemplateApplyBulk``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMeTemplateApplyBulk`: CreateMeTemplateApplyBulkResponse
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.CreateMeTemplateApplyBulk`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMeTemplateApplyBulkRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createMeTemplateApplyBulkRequest** | **CreateMeTemplateApplyBulkRequest** |  | 

### Return type

**CreateMeTemplateApplyBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMeTemplateImport

> CreateMeTemplateImportResponse CreateMeTemplateImport(ctx).Execute()

Bulk-create templates from an exported payload.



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
    resp, r, err := apiClient.TemplatesApi.CreateMeTemplateImport(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.CreateMeTemplateImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMeTemplateImport`: CreateMeTemplateImportResponse
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.CreateMeTemplateImport`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMeTemplateImportRequest struct via the builder pattern


### Return type

**CreateMeTemplateImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMeTemplateRender

> CreateMeTemplateRenderResponse CreateMeTemplateRender(ctx, id).CreateMeTemplateRenderRequest(createMeTemplateRenderRequest).Execute()

Render a template's title + description against a context.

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
    createMeTemplateRenderRequest := *openapiclient.NewCreateMeTemplateRenderRequest() // CreateMeTemplateRenderRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TemplatesApi.CreateMeTemplateRender(context.Background(), id).CreateMeTemplateRenderRequest(createMeTemplateRenderRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.CreateMeTemplateRender``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMeTemplateRender`: CreateMeTemplateRenderResponse
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.CreateMeTemplateRender`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMeTemplateRenderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createMeTemplateRenderRequest** | **CreateMeTemplateRenderRequest** |  | 

### Return type

**CreateMeTemplateRenderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMeTemplateShare

> TokenObject CreateMeTemplateShare(ctx, id).Execute()

Mint or return an existing share token for a template.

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
    resp, r, err := apiClient.TemplatesApi.CreateMeTemplateShare(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.CreateMeTemplateShare``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMeTemplateShare`: TokenObject
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.CreateMeTemplateShare`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMeTemplateShareRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**TokenObject**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteMeTemplate

> OkResponse DeleteMeTemplate(ctx, id).Execute()

Delete a template.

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
    resp, r, err := apiClient.TemplatesApi.DeleteMeTemplate(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.DeleteMeTemplate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteMeTemplate`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.DeleteMeTemplate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMeTemplateRequest struct via the builder pattern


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


## DeleteMeTemplateShare

> SuccessResponse DeleteMeTemplateShare(ctx, id).Execute()

Revoke a template share link.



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
    resp, r, err := apiClient.TemplatesApi.DeleteMeTemplateShare(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.DeleteMeTemplateShare``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteMeTemplateShare`: SuccessResponse
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.DeleteMeTemplateShare`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMeTemplateShareRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMeTemplate

> ListMeTemplatesItem GetMeTemplate(ctx, id).Execute()

Fetch one template in full.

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
    resp, r, err := apiClient.TemplatesApi.GetMeTemplate(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.GetMeTemplate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMeTemplate`: ListMeTemplatesItem
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.GetMeTemplate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMeTemplateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListMeTemplatesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMeTemplateSuggest

> GetMeTemplateSuggestResponse GetMeTemplateSuggest(ctx).Execute()

The seller's default template for a category (no category: the default for all new listings).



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
    resp, r, err := apiClient.TemplatesApi.GetMeTemplateSuggest(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.GetMeTemplateSuggest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMeTemplateSuggest`: GetMeTemplateSuggestResponse
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.GetMeTemplateSuggest`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetMeTemplateSuggestRequest struct via the builder pattern


### Return type

**GetMeTemplateSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPublicTemplate

> GetPublicTemplateResponse GetPublicTemplate(ctx, token).Execute()

A shared template by its share token (public, no auth).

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
    token := "token_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TemplatesApi.GetPublicTemplate(context.Background(), token).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.GetPublicTemplate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPublicTemplate`: GetPublicTemplateResponse
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.GetPublicTemplate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**token** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPublicTemplateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetPublicTemplateResponse**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMeTemplates

> ListMeTemplatesResponse ListMeTemplates(ctx).Scope(scope).Category(category).Execute()

List the seller's templates.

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
    category := "category_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TemplatesApi.ListMeTemplates(context.Background()).Scope(scope).Category(category).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.ListMeTemplates``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMeTemplates`: ListMeTemplatesResponse
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.ListMeTemplates`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListMeTemplatesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **string** |  | 
 **category** | **string** |  | 

### Return type

**ListMeTemplatesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateMeTemplate

> ListMeTemplatesItem UpdateMeTemplate(ctx, id).CreateMeTemplateRequest(createMeTemplateRequest).Execute()

Patch a template.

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
    createMeTemplateRequest := *openapiclient.NewCreateMeTemplateRequest() // CreateMeTemplateRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.TemplatesApi.UpdateMeTemplate(context.Background(), id).CreateMeTemplateRequest(createMeTemplateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `TemplatesApi.UpdateMeTemplate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateMeTemplate`: ListMeTemplatesItem
    fmt.Fprintf(os.Stdout, "Response from `TemplatesApi.UpdateMeTemplate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMeTemplateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createMeTemplateRequest** | **CreateMeTemplateRequest** |  | 

### Return type

**ListMeTemplatesItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

