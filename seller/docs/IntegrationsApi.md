# \IntegrationsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateCrmIntegration**](IntegrationsApi.md#CreateCrmIntegration) | **Post** /v1/crm/integrations | Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
[**CreateCrmIntegrationTest**](IntegrationsApi.md#CreateCrmIntegrationTest) | **Post** /v1/crm/integrations/{id}/test | Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
[**CreateDesignToolImport**](IntegrationsApi.md#CreateDesignToolImport) | **Post** /v1/design-tools/import | Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
[**CreateEmailProvider**](IntegrationsApi.md#CreateEmailProvider) | **Post** /v1/email-providers | Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
[**CreateEmailProviderTest**](IntegrationsApi.md#CreateEmailProviderTest) | **Post** /v1/email-providers/{id}/test | Send a real test email through the sender; the result is one sanitized line.
[**CreateEmailProviderWebhookUrl**](IntegrationsApi.md#CreateEmailProviderWebhookUrl) | **Post** /v1/email-providers/{id}/webhook-url | Make a new event webhook URL for the sender (the old one stops working). It is returned once.
[**CreateNotificationIntegration**](IntegrationsApi.md#CreateNotificationIntegration) | **Post** /v1/notification-integrations | Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
[**CreateNotificationIntegrationTest**](IntegrationsApi.md#CreateNotificationIntegrationTest) | **Post** /v1/notification-integrations/{id}/test | Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
[**CreateNotifyAction**](IntegrationsApi.md#CreateNotifyAction) | **Post** /v1/notify/actions | Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
[**CreatePrintMailCredential**](IntegrationsApi.md#CreatePrintMailCredential) | **Post** /v1/print-mail/credentials | Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
[**CreatePrintMailCredentialTest**](IntegrationsApi.md#CreatePrintMailCredentialTest) | **Post** /v1/print-mail/credentials/test | Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
[**CreatePrintMailCredentialTestById**](IntegrationsApi.md#CreatePrintMailCredentialTestById) | **Post** /v1/print-mail/credentials/{id}/test | Re-check a saved Lob or PostGrid key; the result is one sanitized line.
[**DeleteCrmIntegration**](IntegrationsApi.md#DeleteCrmIntegration) | **Delete** /v1/crm/integrations/{id} | Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
[**DeleteDesignTool**](IntegrationsApi.md#DeleteDesignTool) | **Delete** /v1/design-tools/{tool} | Disconnect Figma or Canva for the store.
[**DeleteEmailProvider**](IntegrationsApi.md#DeleteEmailProvider) | **Delete** /v1/email-providers/{id} | Disconnect an email sender. The next newest becomes the default.
[**DeleteNotificationIntegration**](IntegrationsApi.md#DeleteNotificationIntegration) | **Delete** /v1/notification-integrations/{id} | Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
[**DeletePrintMailCredential**](IntegrationsApi.md#DeletePrintMailCredential) | **Delete** /v1/print-mail/credentials/{id} | Remove a print and mail account.
[**GetDesignTool**](IntegrationsApi.md#GetDesignTool) | **Get** /v1/design-tools/{tool} | Whether Figma or Canva is connected for the store, and as whom. Never the token.
[**GetIntegration**](IntegrationsApi.md#GetIntegration) | **Get** /v1/integrations | Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
[**GetPrintMailEstimate**](IntegrationsApi.md#GetPrintMailEstimate) | **Get** /v1/print-mail/estimate | Estimate a printed lookbook send: pieces × the seller&#39;s own per-piece price, per format the account&#39;s provider prints.
[**ListCrmIntegrationLogs**](IntegrationsApi.md#ListCrmIntegrationLogs) | **Get** /v1/crm/integrations/{id}/logs | A CRM connection&#39;s delivery log, newest first, paged; filter by status.
[**ListCrmIntegrations**](IntegrationsApi.md#ListCrmIntegrations) | **Get** /v1/crm/integrations | The store&#39;s CRM connections: provider, name, sync settings, health. Secrets are redacted.
[**ListNotificationIntegrations**](IntegrationsApi.md#ListNotificationIntegrations) | **Get** /v1/notification-integrations | Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
[**ListPrintMailCredentials**](IntegrationsApi.md#ListPrintMailCredentials) | **Get** /v1/print-mail/credentials | The store&#39;s Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
[**UpdateCrmIntegration**](IntegrationsApi.md#UpdateCrmIntegration) | **Patch** /v1/crm/integrations/{id} | Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
[**UpdateDesignTool**](IntegrationsApi.md#UpdateDesignTool) | **Put** /v1/design-tools/{tool} | Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
[**UpdateEmailProvider**](IntegrationsApi.md#UpdateEmailProvider) | **Patch** /v1/email-providers/{id} | Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
[**UpdateNotificationIntegration**](IntegrationsApi.md#UpdateNotificationIntegration) | **Patch** /v1/notification-integrations/{id} | Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
[**UpdatePrintMailCredential**](IntegrationsApi.md#UpdatePrintMailCredential) | **Patch** /v1/print-mail/credentials/{id} | Change a print and mail account: label, return address, per-piece prices (cents per format).



## CreateCrmIntegration

> CreateCrmIntegrationResponse CreateCrmIntegration(ctx).CreateCrmIntegrationRequest(createCrmIntegrationRequest).Execute()

Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.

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
    createCrmIntegrationRequest := *openapiclient.NewCreateCrmIntegrationRequest("Provider_example", "Name_example") // CreateCrmIntegrationRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.CreateCrmIntegration(context.Background()).CreateCrmIntegrationRequest(createCrmIntegrationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateCrmIntegration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCrmIntegration`: CreateCrmIntegrationResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateCrmIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCrmIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCrmIntegrationRequest** | **CreateCrmIntegrationRequest** |  | 

### Return type

**CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCrmIntegrationTest

> CreateCrmIntegrationTestResponse CreateCrmIntegrationTest(ctx, id).Execute()

Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.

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
    resp, r, err := apiClient.IntegrationsApi.CreateCrmIntegrationTest(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateCrmIntegrationTest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCrmIntegrationTest`: CreateCrmIntegrationTestResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateCrmIntegrationTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCrmIntegrationTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCrmIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateDesignToolImport

> CreateDesignToolImportResponse CreateDesignToolImport(ctx).CreateDesignToolImportRequest(createDesignToolImportRequest).Execute()

Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.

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
    createDesignToolImportRequest := *openapiclient.NewCreateDesignToolImportRequest("Tool_example", "Use_example") // CreateDesignToolImportRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.CreateDesignToolImport(context.Background()).CreateDesignToolImportRequest(createDesignToolImportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateDesignToolImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateDesignToolImport`: CreateDesignToolImportResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateDesignToolImport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateDesignToolImportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createDesignToolImportRequest** | **CreateDesignToolImportRequest** |  | 

### Return type

**CreateDesignToolImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateEmailProvider

> CreateEmailProviderResponse CreateEmailProvider(ctx).CreateEmailProviderRequest(createEmailProviderRequest).Execute()

Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.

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
    createEmailProviderRequest := *openapiclient.NewCreateEmailProviderRequest("Provider_example", "FromEmail_example") // CreateEmailProviderRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.CreateEmailProvider(context.Background()).CreateEmailProviderRequest(createEmailProviderRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateEmailProvider``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateEmailProvider`: CreateEmailProviderResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateEmailProvider`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateEmailProviderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createEmailProviderRequest** | **CreateEmailProviderRequest** |  | 

### Return type

**CreateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateEmailProviderTest

> CreateEmailProviderTestResponse CreateEmailProviderTest(ctx, id).CreateEmailProviderTestRequest(createEmailProviderTestRequest).Execute()

Send a real test email through the sender; the result is one sanitized line.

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
    createEmailProviderTestRequest := *openapiclient.NewCreateEmailProviderTestRequest("To_example") // CreateEmailProviderTestRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.CreateEmailProviderTest(context.Background(), id).CreateEmailProviderTestRequest(createEmailProviderTestRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateEmailProviderTest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateEmailProviderTest`: CreateEmailProviderTestResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateEmailProviderTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateEmailProviderTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createEmailProviderTestRequest** | **CreateEmailProviderTestRequest** |  | 

### Return type

**CreateEmailProviderTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateEmailProviderWebhookUrl

> CreateEmailProviderWebhookUrlResponse CreateEmailProviderWebhookUrl(ctx, id).Execute()

Make a new event webhook URL for the sender (the old one stops working). It is returned once.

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
    resp, r, err := apiClient.IntegrationsApi.CreateEmailProviderWebhookUrl(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateEmailProviderWebhookUrl``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateEmailProviderWebhookUrl`: CreateEmailProviderWebhookUrlResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateEmailProviderWebhookUrl`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateEmailProviderWebhookUrlRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateEmailProviderWebhookUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateNotificationIntegration

> CreateNotificationIntegrationResponse CreateNotificationIntegration(ctx).CreateNotificationIntegrationRequest(createNotificationIntegrationRequest).Execute()

Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.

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
    createNotificationIntegrationRequest := *openapiclient.NewCreateNotificationIntegrationRequest("Provider_example", "Name_example") // CreateNotificationIntegrationRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.CreateNotificationIntegration(context.Background()).CreateNotificationIntegrationRequest(createNotificationIntegrationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateNotificationIntegration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateNotificationIntegration`: CreateNotificationIntegrationResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createNotificationIntegrationRequest** | **CreateNotificationIntegrationRequest** |  | 

### Return type

**CreateNotificationIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateNotificationIntegrationTest

> CreateNotificationIntegrationTestResponse CreateNotificationIntegrationTest(ctx, id).Execute()

Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.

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
    resp, r, err := apiClient.IntegrationsApi.CreateNotificationIntegrationTest(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateNotificationIntegrationTest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateNotificationIntegrationTest`: CreateNotificationIntegrationTestResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateNotificationIntegrationTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateNotificationIntegrationTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateNotificationIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateNotifyAction

> CreateNotifyActionResponse CreateNotifyAction(ctx).TokenObject(tokenObject).Execute()

Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).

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
    tokenObject := *openapiclient.NewTokenObject("Token_example") // TokenObject | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.CreateNotifyAction(context.Background()).TokenObject(tokenObject).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreateNotifyAction``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateNotifyAction`: CreateNotifyActionResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreateNotifyAction`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateNotifyActionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tokenObject** | **TokenObject** |  | 

### Return type

**CreateNotifyActionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePrintMailCredential

> CreatePrintMailCredentialResponse CreatePrintMailCredential(ctx).CreatePrintMailCredentialRequest(createPrintMailCredentialRequest).Execute()

Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.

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
    createPrintMailCredentialRequest := *openapiclient.NewCreatePrintMailCredentialRequest("Provider_example", "ApiKey_example") // CreatePrintMailCredentialRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.CreatePrintMailCredential(context.Background()).CreatePrintMailCredentialRequest(createPrintMailCredentialRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreatePrintMailCredential``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePrintMailCredential`: CreatePrintMailCredentialResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreatePrintMailCredential`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePrintMailCredentialRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPrintMailCredentialRequest** | **CreatePrintMailCredentialRequest** |  | 

### Return type

**CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePrintMailCredentialTest

> CreatePrintMailCredentialTestResponse CreatePrintMailCredentialTest(ctx).CreatePrintMailCredentialTestRequest(createPrintMailCredentialTestRequest).Execute()

Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.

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
    createPrintMailCredentialTestRequest := *openapiclient.NewCreatePrintMailCredentialTestRequest("Provider_example", "ApiKey_example") // CreatePrintMailCredentialTestRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.CreatePrintMailCredentialTest(context.Background()).CreatePrintMailCredentialTestRequest(createPrintMailCredentialTestRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreatePrintMailCredentialTest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePrintMailCredentialTest`: CreatePrintMailCredentialTestResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreatePrintMailCredentialTest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePrintMailCredentialTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPrintMailCredentialTestRequest** | **CreatePrintMailCredentialTestRequest** |  | 

### Return type

**CreatePrintMailCredentialTestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePrintMailCredentialTestById

> CreatePrintMailCredentialTestByIdResponse CreatePrintMailCredentialTestById(ctx, id).Execute()

Re-check a saved Lob or PostGrid key; the result is one sanitized line.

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
    resp, r, err := apiClient.IntegrationsApi.CreatePrintMailCredentialTestById(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.CreatePrintMailCredentialTestById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePrintMailCredentialTestById`: CreatePrintMailCredentialTestByIdResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.CreatePrintMailCredentialTestById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePrintMailCredentialTestByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreatePrintMailCredentialTestByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteCrmIntegration

> UpdateGroupBuyResponse DeleteCrmIntegration(ctx, id).Execute()

Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.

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
    resp, r, err := apiClient.IntegrationsApi.DeleteCrmIntegration(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.DeleteCrmIntegration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteCrmIntegration`: UpdateGroupBuyResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.DeleteCrmIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteCrmIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdateGroupBuyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteDesignTool

> UpdateGroupBuyResponse DeleteDesignTool(ctx, tool).Execute()

Disconnect Figma or Canva for the store.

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
    tool := "tool_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.DeleteDesignTool(context.Background(), tool).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.DeleteDesignTool``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteDesignTool`: UpdateGroupBuyResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.DeleteDesignTool`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**tool** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteDesignToolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdateGroupBuyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteEmailProvider

> UpdateGroupBuyResponse DeleteEmailProvider(ctx, id).Execute()

Disconnect an email sender. The next newest becomes the default.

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
    resp, r, err := apiClient.IntegrationsApi.DeleteEmailProvider(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.DeleteEmailProvider``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteEmailProvider`: UpdateGroupBuyResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.DeleteEmailProvider`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteEmailProviderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdateGroupBuyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteNotificationIntegration

> OkResponse DeleteNotificationIntegration(ctx, id).Execute()

Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.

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
    resp, r, err := apiClient.IntegrationsApi.DeleteNotificationIntegration(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.DeleteNotificationIntegration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteNotificationIntegration`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.DeleteNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteNotificationIntegrationRequest struct via the builder pattern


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


## DeletePrintMailCredential

> UpdateGroupBuyResponse DeletePrintMailCredential(ctx, id).Execute()

Remove a print and mail account.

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
    resp, r, err := apiClient.IntegrationsApi.DeletePrintMailCredential(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.DeletePrintMailCredential``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeletePrintMailCredential`: UpdateGroupBuyResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.DeletePrintMailCredential`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeletePrintMailCredentialRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdateGroupBuyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetDesignTool

> GetDesignToolResponse GetDesignTool(ctx, tool).Execute()

Whether Figma or Canva is connected for the store, and as whom. Never the token.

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
    tool := "tool_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.GetDesignTool(context.Background(), tool).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.GetDesignTool``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetDesignTool`: GetDesignToolResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.GetDesignTool`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**tool** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetDesignToolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetDesignToolResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetIntegration

> GetIntegrationResponse GetIntegration(ctx).Execute()

Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.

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
    resp, r, err := apiClient.IntegrationsApi.GetIntegration(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.GetIntegration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetIntegration`: GetIntegrationResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.GetIntegration`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetIntegrationRequest struct via the builder pattern


### Return type

**GetIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPrintMailEstimate

> GetPrintMailEstimateResponse GetPrintMailEstimate(ctx).LookbookId(lookbookId).Count(count).CredentialId(credentialId).Format(format).Execute()

Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.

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
    lookbookId := "lookbookId_example" // string | 
    count := float32(8.14) // float32 | 
    credentialId := "credentialId_example" // string |  (optional)
    format := "format_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.GetPrintMailEstimate(context.Background()).LookbookId(lookbookId).Count(count).CredentialId(credentialId).Format(format).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.GetPrintMailEstimate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPrintMailEstimate`: GetPrintMailEstimateResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.GetPrintMailEstimate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetPrintMailEstimateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **lookbookId** | **string** |  | 
 **count** | **float32** |  | 
 **credentialId** | **string** |  | 
 **format** | **string** |  | 

### Return type

**GetPrintMailEstimateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCrmIntegrationLogs

> ListCrmIntegrationLogsResponse ListCrmIntegrationLogs(ctx, id).Page(page).PageSize(pageSize).Status(status).Execute()

A CRM connection's delivery log, newest first, paged; filter by status.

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
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)
    status := "status_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.ListCrmIntegrationLogs(context.Background(), id).Page(page).PageSize(pageSize).Status(status).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.ListCrmIntegrationLogs``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCrmIntegrationLogs`: ListCrmIntegrationLogsResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.ListCrmIntegrationLogs`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCrmIntegrationLogsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 
 **status** | **string** |  | 

### Return type

**ListCrmIntegrationLogsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCrmIntegrations

> ListCrmIntegrationsResponse ListCrmIntegrations(ctx).Execute()

The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.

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
    resp, r, err := apiClient.IntegrationsApi.ListCrmIntegrations(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.ListCrmIntegrations``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCrmIntegrations`: ListCrmIntegrationsResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.ListCrmIntegrations`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCrmIntegrationsRequest struct via the builder pattern


### Return type

**ListCrmIntegrationsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListNotificationIntegrations

> ListNotificationIntegrationsResponse ListNotificationIntegrations(ctx).Execute()

Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.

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
    resp, r, err := apiClient.IntegrationsApi.ListNotificationIntegrations(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.ListNotificationIntegrations``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListNotificationIntegrations`: ListNotificationIntegrationsResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.ListNotificationIntegrations`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListNotificationIntegrationsRequest struct via the builder pattern


### Return type

**ListNotificationIntegrationsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListPrintMailCredentials

> ListPrintMailCredentialsResponse ListPrintMailCredentials(ctx).Execute()

The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.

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
    resp, r, err := apiClient.IntegrationsApi.ListPrintMailCredentials(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.ListPrintMailCredentials``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListPrintMailCredentials`: ListPrintMailCredentialsResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.ListPrintMailCredentials`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListPrintMailCredentialsRequest struct via the builder pattern


### Return type

**ListPrintMailCredentialsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateCrmIntegration

> CreateCrmIntegrationResponse UpdateCrmIntegration(ctx, id).UpdateCrmIntegrationRequest(updateCrmIntegrationRequest).Execute()

Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.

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
    updateCrmIntegrationRequest := *openapiclient.NewUpdateCrmIntegrationRequest() // UpdateCrmIntegrationRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.UpdateCrmIntegration(context.Background(), id).UpdateCrmIntegrationRequest(updateCrmIntegrationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.UpdateCrmIntegration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateCrmIntegration`: CreateCrmIntegrationResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.UpdateCrmIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateCrmIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateCrmIntegrationRequest** | **UpdateCrmIntegrationRequest** |  | 

### Return type

**CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateDesignTool

> UpdateDesignToolResponse UpdateDesignTool(ctx, tool).TokenObject(tokenObject).Execute()

Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).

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
    tool := "tool_example" // string | 
    tokenObject := *openapiclient.NewTokenObject("Token_example") // TokenObject |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.UpdateDesignTool(context.Background(), tool).TokenObject(tokenObject).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.UpdateDesignTool``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateDesignTool`: UpdateDesignToolResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.UpdateDesignTool`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**tool** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateDesignToolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **tokenObject** | **TokenObject** |  | 

### Return type

**UpdateDesignToolResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateEmailProvider

> UpdateEmailProviderResponse UpdateEmailProvider(ctx, id).UpdateEmailProviderRequest(updateEmailProviderRequest).Execute()

Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.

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
    updateEmailProviderRequest := *openapiclient.NewUpdateEmailProviderRequest() // UpdateEmailProviderRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.UpdateEmailProvider(context.Background(), id).UpdateEmailProviderRequest(updateEmailProviderRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.UpdateEmailProvider``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateEmailProvider`: UpdateEmailProviderResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.UpdateEmailProvider`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateEmailProviderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateEmailProviderRequest** | **UpdateEmailProviderRequest** |  | 

### Return type

**UpdateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateNotificationIntegration

> OkResponse UpdateNotificationIntegration(ctx, id).UpdateNotificationIntegrationRequest(updateNotificationIntegrationRequest).Execute()

Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.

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
    updateNotificationIntegrationRequest := *openapiclient.NewUpdateNotificationIntegrationRequest() // UpdateNotificationIntegrationRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.UpdateNotificationIntegration(context.Background(), id).UpdateNotificationIntegrationRequest(updateNotificationIntegrationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.UpdateNotificationIntegration``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateNotificationIntegration`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.UpdateNotificationIntegration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateNotificationIntegrationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateNotificationIntegrationRequest** | **UpdateNotificationIntegrationRequest** |  | 

### Return type

**OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePrintMailCredential

> CreatePrintMailCredentialResponse UpdatePrintMailCredential(ctx, id).UpdatePrintMailCredentialRequest(updatePrintMailCredentialRequest).Execute()

Change a print and mail account: label, return address, per-piece prices (cents per format).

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
    updatePrintMailCredentialRequest := *openapiclient.NewUpdatePrintMailCredentialRequest() // UpdatePrintMailCredentialRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.IntegrationsApi.UpdatePrintMailCredential(context.Background(), id).UpdatePrintMailCredentialRequest(updatePrintMailCredentialRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `IntegrationsApi.UpdatePrintMailCredential``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePrintMailCredential`: CreatePrintMailCredentialResponse
    fmt.Fprintf(os.Stdout, "Response from `IntegrationsApi.UpdatePrintMailCredential`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePrintMailCredentialRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePrintMailCredentialRequest** | **UpdatePrintMailCredentialRequest** |  | 

### Return type

**CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

