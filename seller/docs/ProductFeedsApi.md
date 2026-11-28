# \ProductFeedsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateProductFeed**](ProductFeedsApi.md#CreateProductFeed) | **Post** /v1/product-feeds | Create a hosted product feed in the store for a channel. Returns its secret URL.
[**CreateProductFeedCopy**](ProductFeedsApi.md#CreateProductFeedCopy) | **Post** /v1/product-feeds/{id}/copy | Copy the feed’s settings to other stores as new feeds, each with its own URL.
[**CreateProductFeedRefresh**](ProductFeedsApi.md#CreateProductFeedRefresh) | **Post** /v1/product-feeds/{id}/refresh | Drop a scheduled feed’s stored copy so the next fetch builds it fresh.
[**CreateProductFeedRevokePrevious**](ProductFeedsApi.md#CreateProductFeedRevokePrevious) | **Post** /v1/product-feeds/{id}/revoke-previous | End a rotation’s grace window now: the previous URL stops answering.
[**CreateProductFeedRotate**](ProductFeedsApi.md#CreateProductFeedRotate) | **Post** /v1/product-feeds/{id}/rotate | Give the feed a new secret URL. The old URL keeps answering for graceHours (default: the feed’s setting; 0 &#x3D; stops at once).
[**DeleteProductFeed**](ProductFeedsApi.md#DeleteProductFeed) | **Delete** /v1/product-feeds/{id} | Delete a feed. Its URL stops answering immediately.
[**DeleteProductFeedItem**](ProductFeedsApi.md#DeleteProductFeedItem) | **Delete** /v1/product-feeds/{id}/items/{listingId} | Remove one listing’s override from this feed.
[**GetProductFeed**](ProductFeedsApi.md#GetProductFeed) | **Get** /v1/product-feeds/{id} | One feed: its settings, URLs, store and domain, and when it was last fetched and by whom.
[**GetProductFeedFetch**](ProductFeedsApi.md#GetProductFeedFetch) | **Get** /v1/product-feeds/{id}/fetches | Who fetched the feed and when (90 days): the channel, status, served from copy or live, item count, size.
[**GetProductFeedIssue**](ProductFeedsApi.md#GetProductFeedIssue) | **Get** /v1/product-feeds/{id}/issues | The feed’s flagged items one page at a time, by issue code and severity. Pass nextCursor back as after.
[**GetProductFeedItem**](ProductFeedsApi.md#GetProductFeedItem) | **Get** /v1/product-feeds/{id}/items | The feed’s per-item overrides (title, GTIN, category, custom labels… for this feed only).
[**GetProductFeedPreview**](ProductFeedsApi.md#GetProductFeedPreview) | **Get** /v1/product-feeds/{id}/preview | A page of the feed exactly as the channel reads it: every column per item, and the raw document text.
[**GetProductFeedReport**](ProductFeedsApi.md#GetProductFeedReport) | **Get** /v1/product-feeds/{id}/report | Validate a feed: counts per issue, items with errors (held back) and warnings (sent, limited reach), sample items, store domain and currency.
[**ListProductFeeds**](ProductFeedsApi.md#ListProductFeeds) | **Get** /v1/product-feeds | List the store’s hosted product feeds (Google, Meta, TikTok, Pinterest, Bing, Snapchat, RSS/Atom, JSON, CSV) with their URLs and last-fetch stats.
[**UpdateProductFeed**](ProductFeedsApi.md#UpdateProductFeed) | **Patch** /v1/product-feeds/{id} | Edit a feed: name, format, on/paused, which listings (filters), field mapping, currency and region, images, UTM, refresh schedule.
[**UpdateProductFeedItem**](ProductFeedsApi.md#UpdateProductFeedItem) | **Put** /v1/product-feeds/{id}/items/{listingId} | Set one listing’s override in this feed (the listing itself is unchanged). All fields empty removes it.



## CreateProductFeed

> ListProductFeedsItem CreateProductFeed(ctx).CreateProductFeedRequest(createProductFeedRequest).Execute()

Create a hosted product feed in the store for a channel. Returns its secret URL.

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
    createProductFeedRequest := *openapiclient.NewCreateProductFeedRequest("Channel_example") // CreateProductFeedRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.CreateProductFeed(context.Background()).CreateProductFeedRequest(createProductFeedRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.CreateProductFeed``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateProductFeed`: ListProductFeedsItem
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.CreateProductFeed`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateProductFeedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createProductFeedRequest** | **CreateProductFeedRequest** |  | 

### Return type

**ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateProductFeedCopy

> CreateProductFeedCopyResponse CreateProductFeedCopy(ctx, id).CreateProductFeedCopyRequest(createProductFeedCopyRequest).Execute()

Copy the feed’s settings to other stores as new feeds, each with its own URL.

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
    createProductFeedCopyRequest := *openapiclient.NewCreateProductFeedCopyRequest([]string{"StorefrontIds_example"}) // CreateProductFeedCopyRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.CreateProductFeedCopy(context.Background(), id).CreateProductFeedCopyRequest(createProductFeedCopyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.CreateProductFeedCopy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateProductFeedCopy`: CreateProductFeedCopyResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.CreateProductFeedCopy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateProductFeedCopyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createProductFeedCopyRequest** | **CreateProductFeedCopyRequest** |  | 

### Return type

**CreateProductFeedCopyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateProductFeedRefresh

> ListProductFeedsItem CreateProductFeedRefresh(ctx, id).Execute()

Drop a scheduled feed’s stored copy so the next fetch builds it fresh.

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
    resp, r, err := apiClient.ProductFeedsApi.CreateProductFeedRefresh(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.CreateProductFeedRefresh``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateProductFeedRefresh`: ListProductFeedsItem
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.CreateProductFeedRefresh`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateProductFeedRefreshRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateProductFeedRevokePrevious

> ListProductFeedsItem CreateProductFeedRevokePrevious(ctx, id).Execute()

End a rotation’s grace window now: the previous URL stops answering.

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
    resp, r, err := apiClient.ProductFeedsApi.CreateProductFeedRevokePrevious(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.CreateProductFeedRevokePrevious``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateProductFeedRevokePrevious`: ListProductFeedsItem
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.CreateProductFeedRevokePrevious`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateProductFeedRevokePreviousRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateProductFeedRotate

> ListProductFeedsItem CreateProductFeedRotate(ctx, id).CreateProductFeedRotateRequest(createProductFeedRotateRequest).Execute()

Give the feed a new secret URL. The old URL keeps answering for graceHours (default: the feed’s setting; 0 = stops at once).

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
    createProductFeedRotateRequest := *openapiclient.NewCreateProductFeedRotateRequest() // CreateProductFeedRotateRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.CreateProductFeedRotate(context.Background(), id).CreateProductFeedRotateRequest(createProductFeedRotateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.CreateProductFeedRotate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateProductFeedRotate`: ListProductFeedsItem
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.CreateProductFeedRotate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateProductFeedRotateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createProductFeedRotateRequest** | **CreateProductFeedRotateRequest** |  | 

### Return type

**ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteProductFeed

> OkResponse DeleteProductFeed(ctx, id).Execute()

Delete a feed. Its URL stops answering immediately.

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
    resp, r, err := apiClient.ProductFeedsApi.DeleteProductFeed(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.DeleteProductFeed``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteProductFeed`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.DeleteProductFeed`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteProductFeedRequest struct via the builder pattern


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


## DeleteProductFeedItem

> OkResponse DeleteProductFeedItem(ctx, id, listingId).Execute()

Remove one listing’s override from this feed.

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
    listingId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.DeleteProductFeedItem(context.Background(), id, listingId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.DeleteProductFeedItem``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteProductFeedItem`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.DeleteProductFeedItem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**listingId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteProductFeedItemRequest struct via the builder pattern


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


## GetProductFeed

> GetProductFeedResponse GetProductFeed(ctx, id).Execute()

One feed: its settings, URLs, store and domain, and when it was last fetched and by whom.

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
    resp, r, err := apiClient.ProductFeedsApi.GetProductFeed(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.GetProductFeed``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetProductFeed`: GetProductFeedResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.GetProductFeed`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProductFeedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetProductFeedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetProductFeedFetch

> GetProductFeedFetchResponse GetProductFeedFetch(ctx, id).Before(before).Limit(limit).Execute()

Who fetched the feed and when (90 days): the channel, status, served from copy or live, item count, size.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"
    openapiclient "./openapi"
)

func main() {
    id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    before := time.Now() // time.Time |  (optional)
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.GetProductFeedFetch(context.Background(), id).Before(before).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.GetProductFeedFetch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetProductFeedFetch`: GetProductFeedFetchResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.GetProductFeedFetch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProductFeedFetchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **before** | **time.Time** |  | 
 **limit** | **int32** |  | 

### Return type

**GetProductFeedFetchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetProductFeedIssue

> GetProductFeedIssueResponse GetProductFeedIssue(ctx, id).Code(code).Severity(severity).After(after).Limit(limit).Execute()

The feed’s flagged items one page at a time, by issue code and severity. Pass nextCursor back as after.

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
    code := "code_example" // string |  (optional)
    severity := "severity_example" // string |  (optional)
    after := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.GetProductFeedIssue(context.Background(), id).Code(code).Severity(severity).After(after).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.GetProductFeedIssue``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetProductFeedIssue`: GetProductFeedIssueResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.GetProductFeedIssue`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProductFeedIssueRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **code** | **string** |  | 
 **severity** | **string** |  | 
 **after** | **string** |  | 
 **limit** | **int32** |  | 

### Return type

**GetProductFeedIssueResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetProductFeedItem

> GetProductFeedItemResponse GetProductFeedItem(ctx, id).Execute()

The feed’s per-item overrides (title, GTIN, category, custom labels… for this feed only).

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
    resp, r, err := apiClient.ProductFeedsApi.GetProductFeedItem(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.GetProductFeedItem``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetProductFeedItem`: GetProductFeedItemResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.GetProductFeedItem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProductFeedItemRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetProductFeedItemResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetProductFeedPreview

> GetProductFeedPreviewResponse GetProductFeedPreview(ctx, id).Format(format).After(after).Limit(limit).Execute()

A page of the feed exactly as the channel reads it: every column per item, and the raw document text.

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
    format := "format_example" // string |  (optional)
    after := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.GetProductFeedPreview(context.Background(), id).Format(format).After(after).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.GetProductFeedPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetProductFeedPreview`: GetProductFeedPreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.GetProductFeedPreview`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProductFeedPreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **format** | **string** |  | 
 **after** | **string** |  | 
 **limit** | **int32** |  | 

### Return type

**GetProductFeedPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetProductFeedReport

> GetProductFeedReportResponse GetProductFeedReport(ctx, id).Execute()

Validate a feed: counts per issue, items with errors (held back) and warnings (sent, limited reach), sample items, store domain and currency.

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
    resp, r, err := apiClient.ProductFeedsApi.GetProductFeedReport(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.GetProductFeedReport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetProductFeedReport`: GetProductFeedReportResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.GetProductFeedReport`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetProductFeedReportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetProductFeedReportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListProductFeeds

> ListProductFeedsResponse ListProductFeeds(ctx).Execute()

List the store’s hosted product feeds (Google, Meta, TikTok, Pinterest, Bing, Snapchat, RSS/Atom, JSON, CSV) with their URLs and last-fetch stats.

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
    resp, r, err := apiClient.ProductFeedsApi.ListProductFeeds(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.ListProductFeeds``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListProductFeeds`: ListProductFeedsResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.ListProductFeeds`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListProductFeedsRequest struct via the builder pattern


### Return type

**ListProductFeedsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateProductFeed

> ListProductFeedsItem UpdateProductFeed(ctx, id).UpdateProductFeedRequest(updateProductFeedRequest).Execute()

Edit a feed: name, format, on/paused, which listings (filters), field mapping, currency and region, images, UTM, refresh schedule.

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
    updateProductFeedRequest := *openapiclient.NewUpdateProductFeedRequest() // UpdateProductFeedRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.UpdateProductFeed(context.Background(), id).UpdateProductFeedRequest(updateProductFeedRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.UpdateProductFeed``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateProductFeed`: ListProductFeedsItem
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.UpdateProductFeed`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateProductFeedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateProductFeedRequest** | **UpdateProductFeedRequest** |  | 

### Return type

**ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateProductFeedItem

> UpdateProductFeedItemResponse UpdateProductFeedItem(ctx, id, listingId).UpdateProductFeedItemRequest(updateProductFeedItemRequest).Execute()

Set one listing’s override in this feed (the listing itself is unchanged). All fields empty removes it.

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
    listingId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    updateProductFeedItemRequest := *openapiclient.NewUpdateProductFeedItemRequest() // UpdateProductFeedItemRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ProductFeedsApi.UpdateProductFeedItem(context.Background(), id, listingId).UpdateProductFeedItemRequest(updateProductFeedItemRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ProductFeedsApi.UpdateProductFeedItem``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateProductFeedItem`: UpdateProductFeedItemResponse
    fmt.Fprintf(os.Stdout, "Response from `ProductFeedsApi.UpdateProductFeedItem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**listingId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateProductFeedItemRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateProductFeedItemRequest** | **UpdateProductFeedItemRequest** |  | 

### Return type

**UpdateProductFeedItemResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

