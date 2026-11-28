# \CBXApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateCbxAccrual**](CBXApi.md#CreateCbxAccrual) | **Post** /v1/cbx/accruals | Record cashback a user earned, in cents.
[**CreateCbxAccrualPurchase**](CBXApi.md#CreateCbxAccrualPurchase) | **Post** /v1/cbx/accruals/purchase | Accrue cashback for an order at the resolved rate.
[**CreateCbxAccrualReverse**](CBXApi.md#CreateCbxAccrualReverse) | **Post** /v1/cbx/accruals/{accrualId}/reverse | Claw back a pending accrual — a refund, a cancellation, fraud.
[**CreateCbxAdCreditPurchase**](CBXApi.md#CreateCbxAdCreditPurchase) | **Post** /v1/cbx/ad-credit/purchase | Claim ad credit against a CBX transfer you sent.
[**CreateCbxAdCreditQuote**](CBXApi.md#CreateCbxAdCreditQuote) | **Post** /v1/cbx/ad-credit/quote | What a given number of tokens buys in ad credit.
[**CreateCbxAdCreditSpend**](CBXApi.md#CreateCbxAdCreditSpend) | **Post** /v1/cbx/ad-credit/spend | Consume credit for a billing period.
[**CreateCbxBoost**](CBXApi.md#CreateCbxBoost) | **Post** /v1/cbx/boosts | Fund elevated cashback on matching items.
[**CreateCbxBoostPause**](CBXApi.md#CreateCbxBoostPause) | **Post** /v1/cbx/boosts/{boostId}/pause | Stop a boost from matching further orders.
[**CreateCbxCampaign**](CBXApi.md#CreateCbxCampaign) | **Post** /v1/cbx/campaigns | Create a campaign in draft.
[**CreateCbxCampaignApprove**](CBXApi.md#CreateCbxCampaignApprove) | **Post** /v1/cbx/campaigns/{campaignId}/approve | Approve the previewed recipient list.
[**CreateCbxCampaignExecuteByCampaignId**](CBXApi.md#CreateCbxCampaignExecuteByCampaignId) | **Post** /v1/cbx/campaigns/{campaignId}/execute | Pay an approved campaign.
[**CreateCbxCampaignPreview**](CBXApi.md#CreateCbxCampaignPreview) | **Post** /v1/cbx/campaigns/{campaignId}/preview | Compute the recipient list without paying it.
[**CreateCbxClaim**](CBXApi.md#CreateCbxClaim) | **Post** /v1/cbx/claims | Reserve a claim. Debits the balance and queues the transfer.
[**CreateCbxClaimQuote**](CBXApi.md#CreateCbxClaimQuote) | **Post** /v1/cbx/claims/quote | What a claim would cost, without committing to it.
[**CreateCbxClaimSend**](CBXApi.md#CreateCbxClaimSend) | **Post** /v1/cbx/claims/{claimId}/send | Send a reserved claim on chain.
[**CreateCbxCreditDraw**](CBXApi.md#CreateCbxCreditDraw) | **Post** /v1/cbx/credit/draw | Draw against a line, receiving grant credit.
[**CreateCbxCreditFreeze**](CBXApi.md#CreateCbxCreditFreeze) | **Post** /v1/cbx/credit/freeze | Stop new draws. Leaves the drawn balance on its terms.
[**CreateCbxCreditRefresh**](CBXApi.md#CreateCbxCreditRefresh) | **Post** /v1/cbx/credit/refresh | Recompute a limit from trading history and stake.
[**CreateCbxCreditRepay**](CBXApi.md#CreateCbxCreditRepay) | **Post** /v1/cbx/credit/repay | Apply a repayment to a line.
[**CreateCbxDisbursementRule**](CBXApi.md#CreateCbxDisbursementRule) | **Post** /v1/cbx/disbursement-rules | Fire a distribution when the events pool crosses a threshold.
[**CreateCbxDisbursementRuleActive**](CBXApi.md#CreateCbxDisbursementRuleActive) | **Post** /v1/cbx/disbursement-rules/{ruleId}/active | Enable or disable a rule.
[**CreateCbxDisbursementRuleCheck**](CBXApi.md#CreateCbxDisbursementRuleCheck) | **Post** /v1/cbx/disbursement-rules/{ruleId}/check | Evaluate a rule now. Fires it if every gate passes.
[**CreateCbxEarnTier**](CBXApi.md#CreateCbxEarnTier) | **Post** /v1/cbx/earn-tiers | Define an earn term.
[**CreateCbxRateQuote**](CBXApi.md#CreateCbxRateQuote) | **Post** /v1/cbx/rates/quote | What would this order earn, and why.
[**CreateCbxRedemption**](CBXApi.md#CreateCbxRedemption) | **Post** /v1/cbx/redemptions | Pay for a service in CBX.
[**CreateCbxRedemptionQuote**](CBXApi.md#CreateCbxRedemptionQuote) | **Post** /v1/cbx/redemptions/quote | What a service costs in tokens right now.
[**CreateCbxReserve**](CBXApi.md#CreateCbxReserve) | **Post** /v1/cbx/reserve | Register your reserve after granting the payout allowance. Verified on chain: mint, delegate and allowance are read from the token account.
[**CreateCbxRevenueSweep**](CBXApi.md#CreateCbxRevenueSweep) | **Post** /v1/cbx/revenue/sweep | Move accrued revenue from the reserve to your revenue wallet.
[**CreateCbxSpend**](CBXApi.md#CreateCbxSpend) | **Post** /v1/cbx/spends | Redeem a user&#39;s CBX against an order.
[**CreateCbxSpendReverse**](CBXApi.md#CreateCbxSpendReverse) | **Post** /v1/cbx/spends/{externalId}/reverse | Refund a spend — give the tokens back and claw the skim back.
[**CreateCbxStakeTier**](CBXApi.md#CreateCbxStakeTier) | **Post** /v1/cbx/stake-tiers | Define a staking tier.
[**CreateCbxSubject**](CBXApi.md#CreateCbxSubject) | **Post** /v1/cbx/subjects | Map one of your user ids to a CBX subject.
[**CreateCbxSubjectGrant**](CBXApi.md#CreateCbxSubjectGrant) | **Post** /v1/cbx/subjects/{subjectId}/grants | Issue grant credit — in-platform, non-withdrawable.
[**CreateCbxSubjectSpendPlan**](CBXApi.md#CreateCbxSubjectSpendPlan) | **Post** /v1/cbx/subjects/{subjectId}/spend-plan | Which balances would pay for a spend, and in what order.
[**CreateCbxSubjectStake**](CBXApi.md#CreateCbxSubjectStake) | **Post** /v1/cbx/subjects/{subjectId}/stake | Lock a subject&#39;s tokens for a tier.
[**CreateCbxSubjectStakeUnstake**](CBXApi.md#CreateCbxSubjectStakeUnstake) | **Post** /v1/cbx/subjects/{subjectId}/stake/unstake | Start the cooldown. Tokens unlock when it elapses.
[**CreateCbxWalletChallenge**](CBXApi.md#CreateCbxWalletChallenge) | **Post** /v1/cbx/wallets/challenge | Start wallet verification. Returns a message for the user to sign.
[**CreateCbxWalletPaymentConfirm**](CBXApi.md#CreateCbxWalletPaymentConfirm) | **Post** /v1/cbx/wallet-payments/confirm | Present the signature. Returns a ship / do-not-ship decision.
[**CreateCbxWalletPaymentQuote**](CBXApi.md#CreateCbxWalletPaymentQuote) | **Post** /v1/cbx/wallet-payments/quote | Build a transfer for the buyer to sign themselves.
[**CreateCbxWalletPaymentResolve**](CBXApi.md#CreateCbxWalletPaymentResolve) | **Post** /v1/cbx/wallet-payments/{paymentId}/resolve | A human decides on a held payment.
[**CreateCbxWalletVerify**](CBXApi.md#CreateCbxWalletVerify) | **Post** /v1/cbx/wallets/verify | Complete wallet verification with the user&#39;s signature.
[**GetCbxAdCredit**](CBXApi.md#GetCbxAdCredit) | **Get** /v1/cbx/ad-credit | Unspent advertising credit, in cents.
[**GetCbxClaim**](CBXApi.md#GetCbxClaim) | **Get** /v1/cbx/claims/{claimId} | A claim&#39;s current state.
[**GetCbxCredit**](CBXApi.md#GetCbxCredit) | **Get** /v1/cbx/credit | A seller&#39;s wholesale credit line.
[**GetCbxMe**](CBXApi.md#GetCbxMe) | **Get** /v1/cbx/me | Identity check — which merchant this key belongs to, and its terms.
[**GetCbxPool**](CBXApi.md#GetCbxPool) | **Get** /v1/cbx/pool | Your events-pool balance.
[**GetCbxRevenue**](CBXApi.md#GetCbxRevenue) | **Get** /v1/cbx/revenue | Operator revenue accrued and not yet withdrawn.
[**GetCbxSubjectBalance**](CBXApi.md#GetCbxSubjectBalance) | **Get** /v1/cbx/subjects/{subjectId}/balance | What a subject holds: pending cents and available CBX.
[**GetCbxSubjectBalanceBySubjectId**](CBXApi.md#GetCbxSubjectBalanceBySubjectId) | **Get** /v1/cbx/subjects/{subjectId}/balances | All three balances a subject holds.
[**GetCbxSubjectSpent**](CBXApi.md#GetCbxSubjectSpent) | **Get** /v1/cbx/subjects/{subjectId}/spent | Total CBX a subject has spent in your marketplace.
[**GetCbxSubjectStake**](CBXApi.md#GetCbxSubjectStake) | **Get** /v1/cbx/subjects/{subjectId}/stake | A subject&#39;s staking state and spendable balance.
[**GetCbxSubjectWallet**](CBXApi.md#GetCbxSubjectWallet) | **Get** /v1/cbx/subjects/{subjectId}/wallet | The verified payout address for a subject, if any.
[**GetCbxTreasury**](CBXApi.md#GetCbxTreasury) | **Get** /v1/cbx/treasury | Your most recent reserve reconciliation.
[**ListCbxAdCreditLedger**](CBXApi.md#ListCbxAdCreditLedger) | **Get** /v1/cbx/ad-credit/ledger | Ad-credit movements, newest first.
[**ListCbxBoosts**](CBXApi.md#ListCbxBoosts) | **Get** /v1/cbx/boosts | Your funded cashback boosts, newest first.
[**ListCbxCampaignPayouts**](CBXApi.md#ListCbxCampaignPayouts) | **Get** /v1/cbx/campaigns/{campaignId}/payouts | What a campaign actually paid, with the weight behind each amount.
[**ListCbxCampaigns**](CBXApi.md#ListCbxCampaigns) | **Get** /v1/cbx/campaigns | Your campaigns, newest first.
[**ListCbxDisbursementProgress**](CBXApi.md#ListCbxDisbursementProgress) | **Get** /v1/cbx/disbursement-progress | How close each rule is to firing — the public counter.
[**ListCbxDisbursementRules**](CBXApi.md#ListCbxDisbursementRules) | **Get** /v1/cbx/disbursement-rules | Threshold rules that fire community distributions.
[**ListCbxEarnTiers**](CBXApi.md#ListCbxEarnTiers) | **Get** /v1/cbx/earn-tiers | Earn terms on offer — longer maturation, higher rate.
[**ListCbxRedemptionServices**](CBXApi.md#ListCbxRedemptionServices) | **Get** /v1/cbx/redemptions/services | Services payable in CBX, and the discount each carries.
[**ListCbxStakeTiers**](CBXApi.md#ListCbxStakeTiers) | **Get** /v1/cbx/stake-tiers | Staking tiers — what locking tokens buys.
[**ListCbxSubjectGrants**](CBXApi.md#ListCbxSubjectGrants) | **Get** /v1/cbx/subjects/{subjectId}/grants | Live grants, soonest-expiring first.
[**ListCbxSubjectLedger**](CBXApi.md#ListCbxSubjectLedger) | **Get** /v1/cbx/subjects/{subjectId}/ledger | A subject&#39;s CBX ledger, newest first.
[**ListCbxWalletPaymentReview**](CBXApi.md#ListCbxWalletPaymentReview) | **Get** /v1/cbx/wallet-payments/review | Payments held for a human — the ops queue.



## CreateCbxAccrual

> CreateCbxAccrualResponse CreateCbxAccrual(ctx).CreateCbxAccrualRequest(createCbxAccrualRequest).Execute()

Record cashback a user earned, in cents.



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
    createCbxAccrualRequest := *openapiclient.NewCreateCbxAccrualRequest("SubjectId_example", float32(123)) // CreateCbxAccrualRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxAccrual(context.Background()).CreateCbxAccrualRequest(createCbxAccrualRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxAccrual``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxAccrual`: CreateCbxAccrualResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxAccrual`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxAccrualRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxAccrualRequest** | **CreateCbxAccrualRequest** |  | 

### Return type

**CreateCbxAccrualResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxAccrualPurchase

> CreateCbxAccrualPurchaseResponse CreateCbxAccrualPurchase(ctx).CreateCbxAccrualPurchaseRequest(createCbxAccrualPurchaseRequest).Execute()

Accrue cashback for an order at the resolved rate.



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
    createCbxAccrualPurchaseRequest := *openapiclient.NewCreateCbxAccrualPurchaseRequest("SubjectId_example", float32(123), "ExternalId_example") // CreateCbxAccrualPurchaseRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxAccrualPurchase(context.Background()).CreateCbxAccrualPurchaseRequest(createCbxAccrualPurchaseRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxAccrualPurchase``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxAccrualPurchase`: CreateCbxAccrualPurchaseResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxAccrualPurchase`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxAccrualPurchaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxAccrualPurchaseRequest** | **CreateCbxAccrualPurchaseRequest** |  | 

### Return type

**CreateCbxAccrualPurchaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxAccrualReverse

> CreateCbxSpendReverseResponse CreateCbxAccrualReverse(ctx, accrualId).ReasonRequest(reasonRequest).Execute()

Claw back a pending accrual — a refund, a cancellation, fraud.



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
    accrualId := "accrualId_example" // string | 
    reasonRequest := *openapiclient.NewReasonRequest("Reason_example") // ReasonRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxAccrualReverse(context.Background(), accrualId).ReasonRequest(reasonRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxAccrualReverse``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxAccrualReverse`: CreateCbxSpendReverseResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxAccrualReverse`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**accrualId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxAccrualReverseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **reasonRequest** | **ReasonRequest** |  | 

### Return type

**CreateCbxSpendReverseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxAdCreditPurchase

> CreateCbxAdCreditPurchaseResponse CreateCbxAdCreditPurchase(ctx).CreateCbxAdCreditPurchaseRequest(createCbxAdCreditPurchaseRequest).Execute()

Claim ad credit against a CBX transfer you sent.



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
    createCbxAdCreditPurchaseRequest := *openapiclient.NewCreateCbxAdCreditPurchaseRequest("TxSig_example") // CreateCbxAdCreditPurchaseRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxAdCreditPurchase(context.Background()).CreateCbxAdCreditPurchaseRequest(createCbxAdCreditPurchaseRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxAdCreditPurchase``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxAdCreditPurchase`: CreateCbxAdCreditPurchaseResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxAdCreditPurchase`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxAdCreditPurchaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxAdCreditPurchaseRequest** | **CreateCbxAdCreditPurchaseRequest** |  | 

### Return type

**CreateCbxAdCreditPurchaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxAdCreditQuote

> CreateCbxAdCreditQuoteResponse CreateCbxAdCreditQuote(ctx).CreateCbxSubjectStakeRequest(createCbxSubjectStakeRequest).Execute()

What a given number of tokens buys in ad credit.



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
    createCbxSubjectStakeRequest := *openapiclient.NewCreateCbxSubjectStakeRequest(interface{}(123)) // CreateCbxSubjectStakeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxAdCreditQuote(context.Background()).CreateCbxSubjectStakeRequest(createCbxSubjectStakeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxAdCreditQuote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxAdCreditQuote`: CreateCbxAdCreditQuoteResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxAdCreditQuote`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxAdCreditQuoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxSubjectStakeRequest** | **CreateCbxSubjectStakeRequest** |  | 

### Return type

**CreateCbxAdCreditQuoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxAdCreditSpend

> CreateCbxAdCreditSpendResponse CreateCbxAdCreditSpend(ctx).CreateCbxAdCreditSpendRequest(createCbxAdCreditSpendRequest).Execute()

Consume credit for a billing period.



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
    createCbxAdCreditSpendRequest := *openapiclient.NewCreateCbxAdCreditSpendRequest(float32(123), "ExternalId_example") // CreateCbxAdCreditSpendRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxAdCreditSpend(context.Background()).CreateCbxAdCreditSpendRequest(createCbxAdCreditSpendRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxAdCreditSpend``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxAdCreditSpend`: CreateCbxAdCreditSpendResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxAdCreditSpend`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxAdCreditSpendRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxAdCreditSpendRequest** | **CreateCbxAdCreditSpendRequest** |  | 

### Return type

**CreateCbxAdCreditSpendResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxBoost

> CreateCbxBoostResponse CreateCbxBoost(ctx).CreateCbxBoostRequest(createCbxBoostRequest).Execute()

Fund elevated cashback on matching items.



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
    createCbxBoostRequest := *openapiclient.NewCreateCbxBoostRequest("Name_example", float32(123), float32(123), "StartsAt_example", "EndsAt_example") // CreateCbxBoostRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxBoost(context.Background()).CreateCbxBoostRequest(createCbxBoostRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxBoost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxBoost`: CreateCbxBoostResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxBoost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxBoostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxBoostRequest** | **CreateCbxBoostRequest** |  | 

### Return type

**CreateCbxBoostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxBoostPause

> CreateCbxBoostPauseResponse CreateCbxBoostPause(ctx, boostId).Execute()

Stop a boost from matching further orders.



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
    boostId := "boostId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxBoostPause(context.Background(), boostId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxBoostPause``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxBoostPause`: CreateCbxBoostPauseResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxBoostPause`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**boostId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxBoostPauseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCbxBoostPauseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxCampaign

> CreateCbxCampaignResponse CreateCbxCampaign(ctx).CreateCbxCampaignRequest(createCbxCampaignRequest).Execute()

Create a campaign in draft.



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
    createCbxCampaignRequest := *openapiclient.NewCreateCbxCampaignRequest("Name_example", interface{}(123), "WindowStart_example", "WindowEnd_example", *openapiclient.NewCreateCbxCampaignRequestWeighting("Metric_example")) // CreateCbxCampaignRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxCampaign(context.Background()).CreateCbxCampaignRequest(createCbxCampaignRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxCampaign`: CreateCbxCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxCampaign`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxCampaignRequest** | **CreateCbxCampaignRequest** |  | 

### Return type

**CreateCbxCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxCampaignApprove

> CreateWorldSpaceJoinResponse CreateCbxCampaignApprove(ctx, campaignId).Execute()

Approve the previewed recipient list.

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
    campaignId := "campaignId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxCampaignApprove(context.Background(), campaignId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxCampaignApprove``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxCampaignApprove`: CreateWorldSpaceJoinResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxCampaignApprove`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxCampaignApproveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateWorldSpaceJoinResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxCampaignExecuteByCampaignId

> CreateCbxCampaignExecuteByCampaignIdResponse CreateCbxCampaignExecuteByCampaignId(ctx, campaignId).CreateCbxCampaignExecuteByCampaignIdRequest(createCbxCampaignExecuteByCampaignIdRequest).Execute()

Pay an approved campaign.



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
    campaignId := "campaignId_example" // string | 
    createCbxCampaignExecuteByCampaignIdRequest := *openapiclient.NewCreateCbxCampaignExecuteByCampaignIdRequest("ExecutionKey_example") // CreateCbxCampaignExecuteByCampaignIdRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxCampaignExecuteByCampaignId(context.Background(), campaignId).CreateCbxCampaignExecuteByCampaignIdRequest(createCbxCampaignExecuteByCampaignIdRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxCampaignExecuteByCampaignId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxCampaignExecuteByCampaignId`: CreateCbxCampaignExecuteByCampaignIdResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxCampaignExecuteByCampaignId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxCampaignExecuteByCampaignIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCbxCampaignExecuteByCampaignIdRequest** | **CreateCbxCampaignExecuteByCampaignIdRequest** |  | 

### Return type

**CreateCbxCampaignExecuteByCampaignIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxCampaignPreview

> CreateCbxCampaignPreviewResponse CreateCbxCampaignPreview(ctx, campaignId).Execute()

Compute the recipient list without paying it.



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
    campaignId := "campaignId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxCampaignPreview(context.Background(), campaignId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxCampaignPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxCampaignPreview`: CreateCbxCampaignPreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxCampaignPreview`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxCampaignPreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCbxCampaignPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxClaim

> CreateCbxClaimResponse CreateCbxClaim(ctx).CreateCbxClaimRequest(createCbxClaimRequest).Execute()

Reserve a claim. Debits the balance and queues the transfer.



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
    createCbxClaimRequest := *openapiclient.NewCreateCbxClaimRequest("SubjectId_example", interface{}(123), float32(123), "IdempotencyKey_example") // CreateCbxClaimRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxClaim(context.Background()).CreateCbxClaimRequest(createCbxClaimRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxClaim``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxClaim`: CreateCbxClaimResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxClaim`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxClaimRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxClaimRequest** | **CreateCbxClaimRequest** |  | 

### Return type

**CreateCbxClaimResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxClaimQuote

> CreateCbxClaimQuoteResponse CreateCbxClaimQuote(ctx).CreateCbxClaimQuoteRequest(createCbxClaimQuoteRequest).Execute()

What a claim would cost, without committing to it.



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
    createCbxClaimQuoteRequest := *openapiclient.NewCreateCbxClaimQuoteRequest("SubjectId_example", interface{}(123), float32(123)) // CreateCbxClaimQuoteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxClaimQuote(context.Background()).CreateCbxClaimQuoteRequest(createCbxClaimQuoteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxClaimQuote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxClaimQuote`: CreateCbxClaimQuoteResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxClaimQuote`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxClaimQuoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxClaimQuoteRequest** | **CreateCbxClaimQuoteRequest** |  | 

### Return type

**CreateCbxClaimQuoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxClaimSend

> CreateCbxClaimSendResponse CreateCbxClaimSend(ctx, claimId).Execute()

Send a reserved claim on chain.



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
    claimId := "claimId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxClaimSend(context.Background(), claimId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxClaimSend``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxClaimSend`: CreateCbxClaimSendResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxClaimSend`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**claimId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxClaimSendRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCbxClaimSendResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxCreditDraw

> CreateCbxCreditDrawResponse CreateCbxCreditDraw(ctx).CreateCbxCreditDrawRequest(createCbxCreditDrawRequest).Execute()

Draw against a line, receiving grant credit.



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
    createCbxCreditDrawRequest := *openapiclient.NewCreateCbxCreditDrawRequest("SellerUserId_example", float32(123), "Channel_example", "ExternalId_example") // CreateCbxCreditDrawRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxCreditDraw(context.Background()).CreateCbxCreditDrawRequest(createCbxCreditDrawRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxCreditDraw``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxCreditDraw`: CreateCbxCreditDrawResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxCreditDraw`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxCreditDrawRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxCreditDrawRequest** | **CreateCbxCreditDrawRequest** |  | 

### Return type

**CreateCbxCreditDrawResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxCreditFreeze

> CreateCbxCreditFreezeResponse CreateCbxCreditFreeze(ctx).CreateCbxCreditFreezeRequest(createCbxCreditFreezeRequest).Execute()

Stop new draws. Leaves the drawn balance on its terms.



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
    createCbxCreditFreezeRequest := *openapiclient.NewCreateCbxCreditFreezeRequest("SellerUserId_example", "Reason_example") // CreateCbxCreditFreezeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxCreditFreeze(context.Background()).CreateCbxCreditFreezeRequest(createCbxCreditFreezeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxCreditFreeze``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxCreditFreeze`: CreateCbxCreditFreezeResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxCreditFreeze`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxCreditFreezeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxCreditFreezeRequest** | **CreateCbxCreditFreezeRequest** |  | 

### Return type

**CreateCbxCreditFreezeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxCreditRefresh

> CreateCbxCreditRefreshResponse CreateCbxCreditRefresh(ctx).Execute()

Recompute a limit from trading history and stake.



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
    resp, r, err := apiClient.CBXApi.CreateCbxCreditRefresh(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxCreditRefresh``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxCreditRefresh`: CreateCbxCreditRefreshResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxCreditRefresh`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxCreditRefreshRequest struct via the builder pattern


### Return type

**CreateCbxCreditRefreshResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxCreditRepay

> CreateCbxCreditRepayResponse CreateCbxCreditRepay(ctx).CreateCbxCreditRepayRequest(createCbxCreditRepayRequest).Execute()

Apply a repayment to a line.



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
    createCbxCreditRepayRequest := *openapiclient.NewCreateCbxCreditRepayRequest("SellerUserId_example", float32(123), "Kind_example", "ExternalId_example") // CreateCbxCreditRepayRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxCreditRepay(context.Background()).CreateCbxCreditRepayRequest(createCbxCreditRepayRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxCreditRepay``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxCreditRepay`: CreateCbxCreditRepayResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxCreditRepay`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxCreditRepayRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxCreditRepayRequest** | **CreateCbxCreditRepayRequest** |  | 

### Return type

**CreateCbxCreditRepayResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxDisbursementRule

> CreateCbxDisbursementRuleResponse CreateCbxDisbursementRule(ctx).CreateCbxDisbursementRuleRequest(createCbxDisbursementRuleRequest).Execute()

Fire a distribution when the events pool crosses a threshold.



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
    createCbxDisbursementRuleRequest := *openapiclient.NewCreateCbxDisbursementRuleRequest("Name_example", interface{}(123)) // CreateCbxDisbursementRuleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxDisbursementRule(context.Background()).CreateCbxDisbursementRuleRequest(createCbxDisbursementRuleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxDisbursementRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxDisbursementRule`: CreateCbxDisbursementRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxDisbursementRule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxDisbursementRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxDisbursementRuleRequest** | **CreateCbxDisbursementRuleRequest** |  | 

### Return type

**CreateCbxDisbursementRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxDisbursementRuleActive

> CreateCbxDisbursementRuleResponse CreateCbxDisbursementRuleActive(ctx, ruleId).Execute()

Enable or disable a rule.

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
    ruleId := "ruleId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxDisbursementRuleActive(context.Background(), ruleId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxDisbursementRuleActive``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxDisbursementRuleActive`: CreateCbxDisbursementRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxDisbursementRuleActive`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ruleId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxDisbursementRuleActiveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCbxDisbursementRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxDisbursementRuleCheck

> CreateCbxDisbursementRuleCheckResponse CreateCbxDisbursementRuleCheck(ctx, ruleId).Execute()

Evaluate a rule now. Fires it if every gate passes.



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
    ruleId := "ruleId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxDisbursementRuleCheck(context.Background(), ruleId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxDisbursementRuleCheck``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxDisbursementRuleCheck`: CreateCbxDisbursementRuleCheckResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxDisbursementRuleCheck`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**ruleId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxDisbursementRuleCheckRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCbxDisbursementRuleCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxEarnTier

> CreateCbxEarnTierResponse CreateCbxEarnTier(ctx).CreateCbxEarnTierRequest(createCbxEarnTierRequest).Execute()

Define an earn term.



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
    createCbxEarnTierRequest := *openapiclient.NewCreateCbxEarnTierRequest("Slug_example", "Label_example", float32(123), float32(123)) // CreateCbxEarnTierRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxEarnTier(context.Background()).CreateCbxEarnTierRequest(createCbxEarnTierRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxEarnTier``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxEarnTier`: CreateCbxEarnTierResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxEarnTier`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxEarnTierRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxEarnTierRequest** | **CreateCbxEarnTierRequest** |  | 

### Return type

**CreateCbxEarnTierResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxRateQuote

> CreateCbxRateQuoteResponse CreateCbxRateQuote(ctx).CreateCbxRateQuoteRequest(createCbxRateQuoteRequest).Execute()

What would this order earn, and why.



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
    createCbxRateQuoteRequest := *openapiclient.NewCreateCbxRateQuoteRequest("SubjectId_example", float32(123)) // CreateCbxRateQuoteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxRateQuote(context.Background()).CreateCbxRateQuoteRequest(createCbxRateQuoteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxRateQuote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxRateQuote`: CreateCbxRateQuoteResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxRateQuote`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxRateQuoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxRateQuoteRequest** | **CreateCbxRateQuoteRequest** |  | 

### Return type

**CreateCbxRateQuoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxRedemption

> CreateCbxRedemptionResponse CreateCbxRedemption(ctx).CreateCbxRedemptionRequest(createCbxRedemptionRequest).Execute()

Pay for a service in CBX.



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
    createCbxRedemptionRequest := *openapiclient.NewCreateCbxRedemptionRequest("ServiceKind_example", float32(123), "SubjectId_example", "ExternalId_example") // CreateCbxRedemptionRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxRedemption(context.Background()).CreateCbxRedemptionRequest(createCbxRedemptionRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxRedemption``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxRedemption`: CreateCbxRedemptionResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxRedemption`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxRedemptionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxRedemptionRequest** | **CreateCbxRedemptionRequest** |  | 

### Return type

**CreateCbxRedemptionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxRedemptionQuote

> CreateCbxRedemptionQuoteResponse CreateCbxRedemptionQuote(ctx).CreateCbxRedemptionQuoteRequest(createCbxRedemptionQuoteRequest).Execute()

What a service costs in tokens right now.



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
    createCbxRedemptionQuoteRequest := *openapiclient.NewCreateCbxRedemptionQuoteRequest("ServiceKind_example", float32(123)) // CreateCbxRedemptionQuoteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxRedemptionQuote(context.Background()).CreateCbxRedemptionQuoteRequest(createCbxRedemptionQuoteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxRedemptionQuote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxRedemptionQuote`: CreateCbxRedemptionQuoteResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxRedemptionQuote`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxRedemptionQuoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxRedemptionQuoteRequest** | **CreateCbxRedemptionQuoteRequest** |  | 

### Return type

**CreateCbxRedemptionQuoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxReserve

> CreateCbxReserveResponse CreateCbxReserve(ctx).CreateCbxReserveRequest(createCbxReserveRequest).Execute()

Register your reserve after granting the payout allowance. Verified on chain: mint, delegate and allowance are read from the token account.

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
    createCbxReserveRequest := *openapiclient.NewCreateCbxReserveRequest("ReserveTokenAccount_example") // CreateCbxReserveRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxReserve(context.Background()).CreateCbxReserveRequest(createCbxReserveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxReserve``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxReserve`: CreateCbxReserveResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxReserve`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxReserveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxReserveRequest** | **CreateCbxReserveRequest** |  | 

### Return type

**CreateCbxReserveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxRevenueSweep

> CreateCbxRevenueSweepResponse CreateCbxRevenueSweep(ctx).CreateCbxRevenueSweepRequest(createCbxRevenueSweepRequest).Execute()

Move accrued revenue from the reserve to your revenue wallet.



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
    createCbxRevenueSweepRequest := *openapiclient.NewCreateCbxRevenueSweepRequest() // CreateCbxRevenueSweepRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxRevenueSweep(context.Background()).CreateCbxRevenueSweepRequest(createCbxRevenueSweepRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxRevenueSweep``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxRevenueSweep`: CreateCbxRevenueSweepResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxRevenueSweep`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxRevenueSweepRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxRevenueSweepRequest** | **CreateCbxRevenueSweepRequest** |  | 

### Return type

**CreateCbxRevenueSweepResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxSpend

> CreateCbxSpendResponse CreateCbxSpend(ctx).CreateCbxSpendRequest(createCbxSpendRequest).Execute()

Redeem a user's CBX against an order.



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
    createCbxSpendRequest := *openapiclient.NewCreateCbxSpendRequest("SubjectId_example", interface{}(123), float32(123), "ExternalId_example") // CreateCbxSpendRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxSpend(context.Background()).CreateCbxSpendRequest(createCbxSpendRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxSpend``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxSpend`: CreateCbxSpendResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxSpend`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxSpendRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxSpendRequest** | **CreateCbxSpendRequest** |  | 

### Return type

**CreateCbxSpendResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxSpendReverse

> CreateCbxSpendReverseResponse CreateCbxSpendReverse(ctx, externalId).ReasonRequest(reasonRequest).Execute()

Refund a spend — give the tokens back and claw the skim back.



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
    externalId := "externalId_example" // string | 
    reasonRequest := *openapiclient.NewReasonRequest("Reason_example") // ReasonRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxSpendReverse(context.Background(), externalId).ReasonRequest(reasonRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxSpendReverse``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxSpendReverse`: CreateCbxSpendReverseResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxSpendReverse`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**externalId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxSpendReverseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **reasonRequest** | **ReasonRequest** |  | 

### Return type

**CreateCbxSpendReverseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxStakeTier

> CreateCbxStakeTierResponse CreateCbxStakeTier(ctx).CreateCbxStakeTierRequest(createCbxStakeTierRequest).Execute()

Define a staking tier.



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
    createCbxStakeTierRequest := *openapiclient.NewCreateCbxStakeTierRequest("Slug_example", "Label_example", interface{}(123)) // CreateCbxStakeTierRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxStakeTier(context.Background()).CreateCbxStakeTierRequest(createCbxStakeTierRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxStakeTier``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxStakeTier`: CreateCbxStakeTierResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxStakeTier`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxStakeTierRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxStakeTierRequest** | **CreateCbxStakeTierRequest** |  | 

### Return type

**CreateCbxStakeTierResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxSubject

> CreateCbxSubjectResponse CreateCbxSubject(ctx).CreateCbxSubjectRequest(createCbxSubjectRequest).Execute()

Map one of your user ids to a CBX subject.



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
    createCbxSubjectRequest := *openapiclient.NewCreateCbxSubjectRequest("ExternalUserId_example") // CreateCbxSubjectRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxSubject(context.Background()).CreateCbxSubjectRequest(createCbxSubjectRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxSubject``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxSubject`: CreateCbxSubjectResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxSubject`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxSubjectRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxSubjectRequest** | **CreateCbxSubjectRequest** |  | 

### Return type

**CreateCbxSubjectResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxSubjectGrant

> CreateCbxSubjectGrantResponse CreateCbxSubjectGrant(ctx, subjectId).CreateCbxSubjectGrantRequest(createCbxSubjectGrantRequest).Execute()

Issue grant credit — in-platform, non-withdrawable.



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
    subjectId := "subjectId_example" // string | 
    createCbxSubjectGrantRequest := *openapiclient.NewCreateCbxSubjectGrantRequest(interface{}(123), "Kind_example") // CreateCbxSubjectGrantRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxSubjectGrant(context.Background(), subjectId).CreateCbxSubjectGrantRequest(createCbxSubjectGrantRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxSubjectGrant``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxSubjectGrant`: CreateCbxSubjectGrantResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxSubjectGrant`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxSubjectGrantRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCbxSubjectGrantRequest** | **CreateCbxSubjectGrantRequest** |  | 

### Return type

**CreateCbxSubjectGrantResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxSubjectSpendPlan

> CreateCbxSubjectSpendPlanResponse CreateCbxSubjectSpendPlan(ctx, subjectId).CreateCbxSubjectSpendPlanRequest(createCbxSubjectSpendPlanRequest).Execute()

Which balances would pay for a spend, and in what order.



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
    subjectId := "subjectId_example" // string | 
    createCbxSubjectSpendPlanRequest := *openapiclient.NewCreateCbxSubjectSpendPlanRequest(interface{}(123)) // CreateCbxSubjectSpendPlanRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxSubjectSpendPlan(context.Background(), subjectId).CreateCbxSubjectSpendPlanRequest(createCbxSubjectSpendPlanRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxSubjectSpendPlan``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxSubjectSpendPlan`: CreateCbxSubjectSpendPlanResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxSubjectSpendPlan`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxSubjectSpendPlanRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCbxSubjectSpendPlanRequest** | **CreateCbxSubjectSpendPlanRequest** |  | 

### Return type

**CreateCbxSubjectSpendPlanResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxSubjectStake

> CreateCbxSubjectStakeResponse CreateCbxSubjectStake(ctx, subjectId).CreateCbxSubjectStakeRequest(createCbxSubjectStakeRequest).Execute()

Lock a subject's tokens for a tier.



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
    subjectId := "subjectId_example" // string | 
    createCbxSubjectStakeRequest := *openapiclient.NewCreateCbxSubjectStakeRequest(interface{}(123)) // CreateCbxSubjectStakeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxSubjectStake(context.Background(), subjectId).CreateCbxSubjectStakeRequest(createCbxSubjectStakeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxSubjectStake``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxSubjectStake`: CreateCbxSubjectStakeResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxSubjectStake`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxSubjectStakeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCbxSubjectStakeRequest** | **CreateCbxSubjectStakeRequest** |  | 

### Return type

**CreateCbxSubjectStakeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxSubjectStakeUnstake

> CreateCbxSubjectStakeUnstakeResponse CreateCbxSubjectStakeUnstake(ctx, subjectId).Execute()

Start the cooldown. Tokens unlock when it elapses.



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
    subjectId := "subjectId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxSubjectStakeUnstake(context.Background(), subjectId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxSubjectStakeUnstake``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxSubjectStakeUnstake`: CreateCbxSubjectStakeUnstakeResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxSubjectStakeUnstake`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxSubjectStakeUnstakeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCbxSubjectStakeUnstakeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxWalletChallenge

> CreateCbxWalletChallengeResponse CreateCbxWalletChallenge(ctx).CreateCbxWalletChallengeRequest(createCbxWalletChallengeRequest).Execute()

Start wallet verification. Returns a message for the user to sign.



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
    createCbxWalletChallengeRequest := *openapiclient.NewCreateCbxWalletChallengeRequest("SubjectId_example", "Address_example") // CreateCbxWalletChallengeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxWalletChallenge(context.Background()).CreateCbxWalletChallengeRequest(createCbxWalletChallengeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxWalletChallenge``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxWalletChallenge`: CreateCbxWalletChallengeResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxWalletChallenge`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxWalletChallengeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxWalletChallengeRequest** | **CreateCbxWalletChallengeRequest** |  | 

### Return type

**CreateCbxWalletChallengeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxWalletPaymentConfirm

> CreateCbxWalletPaymentConfirmResponse CreateCbxWalletPaymentConfirm(ctx).CreateCbxWalletPaymentConfirmRequest(createCbxWalletPaymentConfirmRequest).Execute()

Present the signature. Returns a ship / do-not-ship decision.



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
    createCbxWalletPaymentConfirmRequest := *openapiclient.NewCreateCbxWalletPaymentConfirmRequest("ExternalId_example", "TxSig_example") // CreateCbxWalletPaymentConfirmRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxWalletPaymentConfirm(context.Background()).CreateCbxWalletPaymentConfirmRequest(createCbxWalletPaymentConfirmRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxWalletPaymentConfirm``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxWalletPaymentConfirm`: CreateCbxWalletPaymentConfirmResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxWalletPaymentConfirm`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxWalletPaymentConfirmRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxWalletPaymentConfirmRequest** | **CreateCbxWalletPaymentConfirmRequest** |  | 

### Return type

**CreateCbxWalletPaymentConfirmResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxWalletPaymentQuote

> CreateCbxWalletPaymentQuoteResponse CreateCbxWalletPaymentQuote(ctx).CreateCbxWalletPaymentQuoteRequest(createCbxWalletPaymentQuoteRequest).Execute()

Build a transfer for the buyer to sign themselves.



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
    createCbxWalletPaymentQuoteRequest := *openapiclient.NewCreateCbxWalletPaymentQuoteRequest("PayerAddress_example", float32(123)) // CreateCbxWalletPaymentQuoteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxWalletPaymentQuote(context.Background()).CreateCbxWalletPaymentQuoteRequest(createCbxWalletPaymentQuoteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxWalletPaymentQuote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxWalletPaymentQuote`: CreateCbxWalletPaymentQuoteResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxWalletPaymentQuote`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxWalletPaymentQuoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxWalletPaymentQuoteRequest** | **CreateCbxWalletPaymentQuoteRequest** |  | 

### Return type

**CreateCbxWalletPaymentQuoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxWalletPaymentResolve

> CreateCbxWalletPaymentResolveResponse CreateCbxWalletPaymentResolve(ctx, paymentId).CreateCbxWalletPaymentResolveRequest(createCbxWalletPaymentResolveRequest).Execute()

A human decides on a held payment.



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
    paymentId := "paymentId_example" // string | 
    createCbxWalletPaymentResolveRequest := *openapiclient.NewCreateCbxWalletPaymentResolveRequest("Decision_example", "Note_example", "ReviewedBy_example") // CreateCbxWalletPaymentResolveRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxWalletPaymentResolve(context.Background(), paymentId).CreateCbxWalletPaymentResolveRequest(createCbxWalletPaymentResolveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxWalletPaymentResolve``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxWalletPaymentResolve`: CreateCbxWalletPaymentResolveResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxWalletPaymentResolve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**paymentId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxWalletPaymentResolveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createCbxWalletPaymentResolveRequest** | **CreateCbxWalletPaymentResolveRequest** |  | 

### Return type

**CreateCbxWalletPaymentResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCbxWalletVerify

> CreateCbxWalletVerifyResponse CreateCbxWalletVerify(ctx).CreateCbxWalletVerifyRequest(createCbxWalletVerifyRequest).Execute()

Complete wallet verification with the user's signature.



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
    createCbxWalletVerifyRequest := *openapiclient.NewCreateCbxWalletVerifyRequest("SubjectId_example", "WalletId_example", "Signature_example") // CreateCbxWalletVerifyRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.CreateCbxWalletVerify(context.Background()).CreateCbxWalletVerifyRequest(createCbxWalletVerifyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.CreateCbxWalletVerify``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCbxWalletVerify`: CreateCbxWalletVerifyResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.CreateCbxWalletVerify`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateCbxWalletVerifyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createCbxWalletVerifyRequest** | **CreateCbxWalletVerifyRequest** |  | 

### Return type

**CreateCbxWalletVerifyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxAdCredit

> GetCbxAdCreditResponse GetCbxAdCredit(ctx).Execute()

Unspent advertising credit, in cents.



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
    resp, r, err := apiClient.CBXApi.GetCbxAdCredit(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxAdCredit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxAdCredit`: GetCbxAdCreditResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxAdCredit`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxAdCreditRequest struct via the builder pattern


### Return type

**GetCbxAdCreditResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxClaim

> GetCbxClaimResponse GetCbxClaim(ctx, claimId).Execute()

A claim's current state.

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
    claimId := "claimId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.GetCbxClaim(context.Background(), claimId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxClaim``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxClaim`: GetCbxClaimResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxClaim`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**claimId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxClaimRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetCbxClaimResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxCredit

> GetCbxCreditResponse GetCbxCredit(ctx).Execute()

A seller's wholesale credit line.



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
    resp, r, err := apiClient.CBXApi.GetCbxCredit(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxCredit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxCredit`: GetCbxCreditResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxCredit`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxCreditRequest struct via the builder pattern


### Return type

**GetCbxCreditResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxMe

> GetCbxMeResponse GetCbxMe(ctx).Execute()

Identity check — which merchant this key belongs to, and its terms.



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
    resp, r, err := apiClient.CBXApi.GetCbxMe(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxMe``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxMe`: GetCbxMeResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxMe`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxMeRequest struct via the builder pattern


### Return type

**GetCbxMeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxPool

> GetCbxPoolResponse GetCbxPool(ctx).Execute()

Your events-pool balance.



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
    resp, r, err := apiClient.CBXApi.GetCbxPool(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxPool``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxPool`: GetCbxPoolResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxPool`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxPoolRequest struct via the builder pattern


### Return type

**GetCbxPoolResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxRevenue

> GetCbxRevenueResponse GetCbxRevenue(ctx).Execute()

Operator revenue accrued and not yet withdrawn.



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
    resp, r, err := apiClient.CBXApi.GetCbxRevenue(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxRevenue``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxRevenue`: GetCbxRevenueResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxRevenue`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxRevenueRequest struct via the builder pattern


### Return type

**GetCbxRevenueResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxSubjectBalance

> GetCbxSubjectBalanceResponse GetCbxSubjectBalance(ctx, subjectId).Execute()

What a subject holds: pending cents and available CBX.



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
    subjectId := "subjectId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.GetCbxSubjectBalance(context.Background(), subjectId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxSubjectBalance``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxSubjectBalance`: GetCbxSubjectBalanceResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxSubjectBalance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxSubjectBalanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetCbxSubjectBalanceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxSubjectBalanceBySubjectId

> GetCbxSubjectBalanceBySubjectIdResponse GetCbxSubjectBalanceBySubjectId(ctx, subjectId).Execute()

All three balances a subject holds.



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
    subjectId := "subjectId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.GetCbxSubjectBalanceBySubjectId(context.Background(), subjectId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxSubjectBalanceBySubjectId``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxSubjectBalanceBySubjectId`: GetCbxSubjectBalanceBySubjectIdResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxSubjectBalanceBySubjectId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxSubjectBalanceBySubjectIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetCbxSubjectBalanceBySubjectIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxSubjectSpent

> GetCbxSubjectSpentResponse GetCbxSubjectSpent(ctx, subjectId).Execute()

Total CBX a subject has spent in your marketplace.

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
    subjectId := "subjectId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.GetCbxSubjectSpent(context.Background(), subjectId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxSubjectSpent``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxSubjectSpent`: GetCbxSubjectSpentResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxSubjectSpent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxSubjectSpentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetCbxSubjectSpentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxSubjectStake

> GetCbxSubjectStakeResponse GetCbxSubjectStake(ctx, subjectId).Execute()

A subject's staking state and spendable balance.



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
    subjectId := "subjectId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.GetCbxSubjectStake(context.Background(), subjectId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxSubjectStake``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxSubjectStake`: GetCbxSubjectStakeResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxSubjectStake`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxSubjectStakeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetCbxSubjectStakeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxSubjectWallet

> GetCbxSubjectWalletResponse GetCbxSubjectWallet(ctx, subjectId).Execute()

The verified payout address for a subject, if any.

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
    subjectId := "subjectId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.GetCbxSubjectWallet(context.Background(), subjectId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxSubjectWallet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxSubjectWallet`: GetCbxSubjectWalletResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxSubjectWallet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxSubjectWalletRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetCbxSubjectWalletResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetCbxTreasury

> GetCbxTreasuryResponse GetCbxTreasury(ctx).Execute()

Your most recent reserve reconciliation.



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
    resp, r, err := apiClient.CBXApi.GetCbxTreasury(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.GetCbxTreasury``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetCbxTreasury`: GetCbxTreasuryResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.GetCbxTreasury`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetCbxTreasuryRequest struct via the builder pattern


### Return type

**GetCbxTreasuryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxAdCreditLedger

> ListCbxAdCreditLedgerResponse ListCbxAdCreditLedger(ctx).Execute()

Ad-credit movements, newest first.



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
    resp, r, err := apiClient.CBXApi.ListCbxAdCreditLedger(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxAdCreditLedger``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxAdCreditLedger`: ListCbxAdCreditLedgerResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxAdCreditLedger`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxAdCreditLedgerRequest struct via the builder pattern


### Return type

**ListCbxAdCreditLedgerResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxBoosts

> ListCbxBoostsResponse ListCbxBoosts(ctx).Execute()

Your funded cashback boosts, newest first.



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
    resp, r, err := apiClient.CBXApi.ListCbxBoosts(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxBoosts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxBoosts`: ListCbxBoostsResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxBoosts`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxBoostsRequest struct via the builder pattern


### Return type

**ListCbxBoostsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxCampaignPayouts

> ListCbxCampaignPayoutsResponse ListCbxCampaignPayouts(ctx, campaignId).Execute()

What a campaign actually paid, with the weight behind each amount.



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
    campaignId := "campaignId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.ListCbxCampaignPayouts(context.Background(), campaignId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxCampaignPayouts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxCampaignPayouts`: ListCbxCampaignPayoutsResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxCampaignPayouts`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxCampaignPayoutsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListCbxCampaignPayoutsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxCampaigns

> ListCbxCampaignsResponse ListCbxCampaigns(ctx).Execute()

Your campaigns, newest first.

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
    resp, r, err := apiClient.CBXApi.ListCbxCampaigns(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxCampaigns``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxCampaigns`: ListCbxCampaignsResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxCampaigns`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxCampaignsRequest struct via the builder pattern


### Return type

**ListCbxCampaignsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxDisbursementProgress

> ListCbxDisbursementProgressResponse ListCbxDisbursementProgress(ctx).Execute()

How close each rule is to firing — the public counter.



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
    resp, r, err := apiClient.CBXApi.ListCbxDisbursementProgress(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxDisbursementProgress``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxDisbursementProgress`: ListCbxDisbursementProgressResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxDisbursementProgress`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxDisbursementProgressRequest struct via the builder pattern


### Return type

**ListCbxDisbursementProgressResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxDisbursementRules

> ListCbxDisbursementRulesResponse ListCbxDisbursementRules(ctx).Execute()

Threshold rules that fire community distributions.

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
    resp, r, err := apiClient.CBXApi.ListCbxDisbursementRules(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxDisbursementRules``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxDisbursementRules`: ListCbxDisbursementRulesResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxDisbursementRules`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxDisbursementRulesRequest struct via the builder pattern


### Return type

**ListCbxDisbursementRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxEarnTiers

> ListCbxEarnTiersResponse ListCbxEarnTiers(ctx).Execute()

Earn terms on offer — longer maturation, higher rate.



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
    resp, r, err := apiClient.CBXApi.ListCbxEarnTiers(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxEarnTiers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxEarnTiers`: ListCbxEarnTiersResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxEarnTiers`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxEarnTiersRequest struct via the builder pattern


### Return type

**ListCbxEarnTiersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxRedemptionServices

> ListCbxRedemptionServicesResponse ListCbxRedemptionServices(ctx).Execute()

Services payable in CBX, and the discount each carries.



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
    resp, r, err := apiClient.CBXApi.ListCbxRedemptionServices(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxRedemptionServices``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxRedemptionServices`: ListCbxRedemptionServicesResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxRedemptionServices`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxRedemptionServicesRequest struct via the builder pattern


### Return type

**ListCbxRedemptionServicesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxStakeTiers

> ListCbxStakeTiersResponse ListCbxStakeTiers(ctx).Execute()

Staking tiers — what locking tokens buys.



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
    resp, r, err := apiClient.CBXApi.ListCbxStakeTiers(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxStakeTiers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxStakeTiers`: ListCbxStakeTiersResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxStakeTiers`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxStakeTiersRequest struct via the builder pattern


### Return type

**ListCbxStakeTiersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxSubjectGrants

> ListCbxSubjectGrantsResponse ListCbxSubjectGrants(ctx, subjectId).Execute()

Live grants, soonest-expiring first.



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
    subjectId := "subjectId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.ListCbxSubjectGrants(context.Background(), subjectId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxSubjectGrants``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxSubjectGrants`: ListCbxSubjectGrantsResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxSubjectGrants`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxSubjectGrantsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListCbxSubjectGrantsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxSubjectLedger

> ListCbxSubjectLedgerResponse ListCbxSubjectLedger(ctx, subjectId).Limit(limit).Execute()

A subject's CBX ledger, newest first.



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
    subjectId := "subjectId_example" // string | 
    limit := int32(56) // int32 |  (optional) (default to 50)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.CBXApi.ListCbxSubjectLedger(context.Background(), subjectId).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxSubjectLedger``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxSubjectLedger`: ListCbxSubjectLedgerResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxSubjectLedger`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**subjectId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxSubjectLedgerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int32** |  | [default to 50]

### Return type

**ListCbxSubjectLedgerResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCbxWalletPaymentReview

> ListCbxWalletPaymentReviewResponse ListCbxWalletPaymentReview(ctx).Execute()

Payments held for a human — the ops queue.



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
    resp, r, err := apiClient.CBXApi.ListCbxWalletPaymentReview(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `CBXApi.ListCbxWalletPaymentReview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCbxWalletPaymentReview`: ListCbxWalletPaymentReviewResponse
    fmt.Fprintf(os.Stdout, "Response from `CBXApi.ListCbxWalletPaymentReview`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListCbxWalletPaymentReviewRequest struct via the builder pattern


### Return type

**ListCbxWalletPaymentReviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

