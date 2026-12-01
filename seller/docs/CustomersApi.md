# \CustomersApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateCustomerBulkDelete**](CustomersApi.md#CreateCustomerBulkDelete) | **Post** /v1/customers/bulk-delete | Bulk blocklist customer handles.
[**CreateCustomerBulkExport**](CustomersApi.md#CreateCustomerBulkExport) | **Post** /v1/customers/bulk-export | Bulk export aggregated customers as CSV.
[**CreateCustomerRefreshProfile**](CustomersApi.md#CreateCustomerRefreshProfile) | **Post** /v1/customers/{handle}/refresh-profile | Queue a fresh read of a customer&#39;s buyer profiles on every platform they ordered on.
[**CreateCustomerSendCoupon**](CustomersApi.md#CreateCustomerSendCoupon) | **Post** /v1/customers/{handle}/send-coupon | Make a single-use coupon for a customer (a quick % off, or a copy of one of your codes) and send it in the buyer&#39;s thread.
[**CreateLoyaltyAirdropCancel**](CustomersApi.md#CreateLoyaltyAirdropCancel) | **Post** /v1/loyalty/airdrops/{id}/cancel | Cancel a queued or failed airdrop (one already sent is the member’s).
[**CreateLoyaltyAirdropCheck**](CustomersApi.md#CreateLoyaltyAirdropCheck) | **Post** /v1/loyalty/airdrops/{id}/check | Read a submitted airdrop’s receipt again now.
[**CreateLoyaltyAirdropPrepare**](CustomersApi.md#CreateLoyaltyAirdropPrepare) | **Post** /v1/loyalty/airdrops/{id}/prepare | The mint transaction for your launch owner wallet to send: chain, from, to (your launch contract) and calldata, to the member’s verified wallet. Refused airdrop_not_sendable with a reason when it cannot be built.
[**CreateLoyaltyAirdropSubmit**](CustomersApi.md#CreateLoyaltyAirdropSubmit) | **Post** /v1/loyalty/airdrops/{id}/submit | Record the hash your wallet broadcast; Crossly reads the receipt (now, then on a schedule) and marks it sent or failed.
[**CreateLoyaltyProgramInvite**](CustomersApi.md#CreateLoyaltyProgramInvite) | **Post** /v1/loyalty/program/invite | Invite Crossly buyers to your loyalty program by user id (up to 500); returns how many were newly invited.
[**CreateLoyaltyProgramMemberOverride**](CustomersApi.md#CreateLoyaltyProgramMemberOverride) | **Post** /v1/loyalty/program/members/{id}/override | Pin a member to a tier (tierId null clears the pin), with a reason.
[**CreateLoyaltyProgramMemberPoint**](CustomersApi.md#CreateLoyaltyProgramMemberPoint) | **Post** /v1/loyalty/program/members/{id}/points | Give a member points by hand (Idempotency-Key required: the same key awards once). Fires loyalty.points_awarded.
[**CreateLoyaltyTier**](CustomersApi.md#CreateLoyaltyTier) | **Post** /v1/loyalty/tiers | Add a tier: name, look, threshold and typed perks (% off, free shipping, early access, members-only listings, wholesale access, token gates, airdrops, Bucks, World items, event tickets, …).
[**CreateStoreCredit**](CustomersApi.md#CreateStoreCredit) | **Post** /v1/store-credit | Issue store credit to a buyer who has bought from you: amountCents, reason (goodwill, return, loyalty_reward, gift_card), an optional note and expiry (else the store policy). Idempotency-Key makes a retry issue once.
[**CreateStoreCreditAccountAdjust**](CustomersApi.md#CreateStoreCreditAccountAdjust) | **Post** /v1/store-credit/accounts/{id}/adjust | Adjust a store credit balance up or down (deltaCents, never below 0) with a note. Idempotency-Key makes a retry apply once.
[**DeleteLoyaltyReward**](CustomersApi.md#DeleteLoyaltyReward) | **Delete** /v1/loyalty/rewards/{rewardId} | Take a reward off the shelf. Perks already redeemed stay with their buyers.
[**DeleteLoyaltyTier**](CustomersApi.md#DeleteLoyaltyTier) | **Delete** /v1/loyalty/tiers/{id} | Delete a tier; its members are re-evaluated.
[**GetCustomer**](CustomersApi.md#GetCustomer) | **Get** /v1/customers/{handle} | Get one customer: recent 50 orders, buyer profiles per platform, and stats over all of their orders.
[**GetCustomerNote**](CustomersApi.md#GetCustomerNote) | **Get** /v1/customers/{handle}/notes | Your private notes on a customer (empty when none). Works before their first order.
[**GetCustomerResolve**](CustomersApi.md#GetCustomerResolve) | **Get** /v1/customers/resolve | The buyer panel for one buyer handle: lifetime orders and spend across platforms, returns, disputes, last order, loyalty tier and points, open offers, notes and VIP / Problem flags.
[**GetLoyaltyAirdrop**](CustomersApi.md#GetLoyaltyAirdrop) | **Get** /v1/loyalty/airdrops/{id} | One loyalty NFT airdrop: member, collection, recipient wallet, transaction hash and status.
[**GetLoyaltyClub**](CustomersApi.md#GetLoyaltyClub) | **Get** /v1/loyalty/club | Your loyalty club: tiers and how many members are in each.
[**GetLoyaltyProgram**](CustomersApi.md#GetLoyaltyProgram) | **Get** /v1/loyalty/program | Your loyalty program: qualification (spend, orders, points), window, joining, downgrade and grace, and its tiers with typed perks.
[**GetLoyaltyProgramMember**](CustomersApi.md#GetLoyaltyProgramMember) | **Get** /v1/loyalty/program/members/{id} | One member: standing, tier, progress, perks held, history and any override.
[**GetStoreCreditAccount**](CustomersApi.md#GetStoreCreditAccount) | **Get** /v1/store-credit/accounts/{id} | One buyer’s store credit account with its entry history: issued, spent at checkout, returned on refunds, expired and adjusted.
[**GetStoreCreditCustomer**](CustomersApi.md#GetStoreCreditCustomer) | **Get** /v1/store-credit/customers/{buyerId} | A customer’s store credit account at your store, or null when they hold none.
[**GetStoreCreditCustomerByHandle**](CustomersApi.md#GetStoreCreditCustomerByHandle) | **Get** /v1/store-credit/customers/by-handle/{handle} | The Crossly buyer behind a customer handle (from your Crossly orders under it) and their store credit account; nulls when the handle has no single Crossly buyer.
[**GetStoreCreditPolicy**](CustomersApi.md#GetStoreCreditPolicy) | **Get** /v1/store-credit/policy | Your store credit policy: how many days newly issued credit lasts (null &#x3D; never expires) and the bonus on returns refunded as credit (basis points).
[**ListCustomers**](CustomersApi.md#ListCustomers) | **Get** /v1/customers | List aggregated customers (group-by lower(buyer_username)), each with its best avatar, display name and star rating.
[**ListLoyaltyAirdrops**](CustomersApi.md#ListLoyaltyAirdrops) | **Get** /v1/loyalty/airdrops | NFT airdrops your loyalty tiers earned members: queued to send, submitted (waiting on the receipt), sent, failed (with why) or cancelled.
[**ListLoyaltyMembers**](CustomersApi.md#ListLoyaltyMembers) | **Get** /v1/loyalty/members | Your loyalty club’s members, by spend with you.
[**ListLoyaltyProgramInviteCandidates**](CustomersApi.md#ListLoyaltyProgramInviteCandidates) | **Get** /v1/loyalty/program/invite-candidates | Crossly buyers who bought from you and are not loyalty members yet (q searches by name): who you can invite.
[**ListLoyaltyProgramMemberPoints**](CustomersApi.md#ListLoyaltyProgramMemberPoints) | **Get** /v1/loyalty/program/members/{id}/points | A member’s points history: purchases, hunts, event check-ins, photo reviews, group buys, manual grants and redeemed rewards.
[**ListLoyaltyProgramMembers**](CustomersApi.md#ListLoyaltyProgramMembers) | **Get** /v1/loyalty/program/members | Your loyalty members with tier, standing, grace and overrides; search, tier, status and sort filters.
[**ListLoyaltyRewards**](CustomersApi.md#ListLoyaltyRewards) | **Get** /v1/loyalty/rewards | Your loyalty rewards shelf: typed perks members buy with points, each with its cost, stock left, per-member limit and how many were redeemed.
[**ListStoreCredit**](CustomersApi.md#ListStoreCredit) | **Get** /v1/store-credit | Your store’s buyers with store credit: balance, the soonest expiry, newest movement; biggest balance first. &#x60;meta.totalCents&#x60; is the credit outstanding.
[**UpdateCustomerFlag**](CustomersApi.md#UpdateCustomerFlag) | **Put** /v1/customers/{handle}/flags | Flag a customer VIP and/or Problem buyer (one flag covers them on every marketplace).
[**UpdateCustomerNote**](CustomersApi.md#UpdateCustomerNote) | **Put** /v1/customers/{handle}/notes | Save your private notes on a customer (an empty string clears them).
[**UpdateLoyaltyClub**](CustomersApi.md#UpdateLoyaltyClub) | **Put** /v1/loyalty/club | Create or update your loyalty club: name, on/off, and up to 6 spend tiers each with a discount (≤ 30%) and perks.
[**UpdateLoyaltyProgram**](CustomersApi.md#UpdateLoyaltyProgram) | **Put** /v1/loyalty/program | Create or update your loyalty program settings.
[**UpdateLoyaltyReward**](CustomersApi.md#UpdateLoyaltyReward) | **Put** /v1/loyalty/rewards | Replace the rewards shelf (up to 50 rewards). A price perk (% off, $ off, free shipping) is redeemed as a single-use code.
[**UpdateLoyaltyRewardByRewardId**](CustomersApi.md#UpdateLoyaltyRewardByRewardId) | **Put** /v1/loyalty/rewards/{rewardId} | Add a reward to the shelf, or replace the one with this id.
[**UpdateLoyaltyTier**](CustomersApi.md#UpdateLoyaltyTier) | **Put** /v1/loyalty/tiers/{id} | Replace a tier. Members holding it get the edited perks.
[**UpdateStoreCreditPolicy**](CustomersApi.md#UpdateStoreCreditPolicy) | **Put** /v1/store-credit/policy | Replace the store credit policy: expiryDays (1-3650 or null) and returnBonusBps (0-5000). Applies to credit issued from now on.



## CreateCustomerBulkDelete

> CreateCustomerBulkDeleteResponse CreateCustomerBulkDelete(ctx).CreateCustomerBulkDeleteRequest(createCustomerBulkDeleteRequest).Execute()

Bulk blocklist customer handles.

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
    createCustomerBulkDeleteRequest := *openapiclient.NewCreateCustomerBulkDeleteRequest([]string{"Handles_example"}) // CreateCustomerBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.CreateCustomerBulkDelete(context.Background()).CreateCustomerBulkDeleteRequest(createCustomerBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateCustomerBulkDelete``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCustomerBulkDelete`: CreateCustomerBulkDeleteResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateCustomerBulkDelete`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCustomerBulkDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCustomerBulkDeleteRequest** | **CreateCustomerBulkDeleteRequest** |  | 

### Return type

**CreateCustomerBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCustomerBulkExport

> string CreateCustomerBulkExport(ctx).CreateCustomerBulkDeleteRequest(createCustomerBulkDeleteRequest).Execute()

Bulk export aggregated customers as CSV.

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
    createCustomerBulkDeleteRequest := *openapiclient.NewCreateCustomerBulkDeleteRequest([]string{"Handles_example"}) // CreateCustomerBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.CreateCustomerBulkExport(context.Background()).CreateCustomerBulkDeleteRequest(createCustomerBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateCustomerBulkExport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCustomerBulkExport`: string
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateCustomerBulkExport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCustomerBulkExportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCustomerBulkDeleteRequest** | **CreateCustomerBulkDeleteRequest** |  | 

### Return type

**string**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: text/csv, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCustomerRefreshProfile

> CreateCustomerRefreshProfileResponse CreateCustomerRefreshProfile(ctx, handle).Execute()

Queue a fresh read of a customer's buyer profiles on every platform they ordered on.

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
    handle := "handle_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.CreateCustomerRefreshProfile(context.Background(), handle).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateCustomerRefreshProfile``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCustomerRefreshProfile`: CreateCustomerRefreshProfileResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateCustomerRefreshProfile`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCustomerRefreshProfileRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCustomerRefreshProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCustomerSendCoupon

> CreateCustomerSendCouponResponse CreateCustomerSendCoupon(ctx, handle).CreateCustomerSendCouponRequest(createCustomerSendCouponRequest).Execute()

Make a single-use coupon for a customer (a quick % off, or a copy of one of your codes) and send it in the buyer's thread.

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
    handle := "handle_example" // string | 
    createCustomerSendCouponRequest := *openapiclient.NewCreateCustomerSendCouponRequest() // CreateCustomerSendCouponRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.CreateCustomerSendCoupon(context.Background(), handle).CreateCustomerSendCouponRequest(createCustomerSendCouponRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateCustomerSendCoupon``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCustomerSendCoupon`: CreateCustomerSendCouponResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateCustomerSendCoupon`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCustomerSendCouponRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCustomerSendCouponRequest** | **CreateCustomerSendCouponRequest** |  | 

### Return type

**CreateCustomerSendCouponResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLoyaltyAirdropCancel

> LoyaltyAirdropResponse CreateLoyaltyAirdropCancel(ctx, id).Execute()

Cancel a queued or failed airdrop (one already sent is the member’s).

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
    resp, r, err := apiClient.CustomersApi.CreateLoyaltyAirdropCancel(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateLoyaltyAirdropCancel``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLoyaltyAirdropCancel`: LoyaltyAirdropResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateLoyaltyAirdropCancel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLoyaltyAirdropCancelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**LoyaltyAirdropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLoyaltyAirdropCheck

> LoyaltyAirdropResponse CreateLoyaltyAirdropCheck(ctx, id).Execute()

Read a submitted airdrop’s receipt again now.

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
    resp, r, err := apiClient.CustomersApi.CreateLoyaltyAirdropCheck(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateLoyaltyAirdropCheck``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLoyaltyAirdropCheck`: LoyaltyAirdropResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateLoyaltyAirdropCheck`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLoyaltyAirdropCheckRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**LoyaltyAirdropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLoyaltyAirdropPrepare

> CreateLoyaltyAirdropPrepareResponse CreateLoyaltyAirdropPrepare(ctx, id).Execute()

The mint transaction for your launch owner wallet to send: chain, from, to (your launch contract) and calldata, to the member’s verified wallet. Refused airdrop_not_sendable with a reason when it cannot be built.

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
    resp, r, err := apiClient.CustomersApi.CreateLoyaltyAirdropPrepare(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateLoyaltyAirdropPrepare``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLoyaltyAirdropPrepare`: CreateLoyaltyAirdropPrepareResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateLoyaltyAirdropPrepare`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLoyaltyAirdropPrepareRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateLoyaltyAirdropPrepareResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLoyaltyAirdropSubmit

> LoyaltyAirdropResponse CreateLoyaltyAirdropSubmit(ctx, id).CreateLoyaltyAirdropSubmitRequest(createLoyaltyAirdropSubmitRequest).Execute()

Record the hash your wallet broadcast; Crossly reads the receipt (now, then on a schedule) and marks it sent or failed.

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
    createLoyaltyAirdropSubmitRequest := *openapiclient.NewCreateLoyaltyAirdropSubmitRequest() // CreateLoyaltyAirdropSubmitRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.CreateLoyaltyAirdropSubmit(context.Background(), id).CreateLoyaltyAirdropSubmitRequest(createLoyaltyAirdropSubmitRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateLoyaltyAirdropSubmit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLoyaltyAirdropSubmit`: LoyaltyAirdropResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateLoyaltyAirdropSubmit`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLoyaltyAirdropSubmitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createLoyaltyAirdropSubmitRequest** | **CreateLoyaltyAirdropSubmitRequest** |  | 

### Return type

**LoyaltyAirdropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLoyaltyProgramInvite

> CreateLoyaltyProgramInviteResponse CreateLoyaltyProgramInvite(ctx).CreateLoyaltyProgramInviteRequest(createLoyaltyProgramInviteRequest).Execute()

Invite Crossly buyers to your loyalty program by user id (up to 500); returns how many were newly invited.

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
    createLoyaltyProgramInviteRequest := *openapiclient.NewCreateLoyaltyProgramInviteRequest([]string{"BuyerUserIds_example"}) // CreateLoyaltyProgramInviteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.CreateLoyaltyProgramInvite(context.Background()).CreateLoyaltyProgramInviteRequest(createLoyaltyProgramInviteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateLoyaltyProgramInvite``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLoyaltyProgramInvite`: CreateLoyaltyProgramInviteResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateLoyaltyProgramInvite`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateLoyaltyProgramInviteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLoyaltyProgramInviteRequest** | **CreateLoyaltyProgramInviteRequest** |  | 

### Return type

**CreateLoyaltyProgramInviteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLoyaltyProgramMemberOverride

> GetLoyaltyProgramMemberResponse CreateLoyaltyProgramMemberOverride(ctx, id).CreateLoyaltyProgramMemberOverrideRequest(createLoyaltyProgramMemberOverrideRequest).Execute()

Pin a member to a tier (tierId null clears the pin), with a reason.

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
    createLoyaltyProgramMemberOverrideRequest := *openapiclient.NewCreateLoyaltyProgramMemberOverrideRequest("TierId_example") // CreateLoyaltyProgramMemberOverrideRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.CreateLoyaltyProgramMemberOverride(context.Background(), id).CreateLoyaltyProgramMemberOverrideRequest(createLoyaltyProgramMemberOverrideRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateLoyaltyProgramMemberOverride``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLoyaltyProgramMemberOverride`: GetLoyaltyProgramMemberResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateLoyaltyProgramMemberOverride`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLoyaltyProgramMemberOverrideRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createLoyaltyProgramMemberOverrideRequest** | **CreateLoyaltyProgramMemberOverrideRequest** |  | 

### Return type

**GetLoyaltyProgramMemberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLoyaltyProgramMemberPoint

> CreateLoyaltyProgramMemberPointResponse CreateLoyaltyProgramMemberPoint(ctx, id).CreateLoyaltyProgramMemberPointRequest(createLoyaltyProgramMemberPointRequest).Execute()

Give a member points by hand (Idempotency-Key required: the same key awards once). Fires loyalty.points_awarded.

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
    createLoyaltyProgramMemberPointRequest := *openapiclient.NewCreateLoyaltyProgramMemberPointRequest(float32(123)) // CreateLoyaltyProgramMemberPointRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.CreateLoyaltyProgramMemberPoint(context.Background(), id).CreateLoyaltyProgramMemberPointRequest(createLoyaltyProgramMemberPointRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateLoyaltyProgramMemberPoint``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLoyaltyProgramMemberPoint`: CreateLoyaltyProgramMemberPointResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateLoyaltyProgramMemberPoint`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLoyaltyProgramMemberPointRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createLoyaltyProgramMemberPointRequest** | **CreateLoyaltyProgramMemberPointRequest** |  | 

### Return type

**CreateLoyaltyProgramMemberPointResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLoyaltyTier

> CreateLoyaltyTierResponse CreateLoyaltyTier(ctx).Execute()

Add a tier: name, look, threshold and typed perks (% off, free shipping, early access, members-only listings, wholesale access, token gates, airdrops, Bucks, World items, event tickets, …).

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
    resp, r, err := apiClient.CustomersApi.CreateLoyaltyTier(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateLoyaltyTier``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLoyaltyTier`: CreateLoyaltyTierResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateLoyaltyTier`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLoyaltyTierRequest struct via the builder pattern


### Return type

**CreateLoyaltyTierResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStoreCredit

> CreateStoreCreditResponse CreateStoreCredit(ctx).Execute()

Issue store credit to a buyer who has bought from you: amountCents, reason (goodwill, return, loyalty_reward, gift_card), an optional note and expiry (else the store policy). Idempotency-Key makes a retry issue once.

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
    resp, r, err := apiClient.CustomersApi.CreateStoreCredit(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateStoreCredit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStoreCredit`: CreateStoreCreditResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateStoreCredit`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStoreCreditRequest struct via the builder pattern


### Return type

**CreateStoreCreditResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStoreCreditAccountAdjust

> CreateStoreCreditResponse CreateStoreCreditAccountAdjust(ctx, id).Execute()

Adjust a store credit balance up or down (deltaCents, never below 0) with a note. Idempotency-Key makes a retry apply once.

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
    resp, r, err := apiClient.CustomersApi.CreateStoreCreditAccountAdjust(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.CreateStoreCreditAccountAdjust``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStoreCreditAccountAdjust`: CreateStoreCreditResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.CreateStoreCreditAccountAdjust`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStoreCreditAccountAdjustRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateStoreCreditResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteLoyaltyReward

> DeleteLiveClipResponse DeleteLoyaltyReward(ctx, rewardId).Execute()

Take a reward off the shelf. Perks already redeemed stay with their buyers.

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
    rewardId := "rewardId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.DeleteLoyaltyReward(context.Background(), rewardId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.DeleteLoyaltyReward``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteLoyaltyReward`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.DeleteLoyaltyReward`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**rewardId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLoyaltyRewardRequest struct via the builder pattern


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


## DeleteLoyaltyTier

> DeleteLiveClipResponse DeleteLoyaltyTier(ctx, id).Execute()

Delete a tier; its members are re-evaluated.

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
    resp, r, err := apiClient.CustomersApi.DeleteLoyaltyTier(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.DeleteLoyaltyTier``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteLoyaltyTier`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.DeleteLoyaltyTier`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLoyaltyTierRequest struct via the builder pattern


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


## GetCustomer

> GetCustomerResponse GetCustomer(ctx, handle).Execute()

Get one customer: recent 50 orders, buyer profiles per platform, and stats over all of their orders.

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
    handle := "handle_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.GetCustomer(context.Background(), handle).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetCustomer``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCustomer`: GetCustomerResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetCustomer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCustomerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetCustomerResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCustomerNote

> GetCustomerNoteResponse GetCustomerNote(ctx, handle).Execute()

Your private notes on a customer (empty when none). Works before their first order.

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
    handle := "handle_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.GetCustomerNote(context.Background(), handle).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetCustomerNote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCustomerNote`: GetCustomerNoteResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetCustomerNote`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCustomerNoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetCustomerNoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCustomerResolve

> GetCustomerResolveResponse GetCustomerResolve(ctx).Handle(handle).Platform(platform).Execute()

The buyer panel for one buyer handle: lifetime orders and spend across platforms, returns, disputes, last order, loyalty tier and points, open offers, notes and VIP / Problem flags.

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
    handle := "handle_example" // string | 
    platform := "platform_example" // string | The platform the buyer is on in this thread / order. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.GetCustomerResolve(context.Background()).Handle(handle).Platform(platform).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetCustomerResolve``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCustomerResolve`: GetCustomerResolveResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetCustomerResolve`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetCustomerResolveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **string** |  | 
 **platform** | **string** | The platform the buyer is on in this thread / order. | 

### Return type

**GetCustomerResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLoyaltyAirdrop

> LoyaltyAirdropResponse GetLoyaltyAirdrop(ctx, id).Execute()

One loyalty NFT airdrop: member, collection, recipient wallet, transaction hash and status.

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
    resp, r, err := apiClient.CustomersApi.GetLoyaltyAirdrop(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetLoyaltyAirdrop``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLoyaltyAirdrop`: LoyaltyAirdropResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetLoyaltyAirdrop`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLoyaltyAirdropRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**LoyaltyAirdropResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLoyaltyClub

> GetLoyaltyClubResponse GetLoyaltyClub(ctx).Execute()

Your loyalty club: tiers and how many members are in each.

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
    resp, r, err := apiClient.CustomersApi.GetLoyaltyClub(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetLoyaltyClub``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLoyaltyClub`: GetLoyaltyClubResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetLoyaltyClub`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetLoyaltyClubRequest struct via the builder pattern


### Return type

**GetLoyaltyClubResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLoyaltyProgram

> GetLoyaltyProgramResponse GetLoyaltyProgram(ctx).Execute()

Your loyalty program: qualification (spend, orders, points), window, joining, downgrade and grace, and its tiers with typed perks.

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
    resp, r, err := apiClient.CustomersApi.GetLoyaltyProgram(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetLoyaltyProgram``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLoyaltyProgram`: GetLoyaltyProgramResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetLoyaltyProgram`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetLoyaltyProgramRequest struct via the builder pattern


### Return type

**GetLoyaltyProgramResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLoyaltyProgramMember

> GetLoyaltyProgramMemberResponse GetLoyaltyProgramMember(ctx, id).Execute()

One member: standing, tier, progress, perks held, history and any override.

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
    resp, r, err := apiClient.CustomersApi.GetLoyaltyProgramMember(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetLoyaltyProgramMember``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLoyaltyProgramMember`: GetLoyaltyProgramMemberResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetLoyaltyProgramMember`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLoyaltyProgramMemberRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetLoyaltyProgramMemberResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStoreCreditAccount

> GetStoreCreditAccountResponse GetStoreCreditAccount(ctx, id).Execute()

One buyer’s store credit account with its entry history: issued, spent at checkout, returned on refunds, expired and adjusted.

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
    resp, r, err := apiClient.CustomersApi.GetStoreCreditAccount(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetStoreCreditAccount``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStoreCreditAccount`: GetStoreCreditAccountResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetStoreCreditAccount`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetStoreCreditAccountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetStoreCreditAccountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStoreCreditCustomer

> GetStoreCreditCustomerResponse GetStoreCreditCustomer(ctx, buyerId).Execute()

A customer’s store credit account at your store, or null when they hold none.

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
    buyerId := "buyerId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.GetStoreCreditCustomer(context.Background(), buyerId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetStoreCreditCustomer``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStoreCreditCustomer`: GetStoreCreditCustomerResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetStoreCreditCustomer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**buyerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetStoreCreditCustomerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetStoreCreditCustomerResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStoreCreditCustomerByHandle

> GetStoreCreditCustomerByHandleResponse GetStoreCreditCustomerByHandle(ctx, handle).Execute()

The Crossly buyer behind a customer handle (from your Crossly orders under it) and their store credit account; nulls when the handle has no single Crossly buyer.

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
    handle := "handle_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.GetStoreCreditCustomerByHandle(context.Background(), handle).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetStoreCreditCustomerByHandle``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStoreCreditCustomerByHandle`: GetStoreCreditCustomerByHandleResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetStoreCreditCustomerByHandle`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetStoreCreditCustomerByHandleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetStoreCreditCustomerByHandleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStoreCreditPolicy

> GetStoreCreditPolicyResponse GetStoreCreditPolicy(ctx).Execute()

Your store credit policy: how many days newly issued credit lasts (null = never expires) and the bonus on returns refunded as credit (basis points).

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
    resp, r, err := apiClient.CustomersApi.GetStoreCreditPolicy(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.GetStoreCreditPolicy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStoreCreditPolicy`: GetStoreCreditPolicyResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.GetStoreCreditPolicy`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStoreCreditPolicyRequest struct via the builder pattern


### Return type

**GetStoreCreditPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCustomers

> ListCustomersResponse ListCustomers(ctx).Search(search).Page(page).Limit(limit).Execute()

List aggregated customers (group-by lower(buyer_username)), each with its best avatar, display name and star rating.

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
    search := "search_example" // string | Match on the buyer handle. (optional)
    page := int32(56) // int32 |  (optional) (default to 1)
    limit := int32(56) // int32 | Page size; values above 100 are clamped to 100. (optional) (default to 25)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.ListCustomers(context.Background()).Search(search).Page(page).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.ListCustomers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCustomers`: ListCustomersResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.ListCustomers`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListCustomersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search** | **string** | Match on the buyer handle. | 
 **page** | **int32** |  | [default to 1]
 **limit** | **int32** | Page size; values above 100 are clamped to 100. | [default to 25]

### Return type

**ListCustomersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLoyaltyAirdrops

> ListLoyaltyAirdropsResponse ListLoyaltyAirdrops(ctx).Status(status).Limit(limit).Q(q).Page(page).PageSize(pageSize).Execute()

NFT airdrops your loyalty tiers earned members: queued to send, submitted (waiting on the receipt), sent, failed (with why) or cancelled.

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
    limit := float32(8.14) // float32 |  (optional)
    q := "q_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.ListLoyaltyAirdrops(context.Background()).Status(status).Limit(limit).Q(q).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.ListLoyaltyAirdrops``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLoyaltyAirdrops`: ListLoyaltyAirdropsResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.ListLoyaltyAirdrops`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListLoyaltyAirdropsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** |  | 
 **limit** | **float32** |  | 
 **q** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListLoyaltyAirdropsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLoyaltyMembers

> ListLoyaltyMembersResponse ListLoyaltyMembers(ctx).Execute()

Your loyalty club’s members, by spend with you.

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
    resp, r, err := apiClient.CustomersApi.ListLoyaltyMembers(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.ListLoyaltyMembers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLoyaltyMembers`: ListLoyaltyMembersResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.ListLoyaltyMembers`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListLoyaltyMembersRequest struct via the builder pattern


### Return type

**ListLoyaltyMembersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLoyaltyProgramInviteCandidates

> ListLoyaltyProgramInviteCandidatesResponse ListLoyaltyProgramInviteCandidates(ctx).Execute()

Crossly buyers who bought from you and are not loyalty members yet (q searches by name): who you can invite.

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
    resp, r, err := apiClient.CustomersApi.ListLoyaltyProgramInviteCandidates(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.ListLoyaltyProgramInviteCandidates``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLoyaltyProgramInviteCandidates`: ListLoyaltyProgramInviteCandidatesResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.ListLoyaltyProgramInviteCandidates`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListLoyaltyProgramInviteCandidatesRequest struct via the builder pattern


### Return type

**ListLoyaltyProgramInviteCandidatesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLoyaltyProgramMemberPoints

> ListLoyaltyProgramMemberPointsResponse ListLoyaltyProgramMemberPoints(ctx, id).Execute()

A member’s points history: purchases, hunts, event check-ins, photo reviews, group buys, manual grants and redeemed rewards.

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
    resp, r, err := apiClient.CustomersApi.ListLoyaltyProgramMemberPoints(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.ListLoyaltyProgramMemberPoints``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLoyaltyProgramMemberPoints`: ListLoyaltyProgramMemberPointsResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.ListLoyaltyProgramMemberPoints`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListLoyaltyProgramMemberPointsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListLoyaltyProgramMemberPointsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLoyaltyProgramMembers

> ListLoyaltyProgramMembersResponse ListLoyaltyProgramMembers(ctx).Execute()

Your loyalty members with tier, standing, grace and overrides; search, tier, status and sort filters.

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
    resp, r, err := apiClient.CustomersApi.ListLoyaltyProgramMembers(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.ListLoyaltyProgramMembers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLoyaltyProgramMembers`: ListLoyaltyProgramMembersResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.ListLoyaltyProgramMembers`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListLoyaltyProgramMembersRequest struct via the builder pattern


### Return type

**ListLoyaltyProgramMembersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLoyaltyRewards

> ListLoyaltyRewardsResponse ListLoyaltyRewards(ctx).Execute()

Your loyalty rewards shelf: typed perks members buy with points, each with its cost, stock left, per-member limit and how many were redeemed.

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
    resp, r, err := apiClient.CustomersApi.ListLoyaltyRewards(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.ListLoyaltyRewards``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLoyaltyRewards`: ListLoyaltyRewardsResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.ListLoyaltyRewards`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListLoyaltyRewardsRequest struct via the builder pattern


### Return type

**ListLoyaltyRewardsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStoreCredit

> ListStoreCreditResponse ListStoreCredit(ctx).Q(q).Limit(limit).Offset(offset).Execute()

Your store’s buyers with store credit: balance, the soonest expiry, newest movement; biggest balance first. `meta.totalCents` is the credit outstanding.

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
    limit := float32(8.14) // float32 |  (optional)
    offset := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.ListStoreCredit(context.Background()).Q(q).Limit(limit).Offset(offset).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.ListStoreCredit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStoreCredit`: ListStoreCreditResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.ListStoreCredit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListStoreCreditRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **limit** | **float32** |  | 
 **offset** | **float32** |  | 

### Return type

**ListStoreCreditResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateCustomerFlag

> UpdateCustomerFlagRequest UpdateCustomerFlag(ctx, handle).UpdateCustomerFlagRequest(updateCustomerFlagRequest).Execute()

Flag a customer VIP and/or Problem buyer (one flag covers them on every marketplace).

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
    handle := "handle_example" // string | 
    updateCustomerFlagRequest := *openapiclient.NewUpdateCustomerFlagRequest() // UpdateCustomerFlagRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.UpdateCustomerFlag(context.Background(), handle).UpdateCustomerFlagRequest(updateCustomerFlagRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.UpdateCustomerFlag``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateCustomerFlag`: UpdateCustomerFlagRequest
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.UpdateCustomerFlag`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateCustomerFlagRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateCustomerFlagRequest** | **UpdateCustomerFlagRequest** |  | 

### Return type

**UpdateCustomerFlagRequest**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateCustomerNote

> GetCustomerNoteResponse UpdateCustomerNote(ctx, handle).UpdateCustomerNoteRequest(updateCustomerNoteRequest).Execute()

Save your private notes on a customer (an empty string clears them).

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
    handle := "handle_example" // string | 
    updateCustomerNoteRequest := *openapiclient.NewUpdateCustomerNoteRequest("Notes_example") // UpdateCustomerNoteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.UpdateCustomerNote(context.Background(), handle).UpdateCustomerNoteRequest(updateCustomerNoteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.UpdateCustomerNote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateCustomerNote`: GetCustomerNoteResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.UpdateCustomerNote`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**handle** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateCustomerNoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateCustomerNoteRequest** | **UpdateCustomerNoteRequest** |  | 

### Return type

**GetCustomerNoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLoyaltyClub

> GetLoyaltyClubResponse UpdateLoyaltyClub(ctx).UpdateLoyaltyClubRequest(updateLoyaltyClubRequest).Execute()

Create or update your loyalty club: name, on/off, and up to 6 spend tiers each with a discount (≤ 30%) and perks.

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
    updateLoyaltyClubRequest := *openapiclient.NewUpdateLoyaltyClubRequest("Name_example", []openapiclient.UpdateLoyaltyClubRequestTiers{*openapiclient.NewUpdateLoyaltyClubRequestTiers("Name_example", float32(123), float32(123))}) // UpdateLoyaltyClubRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.UpdateLoyaltyClub(context.Background()).UpdateLoyaltyClubRequest(updateLoyaltyClubRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.UpdateLoyaltyClub``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLoyaltyClub`: GetLoyaltyClubResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.UpdateLoyaltyClub`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLoyaltyClubRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLoyaltyClubRequest** | **UpdateLoyaltyClubRequest** |  | 

### Return type

**GetLoyaltyClubResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLoyaltyProgram

> UpdateLoyaltyProgramResponse UpdateLoyaltyProgram(ctx).Execute()

Create or update your loyalty program settings.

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
    resp, r, err := apiClient.CustomersApi.UpdateLoyaltyProgram(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.UpdateLoyaltyProgram``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLoyaltyProgram`: UpdateLoyaltyProgramResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.UpdateLoyaltyProgram`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLoyaltyProgramRequest struct via the builder pattern


### Return type

**UpdateLoyaltyProgramResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLoyaltyReward

> ListLoyaltyRewardsResponse UpdateLoyaltyReward(ctx).UpdateLoyaltyRewardRequest(updateLoyaltyRewardRequest).Execute()

Replace the rewards shelf (up to 50 rewards). A price perk (% off, $ off, free shipping) is redeemed as a single-use code.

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
    updateLoyaltyRewardRequest := *openapiclient.NewUpdateLoyaltyRewardRequest([]interface{}{nil}) // UpdateLoyaltyRewardRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.UpdateLoyaltyReward(context.Background()).UpdateLoyaltyRewardRequest(updateLoyaltyRewardRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.UpdateLoyaltyReward``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLoyaltyReward`: ListLoyaltyRewardsResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.UpdateLoyaltyReward`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLoyaltyRewardRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLoyaltyRewardRequest** | **UpdateLoyaltyRewardRequest** |  | 

### Return type

**ListLoyaltyRewardsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLoyaltyRewardByRewardId

> UpdateLoyaltyRewardByRewardIdResponse UpdateLoyaltyRewardByRewardId(ctx, rewardId).Execute()

Add a reward to the shelf, or replace the one with this id.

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
    rewardId := "rewardId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CustomersApi.UpdateLoyaltyRewardByRewardId(context.Background(), rewardId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.UpdateLoyaltyRewardByRewardId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLoyaltyRewardByRewardId`: UpdateLoyaltyRewardByRewardIdResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.UpdateLoyaltyRewardByRewardId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**rewardId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLoyaltyRewardByRewardIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdateLoyaltyRewardByRewardIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLoyaltyTier

> CreateLoyaltyTierResponse UpdateLoyaltyTier(ctx, id).Execute()

Replace a tier. Members holding it get the edited perks.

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
    resp, r, err := apiClient.CustomersApi.UpdateLoyaltyTier(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.UpdateLoyaltyTier``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLoyaltyTier`: CreateLoyaltyTierResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.UpdateLoyaltyTier`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLoyaltyTierRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateLoyaltyTierResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStoreCreditPolicy

> GetStoreCreditPolicyResponse UpdateStoreCreditPolicy(ctx).Execute()

Replace the store credit policy: expiryDays (1-3650 or null) and returnBonusBps (0-5000). Applies to credit issued from now on.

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
    resp, r, err := apiClient.CustomersApi.UpdateStoreCreditPolicy(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CustomersApi.UpdateStoreCreditPolicy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStoreCreditPolicy`: GetStoreCreditPolicyResponse
    fmt.Fprintf(os.Stdout, "Response from `CustomersApi.UpdateStoreCreditPolicy`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStoreCreditPolicyRequest struct via the builder pattern


### Return type

**GetStoreCreditPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

