# \AIApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAiCategorize**](AIApi.md#CreateAiCategorize) | **Post** /v1/ai/categorize | Taxonomy guess from a single image URL.
[**CreateAiCategorizeFromImage**](AIApi.md#CreateAiCategorizeFromImage) | **Post** /v1/ai/categorize-from-image | Taxonomy guess from a single base64 image.
[**CreateAiCopy**](AIApi.md#CreateAiCopy) | **Post** /v1/ai/copy | Draft store copy (ads, branding, policy wording, lookbook copy) from the facts you give, on your AI key.
[**CreateAiEnhanceDescription**](AIApi.md#CreateAiEnhanceDescription) | **Post** /v1/ai/enhance-description | SEO-rewrite a listing description.
[**CreateAiEnhanceListing**](AIApi.md#CreateAiEnhanceListing) | **Post** /v1/ai/enhance-listing | Rewrite title + description + tags in one call.
[**CreateAiEnhanceTitle**](AIApi.md#CreateAiEnhanceTitle) | **Post** /v1/ai/enhance-title | SEO-rewrite a listing title.
[**CreateAiExtractReceipt**](AIApi.md#CreateAiExtractReceipt) | **Post** /v1/ai/extract-receipt | Structured data extraction from a receipt photo.
[**CreateAiGenerateListing**](AIApi.md#CreateAiGenerateListing) | **Post** /v1/ai/generate-listing | Generate full listing fields from up to 4 image URLs.
[**CreateAiHelp**](AIApi.md#CreateAiHelp) | **Post** /v1/ai/help | In-app help Q&amp;A grounded in supplied docs.
[**CreateAiKey**](AIApi.md#CreateAiKey) | **Post** /v1/ai/keys | Connect an AI provider key to the store, with scopes and priority.
[**CreateAiKeyTest**](AIApi.md#CreateAiKeyTest) | **Post** /v1/ai/keys/test | Test an AI provider key before saving it.
[**CreateAiKeyTestById**](AIApi.md#CreateAiKeyTestById) | **Post** /v1/ai/keys/{id}/test | Re-test a saved AI key.
[**CreateAiMagicListing**](AIApi.md#CreateAiMagicListing) | **Post** /v1/ai/magic-listing | Generate full listing fields from base64 photos.
[**CreateAiTestKey**](AIApi.md#CreateAiTestKey) | **Post** /v1/ai/test-key | Live-ping a candidate BYO-key.
[**CreateListingAiImage**](AIApi.md#CreateListingAiImage) | **Post** /v1/listings/ai-image | Generate a listing photo with the caller&#39;s own image-provider key; the result is marked AI-generated.
[**CreateListingAiImagePrompt**](AIApi.md#CreateListingAiImagePrompt) | **Post** /v1/listings/ai-image/prompt | Build the AI product-photo prompt for a listing (no image is generated).
[**DeleteAiKey**](AIApi.md#DeleteAiKey) | **Delete** /v1/ai/key | Remove the store&#39;s BYO-key for a provider.
[**DeleteAiKeyById**](AIApi.md#DeleteAiKeyById) | **Delete** /v1/ai/keys/{id} | Disconnect an AI provider key.
[**GetAiKey**](AIApi.md#GetAiKey) | **Get** /v1/ai/keys | The store&#39;s AI provider keys with their scopes and priority (never the key).
[**GetAiKeyResolution**](AIApi.md#GetAiKeyResolution) | **Get** /v1/ai/keys/resolution | Which key runs each AI feature (store providers, your personal key, Crossly credits) and its calls in the last 30 days.
[**GetAiProvider**](AIApi.md#GetAiProvider) | **Get** /v1/ai/providers | Static catalog of supported AI providers.
[**GetAiRouting**](AIApi.md#GetAiRouting) | **Get** /v1/ai/routing | Which AI provider serves each feature of the store, in order, and whether it is on.
[**GetAiStatus**](AIApi.md#GetAiStatus) | **Get** /v1/ai/status | BYO-key state for the calling user.
[**UpdateAiImageConfig**](AIApi.md#UpdateAiImageConfig) | **Put** /v1/ai/image-config | Choose the AI image provider/model, independently of the text provider.
[**UpdateAiKey**](AIApi.md#UpdateAiKey) | **Put** /v1/ai/key | Save a BYO-key for an AI provider on the store and make it the store&#39;s default.
[**UpdateAiKeyById**](AIApi.md#UpdateAiKeyById) | **Patch** /v1/ai/keys/{id} | Edit an AI key: replace it, rename it, or change its scopes, priority and models.
[**UpdateAiRouting**](AIApi.md#UpdateAiRouting) | **Put** /v1/ai/routing/{scope} | Set one AI feature&#39;s provider chain, model or on/off.



## CreateAiCategorize

> CreateAiCategorizeResponse CreateAiCategorize(ctx).CreateAiCategorizeRequest(createAiCategorizeRequest).Execute()

Taxonomy guess from a single image URL.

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
    createAiCategorizeRequest := *openapiclient.NewCreateAiCategorizeRequest("ImageUrl_example") // CreateAiCategorizeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiCategorize(context.Background()).CreateAiCategorizeRequest(createAiCategorizeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiCategorize``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiCategorize`: CreateAiCategorizeResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiCategorize`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiCategorizeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiCategorizeRequest** | **CreateAiCategorizeRequest** |  | 

### Return type

**CreateAiCategorizeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiCategorizeFromImage

> CreateAiCategorizeResponse CreateAiCategorizeFromImage(ctx).CreateAiExtractReceiptRequest(createAiExtractReceiptRequest).Execute()

Taxonomy guess from a single base64 image.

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
    createAiExtractReceiptRequest := *openapiclient.NewCreateAiExtractReceiptRequest("ImageBase64_example") // CreateAiExtractReceiptRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiCategorizeFromImage(context.Background()).CreateAiExtractReceiptRequest(createAiExtractReceiptRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiCategorizeFromImage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiCategorizeFromImage`: CreateAiCategorizeResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiCategorizeFromImage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiCategorizeFromImageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiExtractReceiptRequest** | **CreateAiExtractReceiptRequest** |  | 

### Return type

**CreateAiCategorizeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiCopy

> CreateAiCopyResponse CreateAiCopy(ctx).CreateAiCopyRequest(createAiCopyRequest).Execute()

Draft store copy (ads, branding, policy wording, lookbook copy) from the facts you give, on your AI key.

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
    createAiCopyRequest := *openapiclient.NewCreateAiCopyRequest("Action_example", "Kind_example") // CreateAiCopyRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiCopy(context.Background()).CreateAiCopyRequest(createAiCopyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiCopy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiCopy`: CreateAiCopyResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiCopy`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiCopyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiCopyRequest** | **CreateAiCopyRequest** |  | 

### Return type

**CreateAiCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiEnhanceDescription

> CreateAiEnhanceDescriptionResponse CreateAiEnhanceDescription(ctx).CreateAiEnhanceDescriptionRequest(createAiEnhanceDescriptionRequest).Execute()

SEO-rewrite a listing description.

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
    createAiEnhanceDescriptionRequest := *openapiclient.NewCreateAiEnhanceDescriptionRequest("Title_example") // CreateAiEnhanceDescriptionRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiEnhanceDescription(context.Background()).CreateAiEnhanceDescriptionRequest(createAiEnhanceDescriptionRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiEnhanceDescription``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiEnhanceDescription`: CreateAiEnhanceDescriptionResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiEnhanceDescription`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiEnhanceDescriptionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiEnhanceDescriptionRequest** | **CreateAiEnhanceDescriptionRequest** |  | 

### Return type

**CreateAiEnhanceDescriptionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiEnhanceListing

> CreateAiEnhanceListingResponse CreateAiEnhanceListing(ctx).CreateAiEnhanceListingRequest(createAiEnhanceListingRequest).Execute()

Rewrite title + description + tags in one call.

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
    createAiEnhanceListingRequest := *openapiclient.NewCreateAiEnhanceListingRequest("Title_example", "Description_example") // CreateAiEnhanceListingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiEnhanceListing(context.Background()).CreateAiEnhanceListingRequest(createAiEnhanceListingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiEnhanceListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiEnhanceListing`: CreateAiEnhanceListingResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiEnhanceListing`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiEnhanceListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiEnhanceListingRequest** | **CreateAiEnhanceListingRequest** |  | 

### Return type

**CreateAiEnhanceListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiEnhanceTitle

> CreateAiEnhanceTitleResponse CreateAiEnhanceTitle(ctx).CreateAiEnhanceTitleRequest(createAiEnhanceTitleRequest).Execute()

SEO-rewrite a listing title.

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
    createAiEnhanceTitleRequest := *openapiclient.NewCreateAiEnhanceTitleRequest("Title_example") // CreateAiEnhanceTitleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiEnhanceTitle(context.Background()).CreateAiEnhanceTitleRequest(createAiEnhanceTitleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiEnhanceTitle``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiEnhanceTitle`: CreateAiEnhanceTitleResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiEnhanceTitle`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiEnhanceTitleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiEnhanceTitleRequest** | **CreateAiEnhanceTitleRequest** |  | 

### Return type

**CreateAiEnhanceTitleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiExtractReceipt

> CreateAiExtractReceiptResponse CreateAiExtractReceipt(ctx).CreateAiExtractReceiptRequest(createAiExtractReceiptRequest).Execute()

Structured data extraction from a receipt photo.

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
    createAiExtractReceiptRequest := *openapiclient.NewCreateAiExtractReceiptRequest("ImageBase64_example") // CreateAiExtractReceiptRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiExtractReceipt(context.Background()).CreateAiExtractReceiptRequest(createAiExtractReceiptRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiExtractReceipt``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiExtractReceipt`: CreateAiExtractReceiptResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiExtractReceipt`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiExtractReceiptRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiExtractReceiptRequest** | **CreateAiExtractReceiptRequest** |  | 

### Return type

**CreateAiExtractReceiptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiGenerateListing

> CreateAiMagicListingResponse CreateAiGenerateListing(ctx).CreateAiGenerateListingRequest(createAiGenerateListingRequest).Execute()

Generate full listing fields from up to 4 image URLs.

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
    createAiGenerateListingRequest := *openapiclient.NewCreateAiGenerateListingRequest([]string{"ImageUrls_example"}) // CreateAiGenerateListingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiGenerateListing(context.Background()).CreateAiGenerateListingRequest(createAiGenerateListingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiGenerateListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiGenerateListing`: CreateAiMagicListingResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiGenerateListing`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiGenerateListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiGenerateListingRequest** | **CreateAiGenerateListingRequest** |  | 

### Return type

**CreateAiMagicListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiHelp

> CreateAiHelpResponse CreateAiHelp(ctx).CreateAiHelpRequest(createAiHelpRequest).Execute()

In-app help Q&A grounded in supplied docs.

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
    createAiHelpRequest := *openapiclient.NewCreateAiHelpRequest("Question_example", []openapiclient.CreateAiHelpRequestContext{*openapiclient.NewCreateAiHelpRequestContext("Title_example", "Slug_example", "Body_example")}) // CreateAiHelpRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiHelp(context.Background()).CreateAiHelpRequest(createAiHelpRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiHelp``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiHelp`: CreateAiHelpResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiHelp`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiHelpRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiHelpRequest** | **CreateAiHelpRequest** |  | 

### Return type

**CreateAiHelpResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiKey

> CreateAiKeyResponse CreateAiKey(ctx).CreateAiKeyRequest(createAiKeyRequest).Execute()

Connect an AI provider key to the store, with scopes and priority.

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
    createAiKeyRequest := *openapiclient.NewCreateAiKeyRequest("Provider_example", "ApiKey_example") // CreateAiKeyRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiKey(context.Background()).CreateAiKeyRequest(createAiKeyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiKey``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiKey`: CreateAiKeyResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiKey`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiKeyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiKeyRequest** | **CreateAiKeyRequest** |  | 

### Return type

**CreateAiKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiKeyTest

> CreateAiKeyTestResponse CreateAiKeyTest(ctx).CreateAiKeyTestRequest(createAiKeyTestRequest).Execute()

Test an AI provider key before saving it.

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
    createAiKeyTestRequest := *openapiclient.NewCreateAiKeyTestRequest("Provider_example", "ApiKey_example") // CreateAiKeyTestRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiKeyTest(context.Background()).CreateAiKeyTestRequest(createAiKeyTestRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiKeyTest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiKeyTest`: CreateAiKeyTestResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiKeyTest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiKeyTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiKeyTestRequest** | **CreateAiKeyTestRequest** |  | 

### Return type

**CreateAiKeyTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiKeyTestById

> CreateAiKeyTestResponse CreateAiKeyTestById(ctx, id).Execute()

Re-test a saved AI key.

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
    resp, r, err := apiClient.AIApi.CreateAiKeyTestById(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiKeyTestById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiKeyTestById`: CreateAiKeyTestResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiKeyTestById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiKeyTestByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateAiKeyTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiMagicListing

> CreateAiMagicListingResponse CreateAiMagicListing(ctx).CreateAiMagicListingRequest(createAiMagicListingRequest).Execute()

Generate full listing fields from base64 photos.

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
    createAiMagicListingRequest := *openapiclient.NewCreateAiMagicListingRequest([]string{"ImagesBase64_example"}) // CreateAiMagicListingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiMagicListing(context.Background()).CreateAiMagicListingRequest(createAiMagicListingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiMagicListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiMagicListing`: CreateAiMagicListingResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiMagicListing`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiMagicListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAiMagicListingRequest** | **CreateAiMagicListingRequest** |  | 

### Return type

**CreateAiMagicListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAiTestKey

> CreateAiTestKeyResponse CreateAiTestKey(ctx).UpdateAiKeyRequest(updateAiKeyRequest).Execute()

Live-ping a candidate BYO-key.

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
    updateAiKeyRequest := *openapiclient.NewUpdateAiKeyRequest("ApiKey_example") // UpdateAiKeyRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateAiTestKey(context.Background()).UpdateAiKeyRequest(updateAiKeyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateAiTestKey``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiTestKey`: CreateAiTestKeyResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateAiTestKey`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiTestKeyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAiKeyRequest** | **UpdateAiKeyRequest** |  | 

### Return type

**CreateAiTestKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingAiImage

> CreateListingAiImageResponse CreateListingAiImage(ctx).CreateListingAiImageRequest(createListingAiImageRequest).Execute()

Generate a listing photo with the caller's own image-provider key; the result is marked AI-generated.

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
    createListingAiImageRequest := *openapiclient.NewCreateListingAiImageRequest() // CreateListingAiImageRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateListingAiImage(context.Background()).CreateListingAiImageRequest(createListingAiImageRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateListingAiImage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingAiImage`: CreateListingAiImageResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateListingAiImage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingAiImageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingAiImageRequest** | **CreateListingAiImageRequest** |  | 

### Return type

**CreateListingAiImageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingAiImagePrompt

> CreateListingAiImagePromptResponse CreateListingAiImagePrompt(ctx).CreateListingAiImagePromptRequest(createListingAiImagePromptRequest).Execute()

Build the AI product-photo prompt for a listing (no image is generated).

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
    createListingAiImagePromptRequest := *openapiclient.NewCreateListingAiImagePromptRequest() // CreateListingAiImagePromptRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.CreateListingAiImagePrompt(context.Background()).CreateListingAiImagePromptRequest(createListingAiImagePromptRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.CreateListingAiImagePrompt``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingAiImagePrompt`: CreateListingAiImagePromptResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.CreateListingAiImagePrompt`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingAiImagePromptRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingAiImagePromptRequest** | **CreateListingAiImagePromptRequest** |  | 

### Return type

**CreateListingAiImagePromptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteAiKey

> SuccessResponse DeleteAiKey(ctx).Provider(provider).Execute()

Remove the store's BYO-key for a provider.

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
    provider := "provider_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.DeleteAiKey(context.Background()).Provider(provider).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.DeleteAiKey``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteAiKey`: SuccessResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.DeleteAiKey`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAiKeyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider** | **string** |  | 

### Return type

**SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteAiKeyById

> SuccessResponse DeleteAiKeyById(ctx, id).Execute()

Disconnect an AI provider key.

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
    resp, r, err := apiClient.AIApi.DeleteAiKeyById(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.DeleteAiKeyById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteAiKeyById`: SuccessResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.DeleteAiKeyById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteAiKeyByIdRequest struct via the builder pattern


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


## GetAiKey

> GetAiKeyResponse GetAiKey(ctx).Execute()

The store's AI provider keys with their scopes and priority (never the key).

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
    resp, r, err := apiClient.AIApi.GetAiKey(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.GetAiKey``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAiKey`: GetAiKeyResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.GetAiKey`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAiKeyRequest struct via the builder pattern


### Return type

**GetAiKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAiKeyResolution

> GetAiKeyResolutionResponse GetAiKeyResolution(ctx).Execute()

Which key runs each AI feature (store providers, your personal key, Crossly credits) and its calls in the last 30 days.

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
    resp, r, err := apiClient.AIApi.GetAiKeyResolution(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.GetAiKeyResolution``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAiKeyResolution`: GetAiKeyResolutionResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.GetAiKeyResolution`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAiKeyResolutionRequest struct via the builder pattern


### Return type

**GetAiKeyResolutionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAiProvider

> GetAiProviderResponse GetAiProvider(ctx).Execute()

Static catalog of supported AI providers.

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
    resp, r, err := apiClient.AIApi.GetAiProvider(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.GetAiProvider``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAiProvider`: GetAiProviderResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.GetAiProvider`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAiProviderRequest struct via the builder pattern


### Return type

**GetAiProviderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAiRouting

> GetAiRoutingResponse GetAiRouting(ctx).Execute()

Which AI provider serves each feature of the store, in order, and whether it is on.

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
    resp, r, err := apiClient.AIApi.GetAiRouting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.GetAiRouting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAiRouting`: GetAiRoutingResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.GetAiRouting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAiRoutingRequest struct via the builder pattern


### Return type

**GetAiRoutingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAiStatus

> GetAiStatusResponse GetAiStatus(ctx).Execute()

BYO-key state for the calling user.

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
    resp, r, err := apiClient.AIApi.GetAiStatus(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.GetAiStatus``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAiStatus`: GetAiStatusResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.GetAiStatus`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAiStatusRequest struct via the builder pattern


### Return type

**GetAiStatusResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAiImageConfig

> UpdateAiImageConfigResponse UpdateAiImageConfig(ctx).UpdateAiImageConfigRequest(updateAiImageConfigRequest).Execute()

Choose the AI image provider/model, independently of the text provider.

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
    updateAiImageConfigRequest := *openapiclient.NewUpdateAiImageConfigRequest("Provider_example") // UpdateAiImageConfigRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.UpdateAiImageConfig(context.Background()).UpdateAiImageConfigRequest(updateAiImageConfigRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.UpdateAiImageConfig``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAiImageConfig`: UpdateAiImageConfigResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.UpdateAiImageConfig`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAiImageConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAiImageConfigRequest** | **UpdateAiImageConfigRequest** |  | 

### Return type

**UpdateAiImageConfigResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAiKey

> SuccessResponse UpdateAiKey(ctx).UpdateAiKeyRequest(updateAiKeyRequest).Execute()

Save a BYO-key for an AI provider on the store and make it the store's default.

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
    updateAiKeyRequest := *openapiclient.NewUpdateAiKeyRequest("ApiKey_example") // UpdateAiKeyRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.UpdateAiKey(context.Background()).UpdateAiKeyRequest(updateAiKeyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.UpdateAiKey``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAiKey`: SuccessResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.UpdateAiKey`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAiKeyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAiKeyRequest** | **UpdateAiKeyRequest** |  | 

### Return type

**SuccessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAiKeyById

> CreateAiKeyResponse UpdateAiKeyById(ctx, id).UpdateAiKeyByIdRequest(updateAiKeyByIdRequest).Execute()

Edit an AI key: replace it, rename it, or change its scopes, priority and models.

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
    updateAiKeyByIdRequest := *openapiclient.NewUpdateAiKeyByIdRequest() // UpdateAiKeyByIdRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.UpdateAiKeyById(context.Background(), id).UpdateAiKeyByIdRequest(updateAiKeyByIdRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.UpdateAiKeyById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAiKeyById`: CreateAiKeyResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.UpdateAiKeyById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAiKeyByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateAiKeyByIdRequest** | **UpdateAiKeyByIdRequest** |  | 

### Return type

**CreateAiKeyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAiRouting

> UpdateAiRoutingResponse UpdateAiRouting(ctx, scope).UpdateAiRoutingRequest(updateAiRoutingRequest).Execute()

Set one AI feature's provider chain, model or on/off.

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
    scope := "scope_example" // string | 
    updateAiRoutingRequest := *openapiclient.NewUpdateAiRoutingRequest() // UpdateAiRoutingRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AIApi.UpdateAiRouting(context.Background(), scope).UpdateAiRoutingRequest(updateAiRoutingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AIApi.UpdateAiRouting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAiRouting`: UpdateAiRoutingResponse
    fmt.Fprintf(os.Stdout, "Response from `AIApi.UpdateAiRouting`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**scope** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAiRoutingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateAiRoutingRequest** | **UpdateAiRoutingRequest** |  | 

### Return type

**UpdateAiRoutingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

