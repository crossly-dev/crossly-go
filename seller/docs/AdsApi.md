# \AdsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAdOffsiteCampaign**](AdsApi.md#CreateAdOffsiteCampaign) | **Post** /v1/ads/offsite/campaigns | Launch an offsite campaign for an item.
[**CreateAdOffsiteResume**](AdsApi.md#CreateAdOffsiteResume) | **Post** /v1/ads/offsite/resume | Clear an auto-pause and resume offsite spend.
[**CreateListingAdBulkAdd**](AdsApi.md#CreateListingAdBulkAdd) | **Post** /v1/listing-ads/bulk-add | Add listings to a campaign by master listing id: each listing&#39;s live row on &#x60;platform&#x60; joins campaignId (a Crossly campaign uuid, or the marketplace&#39;s campaign id). A listing not live there is its own failed result.
[**CreateListingAdCampaign**](AdsApi.md#CreateListingAdCampaign) | **Post** /v1/listing-ads/{platform}/campaigns | Create a campaign on the marketplace: program (promoted_listing_rate &#x3D; eBay General, a % of the sale; cpc_campaign &#x3D; eBay Priority, a daily budget), name, ratePct or dailyBudgetCents, startsAt/endsAt, and the program fields. Idempotency-Key supported.
[**CreateListingAdCampaignListing**](AdsApi.md#CreateListingAdCampaignListing) | **Post** /v1/listing-ads/{platform}/campaigns/{campaignId}/listings | Promote listings in a marketplace campaign. platformListingIds are Crossly platform-listing ids on that marketplace; ratePct sets the ad rate (eBay General). One result per listing.
[**CreateListingAdCampaignListingRemove**](AdsApi.md#CreateListingAdCampaignListingRemove) | **Post** /v1/listing-ads/{platform}/campaigns/{campaignId}/listings/remove | Stop promoting listings in a marketplace campaign. One result per listing.
[**CreateMarketplaceAdCampaignEnrol**](AdsApi.md#CreateMarketplaceAdCampaignEnrol) | **Post** /v1/marketplace-ads/{platform}/campaigns/{campaignId}/enrol | Add and remove listings in a marketplace campaign as one reviewed change: add / remove (Crossly platform-listing ids), ratePct, marginGuard (default on: skip a listing whose price minus the ad fee falls below its break-even floor), lowerRateToMargin, dryRun. Returns the plan (create / edit / remove / unchanged / skip) and, unless dryRun, one outcome per change.
[**CreateMarketplaceAdRule**](AdsApi.md#CreateMarketplaceAdRule) | **Post** /v1/marketplace-ads/rules | Create an auto-enrol rule: platform, campaignId, filters (minDaysListed, category, priceMinCents, priceMaxCents, labels), ratePct, maxRateByMargin. It runs daily: matching live listings join the campaign behind the margin guard, and ones it enrolled that stop matching leave. Idempotency-Key supported.
[**CreateMarketplaceAdRuleRun**](AdsApi.md#CreateMarketplaceAdRuleRun) | **Post** /v1/marketplace-ads/rules/{id}/run | Run an auto-enrol rule now. dryRun&#x3D;true returns the plan (create / remove / skip with the reason) and changes nothing.
[**CreateSponsoredAdBillingTopupLink**](AdsApi.md#CreateSponsoredAdBillingTopupLink) | **Post** /v1/sponsored-ads/billing/topup-link | A Stripe Checkout link that adds amountCents ($5–$10,000) to the ad balance when the seller pays it. Nothing is charged until they do. Use an Idempotency-Key to get the same link back on a retry.
[**CreateSponsoredAdBoostRemove**](AdsApi.md#CreateSponsoredAdBoostRemove) | **Post** /v1/sponsored-ads/boosts/remove | Stop boosting listings in bulk.
[**CreateSponsoredAdCampaign**](AdsApi.md#CreateSponsoredAdCampaign) | **Post** /v1/sponsored-ads/campaigns | Create a Sponsored Listings campaign: name, dailyBudgetCents (≥100), optional totalBudgetCents, defaultBidCents (5–10000; the max bid under bidStrategy \&quot;auto\&quot;), placements (search, browse, product_page, home_rail, storefront, worlds_surface), goal (sales | visits), optional targetCategories / targetRegions (ISO countries) / targetDevices (mobile, desktop, app), optional startsAt/endsAt, listings [{platformListingId, bidCents?, boostBps? (100–2000, pay-on-sale Boost; null clears)}], keywords [{keyword, matchType broad|phrase|exact, negative?, bidCents?}], worldTargets [{kind showroom|convention, id, bidCents?, status?}] (your showroom or a convention you host, promoted in the Crossly World directory; at least one listing or world target), status active|draft. A catalog boost: targetType \&quot;wholesale_catalog\&quot; + targetCatalogId (your catalog), no listings, keywords or world targets; it ranks Sponsored in the wholesale directory. bidStrategy defaults to your account default. Clicks are charged from your ad funds (ad balance and/or CBX, ad credit first); with none it waits as out_of_budget.
[**CreateSponsoredAdCampaignDuplicate**](AdsApi.md#CreateSponsoredAdCampaignDuplicate) | **Post** /v1/sponsored-ads/campaigns/{id}/duplicate | Copy a campaign (settings, listings, keywords) as a new draft.
[**CreateSponsoredAdCampaignStatus**](AdsApi.md#CreateSponsoredAdCampaignStatus) | **Post** /v1/sponsored-ads/campaigns/{id}/status | Set a campaign active (launch/resume), paused, or ended (final). Resuming with no ad funds to pay for clicks leaves it out_of_budget until you top up.
[**DeleteMarketplaceAdRule**](AdsApi.md#DeleteMarketplaceAdRule) | **Delete** /v1/marketplace-ads/rules/{id} | Delete an auto-enrol rule. Listings it enrolled stay in the campaign.
[**GetAdOffsite**](AdsApi.md#GetAdOffsite) | **Get** /v1/ads/offsite | Your offsite-ads opt-in and its terms.
[**GetAdOffsiteEligibility**](AdsApi.md#GetAdOffsiteEligibility) | **Get** /v1/ads/offsite/eligibility | Whether an item can run offsite, and why not.
[**GetAdOffsiteReport**](AdsApi.md#GetAdOffsiteReport) | **Get** /v1/ads/offsite/report | What your offsite budget bought — including the misses.
[**GetListingAdListing**](AdsApi.md#GetListingAdListing) | **Get** /v1/listing-ads/listings/{listingId} | Every promotion of one listing: its Crossly campaigns and Boost, and each marketplace ad with status, campaign, rate and last sync.
[**GetMarketplaceAdCampaign**](AdsApi.md#GetMarketplaceAdCampaign) | **Get** /v1/marketplace-ads/{platform}/campaigns/{campaignId} | One marketplace campaign with its listings enrolled, sales while promoted and estimated ad fees (30 days).
[**GetMarketplaceAdRule**](AdsApi.md#GetMarketplaceAdRule) | **Get** /v1/marketplace-ads/rules/{id} | One auto-enrol rule.
[**GetSponsoredAdBilling**](AdsApi.md#GetSponsoredAdBilling) | **Get** /v1/sponsored-ads/billing | What pays for your ads: headroom across the billing rails (ad balance and/or CBX), unbilled click spend, settlement charges, daily spend, Boost fees and CBX ad-credit grants; funds is the full funds summary (same as /v1/sponsored-ads/funds). refresh&#x3D;true re-reads the balance.
[**GetSponsoredAdBillingStatement**](AdsApi.md#GetSponsoredAdBillingStatement) | **Get** /v1/sponsored-ads/billing/statements/{month} | One month&#39;s ads statement: opening and closing ad balance, top-ups, click spend by campaign, how clicks were paid, credits, refunds and Boost fees.
[**GetSponsoredAdBillingStatementPdf**](AdsApi.md#GetSponsoredAdBillingStatementPdf) | **Get** /v1/sponsored-ads/billing/statements/{month}/pdf | One month&#39;s ads statement as a PDF.
[**GetSponsoredAdBillingTopupReceipt**](AdsApi.md#GetSponsoredAdBillingTopupReceipt) | **Get** /v1/sponsored-ads/billing/topups/{id}/receipt | One ad balance top-up&#39;s receipt as a PDF (each top-up in the billing history carries its id and receipt number).
[**GetSponsoredAdCampaign**](AdsApi.md#GetSponsoredAdCampaign) | **Get** /v1/sponsored-ads/campaigns/{id} | One campaign: settings, its listings (bid, suggested bid, live, per-listing stats) and keywords. A catalog boost (targetType wholesale_catalog) has &#x60;catalogs&#x60;: per boosted catalog impressions, clicks, spend, attributed trade orders and revenue, CTR and ROAS.
[**GetSponsoredAdFund**](AdsApi.md#GetSponsoredAdFund) | **Get** /v1/sponsored-ads/funds | What can pay for clicks now: the billing rails in effect (ad balance and/or CBX), the ad balance and ad credit, CBX headroom, unbilled clicks, available cents, auto top-up, the saved payment method and the refundable balance. refresh&#x3D;true re-reads CBX.
[**GetSponsoredAdReport**](AdsApi.md#GetSponsoredAdReport) | **Get** /v1/sponsored-ads/report | Sponsored report for a range: totals (spend, impressions, clicks, CTR, average CPC, attributed orders and revenue, ROAS), a zero-filled daily series, per-campaign rows (targetType listings | wholesale_catalog) and &#x60;catalogs&#x60;, one row per boosted catalog. Listing orders are Crossly purchases of the advertised listing within 7 days of a click by the same buyer; catalog orders are trade orders with that seller within 7 days of a catalog click by the same buyer. Catalog impressions count once per viewer per day.
[**GetSponsoredAdSetting**](AdsApi.md#GetSponsoredAdSetting) | **Get** /v1/sponsored-ads/settings | Ads quick settings: adsPaused, accountDailyCapCents and spentTodayCents, defaultBidStrategy, autoTopup.
[**ListListingAdCampaigns**](AdsApi.md#ListListingAdCampaigns) | **Get** /v1/listing-ads/{platform}/campaigns | Your ad campaigns on one marketplace (cached up to 15 minutes; refresh&#x3D;true asks the marketplace now).
[**ListListingAdPlatforms**](AdsApi.md#ListListingAdPlatforms) | **Get** /v1/listing-ads/platforms | The ads registry: each marketplace that sells promotion, its programs (kind, scope, campaign and listing fields), which verbs are wired / need a capture / are unsupported, and whether you are connected there.
[**ListMarketplaceAdCampaignCandidates**](AdsApi.md#ListMarketplaceAdCampaignCandidates) | **Get** /v1/marketplace-ads/{platform}/campaigns/{campaignId}/candidates | Your live listings on that marketplace that are not in this campaign (otherCampaignId when they sit in another).
[**ListMarketplaceAdCampaignListings**](AdsApi.md#ListMarketplaceAdCampaignListings) | **Get** /v1/marketplace-ads/{platform}/campaigns/{campaignId}/listings | A marketplace campaign&#39;s enrolled listings: price, ad status, rate, the rule that enrolled it. Filters q, status; paged.
[**ListMarketplaceAdRules**](AdsApi.md#ListMarketplaceAdRules) | **Get** /v1/marketplace-ads/rules | The store&#39;s auto-enrol rules for marketplace campaigns, with each one&#39;s last run.
[**ListMarketplaceAds**](AdsApi.md#ListMarketplaceAds) | **Get** /v1/marketplace-ads | Every marketplace ad campaign in one list: platform, name, program, status, ad rate or budget, listings enrolled, sales while promoted and estimated ad fees over &#x60;days&#x60;. A marketplace Crossly cannot manage yet is one row with its state (not_connected, needs_capture, not_supported, error). Filters q, platform, status; sort platform | name | sales | listings; paged.
[**ListSponsoredAdBillingHistory**](AdsApi.md#ListSponsoredAdBillingHistory) | **Get** /v1/sponsored-ads/billing/history | Billing history newest first: top-ups (status, receipt number), click charges (how each was paid: ad balance, credit, CBX, written off), credits, refunds and Boost fees. kind filters; before (ISO time) pages; limit ≤ 100.
[**ListSponsoredAdBillingStatements**](AdsApi.md#ListSponsoredAdBillingStatements) | **Get** /v1/sponsored-ads/billing/statements | Months (YYYY-MM) with any ad billing activity, newest first.
[**ListSponsoredAdBoosts**](AdsApi.md#ListSponsoredAdBoosts) | **Get** /v1/sponsored-ads/boosts | Boosted (pay-on-sale) listings: the rate, sales and fees taken so far. A boost lifts organic ranking by up to 10% and costs its rate only when the listing sells on Crossly.
[**ListSponsoredAdCampaigns**](AdsApi.md#ListSponsoredAdCampaigns) | **Get** /v1/sponsored-ads/campaigns | Your Sponsored Listings campaigns with status, pacing (spent today, daily cap reached), budgets, bids, placements and stats for the range (from/to, YYYY-MM-DD; default last 30 days).
[**ListSponsoredAdListings**](AdsApi.md#ListSponsoredAdListings) | **Get** /v1/sponsored-ads/listings | Per-listing ad performance across campaigns for a range, plus suggestions: live listings with views but few sales that are not sponsored yet, with a suggested bid.
[**UpdateAdOffsite**](AdsApi.md#UpdateAdOffsite) | **Put** /v1/ads/offsite | Turn offsite ads on or off. Yours alone to set.
[**UpdateListingAdCampaign**](AdsApi.md#UpdateListingAdCampaign) | **Patch** /v1/listing-ads/{platform}/campaigns/{campaignId} | Change a marketplace campaign: name, dailyBudgetCents, endsAt (null clears), status paused | running | ended.
[**UpdateListingAdListingRate**](AdsApi.md#UpdateListingAdListingRate) | **Put** /v1/listing-ads/{platform}/listings/{platformListingId}/rate | Change one promoted listing&#39;s ad rate (percent of the sale) in the campaign it is in.
[**UpdateMarketplaceAdRule**](AdsApi.md#UpdateMarketplaceAdRule) | **Patch** /v1/marketplace-ads/rules/{id} | Change an auto-enrol rule: name, campaignId, filters, ratePct, maxRateByMargin, enabled.
[**UpdateSponsoredAdBillingAutoTopup**](AdsApi.md#UpdateSponsoredAdBillingAutoTopup) | **Put** /v1/sponsored-ads/billing/auto-topup | Auto top-up: enabled, thresholdCents (top up when the ad balance drops below it), amountCents (how much). Needs a saved payment method (the first top-up saves it).
[**UpdateSponsoredAdBoost**](AdsApi.md#UpdateSponsoredAdBoost) | **Put** /v1/sponsored-ads/boosts | Boost listings in bulk (platformListingIds, upliftBps 100–2000 &#x3D; 1–20%), or change their rate. Your own live Crossly listings only.
[**UpdateSponsoredAdCampaign**](AdsApi.md#UpdateSponsoredAdCampaign) | **Patch** /v1/sponsored-ads/campaigns/{id} | Edit a campaign. Any of the create fields; listings and keywords, when given, replace the current set. Raising the total budget resumes a campaign stopped by it.
[**UpdateSponsoredAdSetting**](AdsApi.md#UpdateSponsoredAdSetting) | **Patch** /v1/sponsored-ads/settings | Change ads quick settings: adsPaused (pause / resume every ad), accountDailyCapCents (null &#x3D; no cap), defaultBidStrategy (auto | manual) for new campaigns, autoTopup {enabled, thresholdCents?, amountCents?}, railPreference (cash_first | cbx_first, both rails live only).



## CreateAdOffsiteCampaign

> CreateAdOffsiteCampaignResponse CreateAdOffsiteCampaign(ctx).CreateAdOffsiteCampaignRequest(createAdOffsiteCampaignRequest).Execute()

Launch an offsite campaign for an item.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createAdOffsiteCampaignRequest := *openapiclient.NewCreateAdOffsiteCampaignRequest("Network_example", "Category_example", "Title_example", float32(123), "LandingUrl_example", float32(123)) // CreateAdOffsiteCampaignRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateAdOffsiteCampaign(context.Background()).CreateAdOffsiteCampaignRequest(createAdOffsiteCampaignRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateAdOffsiteCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAdOffsiteCampaign`: CreateAdOffsiteCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateAdOffsiteCampaign`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateAdOffsiteCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createAdOffsiteCampaignRequest** | **CreateAdOffsiteCampaignRequest** |  | 

### Return type

**CreateAdOffsiteCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateAdOffsiteResume

> CreateAdOffsiteResumeResponse CreateAdOffsiteResume(ctx).Execute()

Clear an auto-pause and resume offsite spend.



### Example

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
    resp, r, err := apiClient.AdsApi.CreateAdOffsiteResume(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateAdOffsiteResume``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAdOffsiteResume`: CreateAdOffsiteResumeResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateAdOffsiteResume`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAdOffsiteResumeRequest struct via the builder pattern


### Return type

**CreateAdOffsiteResumeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingAdBulkAdd

> CreateListingAdBulkAddResponse CreateListingAdBulkAdd(ctx).CreateListingAdBulkAddRequest(createListingAdBulkAddRequest).Execute()

Add listings to a campaign by master listing id: each listing's live row on `platform` joins campaignId (a Crossly campaign uuid, or the marketplace's campaign id). A listing not live there is its own failed result.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingAdBulkAddRequest := *openapiclient.NewCreateListingAdBulkAddRequest("Platform_example", "CampaignId_example", []string{"ListingIds_example"}) // CreateListingAdBulkAddRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateListingAdBulkAdd(context.Background()).CreateListingAdBulkAddRequest(createListingAdBulkAddRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateListingAdBulkAdd``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingAdBulkAdd`: CreateListingAdBulkAddResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateListingAdBulkAdd`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingAdBulkAddRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingAdBulkAddRequest** | **CreateListingAdBulkAddRequest** |  | 

### Return type

**CreateListingAdBulkAddResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingAdCampaign

> CreateListingAdCampaignResponse CreateListingAdCampaign(ctx, platform).CreateListingAdCampaignRequest(createListingAdCampaignRequest).Execute()

Create a campaign on the marketplace: program (promoted_listing_rate = eBay General, a % of the sale; cpc_campaign = eBay Priority, a daily budget), name, ratePct or dailyBudgetCents, startsAt/endsAt, and the program fields. Idempotency-Key supported.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    createListingAdCampaignRequest := *openapiclient.NewCreateListingAdCampaignRequest("Program_example", "Name_example") // CreateListingAdCampaignRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateListingAdCampaign(context.Background(), platform).CreateListingAdCampaignRequest(createListingAdCampaignRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateListingAdCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingAdCampaign`: CreateListingAdCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateListingAdCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingAdCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingAdCampaignRequest** | **CreateListingAdCampaignRequest** |  | 

### Return type

**CreateListingAdCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingAdCampaignListing

> CreateListingAdCampaignListingResponse CreateListingAdCampaignListing(ctx, platform, campaignId).CreateListingAdCampaignListingRequest(createListingAdCampaignListingRequest).Execute()

Promote listings in a marketplace campaign. platformListingIds are Crossly platform-listing ids on that marketplace; ratePct sets the ad rate (eBay General). One result per listing.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    campaignId := "campaignId_example" // string | 
    createListingAdCampaignListingRequest := *openapiclient.NewCreateListingAdCampaignListingRequest([]string{"PlatformListingIds_example"}) // CreateListingAdCampaignListingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateListingAdCampaignListing(context.Background(), platform, campaignId).CreateListingAdCampaignListingRequest(createListingAdCampaignListingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateListingAdCampaignListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingAdCampaignListing`: CreateListingAdCampaignListingResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateListingAdCampaignListing`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingAdCampaignListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createListingAdCampaignListingRequest** | **CreateListingAdCampaignListingRequest** |  | 

### Return type

**CreateListingAdCampaignListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingAdCampaignListingRemove

> CreateListingAdCampaignListingResponse CreateListingAdCampaignListingRemove(ctx, platform, campaignId).CreateSponsoredAdBoostRemoveRequest(createSponsoredAdBoostRemoveRequest).Execute()

Stop promoting listings in a marketplace campaign. One result per listing.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    campaignId := "campaignId_example" // string | 
    createSponsoredAdBoostRemoveRequest := *openapiclient.NewCreateSponsoredAdBoostRemoveRequest([]string{"PlatformListingIds_example"}) // CreateSponsoredAdBoostRemoveRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateListingAdCampaignListingRemove(context.Background(), platform, campaignId).CreateSponsoredAdBoostRemoveRequest(createSponsoredAdBoostRemoveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateListingAdCampaignListingRemove``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingAdCampaignListingRemove`: CreateListingAdCampaignListingResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateListingAdCampaignListingRemove`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingAdCampaignListingRemoveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createSponsoredAdBoostRemoveRequest** | **CreateSponsoredAdBoostRemoveRequest** |  | 

### Return type

**CreateListingAdCampaignListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketplaceAdCampaignEnrol

> CreateMarketplaceAdCampaignEnrolResponse CreateMarketplaceAdCampaignEnrol(ctx, platform, campaignId).CreateMarketplaceAdCampaignEnrolRequest(createMarketplaceAdCampaignEnrolRequest).Execute()

Add and remove listings in a marketplace campaign as one reviewed change: add / remove (Crossly platform-listing ids), ratePct, marginGuard (default on: skip a listing whose price minus the ad fee falls below its break-even floor), lowerRateToMargin, dryRun. Returns the plan (create / edit / remove / unchanged / skip) and, unless dryRun, one outcome per change.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    campaignId := "campaignId_example" // string | 
    createMarketplaceAdCampaignEnrolRequest := *openapiclient.NewCreateMarketplaceAdCampaignEnrolRequest() // CreateMarketplaceAdCampaignEnrolRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateMarketplaceAdCampaignEnrol(context.Background(), platform, campaignId).CreateMarketplaceAdCampaignEnrolRequest(createMarketplaceAdCampaignEnrolRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateMarketplaceAdCampaignEnrol``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketplaceAdCampaignEnrol`: CreateMarketplaceAdCampaignEnrolResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateMarketplaceAdCampaignEnrol`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketplaceAdCampaignEnrolRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createMarketplaceAdCampaignEnrolRequest** | **CreateMarketplaceAdCampaignEnrolRequest** |  | 

### Return type

**CreateMarketplaceAdCampaignEnrolResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketplaceAdRule

> MarketplaceAdRuleResponse CreateMarketplaceAdRule(ctx).CreateMarketplaceAdRuleRequest(createMarketplaceAdRuleRequest).Execute()

Create an auto-enrol rule: platform, campaignId, filters (minDaysListed, category, priceMinCents, priceMaxCents, labels), ratePct, maxRateByMargin. It runs daily: matching live listings join the campaign behind the margin guard, and ones it enrolled that stop matching leave. Idempotency-Key supported.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createMarketplaceAdRuleRequest := *openapiclient.NewCreateMarketplaceAdRuleRequest("Name_example", "Platform_example", "CampaignId_example") // CreateMarketplaceAdRuleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateMarketplaceAdRule(context.Background()).CreateMarketplaceAdRuleRequest(createMarketplaceAdRuleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateMarketplaceAdRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketplaceAdRule`: MarketplaceAdRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateMarketplaceAdRule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketplaceAdRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createMarketplaceAdRuleRequest** | **CreateMarketplaceAdRuleRequest** |  | 

### Return type

**MarketplaceAdRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateMarketplaceAdRuleRun

> CreateMarketplaceAdRuleRunResponse CreateMarketplaceAdRuleRun(ctx, id).CreateMarketplaceAdRuleRunRequest(createMarketplaceAdRuleRunRequest).Execute()

Run an auto-enrol rule now. dryRun=true returns the plan (create / remove / skip with the reason) and changes nothing.

### Example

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
    createMarketplaceAdRuleRunRequest := *openapiclient.NewCreateMarketplaceAdRuleRunRequest() // CreateMarketplaceAdRuleRunRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateMarketplaceAdRuleRun(context.Background(), id).CreateMarketplaceAdRuleRunRequest(createMarketplaceAdRuleRunRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateMarketplaceAdRuleRun``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateMarketplaceAdRuleRun`: CreateMarketplaceAdRuleRunResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateMarketplaceAdRuleRun`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateMarketplaceAdRuleRunRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createMarketplaceAdRuleRunRequest** | **CreateMarketplaceAdRuleRunRequest** |  | 

### Return type

**CreateMarketplaceAdRuleRunResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSponsoredAdBillingTopupLink

> CreateSponsoredAdBillingTopupLinkResponse CreateSponsoredAdBillingTopupLink(ctx).CreateSponsoredAdBillingTopupLinkRequest(createSponsoredAdBillingTopupLinkRequest).Execute()

A Stripe Checkout link that adds amountCents ($5–$10,000) to the ad balance when the seller pays it. Nothing is charged until they do. Use an Idempotency-Key to get the same link back on a retry.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createSponsoredAdBillingTopupLinkRequest := *openapiclient.NewCreateSponsoredAdBillingTopupLinkRequest(float32(123)) // CreateSponsoredAdBillingTopupLinkRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateSponsoredAdBillingTopupLink(context.Background()).CreateSponsoredAdBillingTopupLinkRequest(createSponsoredAdBillingTopupLinkRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateSponsoredAdBillingTopupLink``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSponsoredAdBillingTopupLink`: CreateSponsoredAdBillingTopupLinkResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateSponsoredAdBillingTopupLink`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSponsoredAdBillingTopupLinkRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSponsoredAdBillingTopupLinkRequest** | **CreateSponsoredAdBillingTopupLinkRequest** |  | 

### Return type

**CreateSponsoredAdBillingTopupLinkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSponsoredAdBoostRemove

> CreateSponsoredAdBoostRemoveResponse CreateSponsoredAdBoostRemove(ctx).CreateSponsoredAdBoostRemoveRequest(createSponsoredAdBoostRemoveRequest).Execute()

Stop boosting listings in bulk.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createSponsoredAdBoostRemoveRequest := *openapiclient.NewCreateSponsoredAdBoostRemoveRequest([]string{"PlatformListingIds_example"}) // CreateSponsoredAdBoostRemoveRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateSponsoredAdBoostRemove(context.Background()).CreateSponsoredAdBoostRemoveRequest(createSponsoredAdBoostRemoveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateSponsoredAdBoostRemove``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSponsoredAdBoostRemove`: CreateSponsoredAdBoostRemoveResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateSponsoredAdBoostRemove`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSponsoredAdBoostRemoveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSponsoredAdBoostRemoveRequest** | **CreateSponsoredAdBoostRemoveRequest** |  | 

### Return type

**CreateSponsoredAdBoostRemoveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSponsoredAdCampaign

> SponsoredAdCampaignResponse CreateSponsoredAdCampaign(ctx).CreateSponsoredAdCampaignRequest(createSponsoredAdCampaignRequest).Execute()

Create a Sponsored Listings campaign: name, dailyBudgetCents (≥100), optional totalBudgetCents, defaultBidCents (5–10000; the max bid under bidStrategy \"auto\"), placements (search, browse, product_page, home_rail, storefront, worlds_surface), goal (sales | visits), optional targetCategories / targetRegions (ISO countries) / targetDevices (mobile, desktop, app), optional startsAt/endsAt, listings [{platformListingId, bidCents?, boostBps? (100–2000, pay-on-sale Boost; null clears)}], keywords [{keyword, matchType broad|phrase|exact, negative?, bidCents?}], worldTargets [{kind showroom|convention, id, bidCents?, status?}] (your showroom or a convention you host, promoted in the Crossly World directory; at least one listing or world target), status active|draft. A catalog boost: targetType \"wholesale_catalog\" + targetCatalogId (your catalog), no listings, keywords or world targets; it ranks Sponsored in the wholesale directory. bidStrategy defaults to your account default. Clicks are charged from your ad funds (ad balance and/or CBX, ad credit first); with none it waits as out_of_budget.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createSponsoredAdCampaignRequest := *openapiclient.NewCreateSponsoredAdCampaignRequest("Name_example", int32(123), int32(123)) // CreateSponsoredAdCampaignRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.CreateSponsoredAdCampaign(context.Background()).CreateSponsoredAdCampaignRequest(createSponsoredAdCampaignRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateSponsoredAdCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSponsoredAdCampaign`: SponsoredAdCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateSponsoredAdCampaign`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateSponsoredAdCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSponsoredAdCampaignRequest** | **CreateSponsoredAdCampaignRequest** |  | 

### Return type

**SponsoredAdCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSponsoredAdCampaignDuplicate

> SponsoredAdCampaignResponse CreateSponsoredAdCampaignDuplicate(ctx, id).Execute()

Copy a campaign (settings, listings, keywords) as a new draft.

### Example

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
    resp, r, err := apiClient.AdsApi.CreateSponsoredAdCampaignDuplicate(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateSponsoredAdCampaignDuplicate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSponsoredAdCampaignDuplicate`: SponsoredAdCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateSponsoredAdCampaignDuplicate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSponsoredAdCampaignDuplicateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**SponsoredAdCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSponsoredAdCampaignStatus

> SponsoredAdCampaignResponse CreateSponsoredAdCampaignStatus(ctx, id).Execute()

Set a campaign active (launch/resume), paused, or ended (final). Resuming with no ad funds to pay for clicks leaves it out_of_budget until you top up.

### Example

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
    resp, r, err := apiClient.AdsApi.CreateSponsoredAdCampaignStatus(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.CreateSponsoredAdCampaignStatus``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSponsoredAdCampaignStatus`: SponsoredAdCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.CreateSponsoredAdCampaignStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSponsoredAdCampaignStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**SponsoredAdCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteMarketplaceAdRule

> DeleteStoryResponse DeleteMarketplaceAdRule(ctx, id).Execute()

Delete an auto-enrol rule. Listings it enrolled stay in the campaign.

### Example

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
    resp, r, err := apiClient.AdsApi.DeleteMarketplaceAdRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.DeleteMarketplaceAdRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteMarketplaceAdRule`: DeleteStoryResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.DeleteMarketplaceAdRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteMarketplaceAdRuleRequest struct via the builder pattern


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


## GetAdOffsite

> GetAdOffsiteResponse GetAdOffsite(ctx).Execute()

Your offsite-ads opt-in and its terms.



### Example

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
    resp, r, err := apiClient.AdsApi.GetAdOffsite(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetAdOffsite``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAdOffsite`: GetAdOffsiteResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetAdOffsite`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAdOffsiteRequest struct via the builder pattern


### Return type

**GetAdOffsiteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAdOffsiteEligibility

> GetAdOffsiteEligibilityResponse GetAdOffsiteEligibility(ctx).Network(network).Category(category).Execute()

Whether an item can run offsite, and why not.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    network := "network_example" // string | 
    category := "category_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetAdOffsiteEligibility(context.Background()).Network(network).Category(category).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetAdOffsiteEligibility``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAdOffsiteEligibility`: GetAdOffsiteEligibilityResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetAdOffsiteEligibility`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAdOffsiteEligibilityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **network** | **string** |  | 
 **category** | **string** |  | 

### Return type

**GetAdOffsiteEligibilityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetAdOffsiteReport

> GetAdOffsiteReportResponse GetAdOffsiteReport(ctx).Execute()

What your offsite budget bought — including the misses.



### Example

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
    resp, r, err := apiClient.AdsApi.GetAdOffsiteReport(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetAdOffsiteReport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetAdOffsiteReport`: GetAdOffsiteReportResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetAdOffsiteReport`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAdOffsiteReportRequest struct via the builder pattern


### Return type

**GetAdOffsiteReportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingAdListing

> GetListingAdListingResponse GetListingAdListing(ctx, listingId).Execute()

Every promotion of one listing: its Crossly campaigns and Boost, and each marketplace ad with status, campaign, rate and last sync.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    listingId := "listingId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetListingAdListing(context.Background(), listingId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetListingAdListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingAdListing`: GetListingAdListingResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetListingAdListing`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**listingId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingAdListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetListingAdListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMarketplaceAdCampaign

> GetMarketplaceAdCampaignResponse GetMarketplaceAdCampaign(ctx, platform, campaignId).Execute()

One marketplace campaign with its listings enrolled, sales while promoted and estimated ad fees (30 days).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    campaignId := "campaignId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetMarketplaceAdCampaign(context.Background(), platform, campaignId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetMarketplaceAdCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMarketplaceAdCampaign`: GetMarketplaceAdCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetMarketplaceAdCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMarketplaceAdCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**GetMarketplaceAdCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMarketplaceAdRule

> MarketplaceAdRuleResponse GetMarketplaceAdRule(ctx, id).Execute()

One auto-enrol rule.

### Example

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
    resp, r, err := apiClient.AdsApi.GetMarketplaceAdRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetMarketplaceAdRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMarketplaceAdRule`: MarketplaceAdRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetMarketplaceAdRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMarketplaceAdRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**MarketplaceAdRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSponsoredAdBilling

> GetSponsoredAdBillingResponse GetSponsoredAdBilling(ctx).Refresh(refresh).Execute()

What pays for your ads: headroom across the billing rails (ad balance and/or CBX), unbilled click spend, settlement charges, daily spend, Boost fees and CBX ad-credit grants; funds is the full funds summary (same as /v1/sponsored-ads/funds). refresh=true re-reads the balance.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    refresh := true // bool |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetSponsoredAdBilling(context.Background()).Refresh(refresh).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetSponsoredAdBilling``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSponsoredAdBilling`: GetSponsoredAdBillingResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetSponsoredAdBilling`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetSponsoredAdBillingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **refresh** | **bool** |  | 

### Return type

**GetSponsoredAdBillingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSponsoredAdBillingStatement

> GetSponsoredAdBillingStatementResponse GetSponsoredAdBillingStatement(ctx, month).Execute()

One month's ads statement: opening and closing ad balance, top-ups, click spend by campaign, how clicks were paid, credits, refunds and Boost fees.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    month := "month_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetSponsoredAdBillingStatement(context.Background(), month).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetSponsoredAdBillingStatement``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSponsoredAdBillingStatement`: GetSponsoredAdBillingStatementResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetSponsoredAdBillingStatement`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**month** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSponsoredAdBillingStatementRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetSponsoredAdBillingStatementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSponsoredAdBillingStatementPdf

> *os.File GetSponsoredAdBillingStatementPdf(ctx, month).Execute()

One month's ads statement as a PDF.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    month := "month_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetSponsoredAdBillingStatementPdf(context.Background(), month).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetSponsoredAdBillingStatementPdf``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSponsoredAdBillingStatementPdf`: *os.File
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetSponsoredAdBillingStatementPdf`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**month** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSponsoredAdBillingStatementPdfRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

***os.File**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/pdf, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSponsoredAdBillingTopupReceipt

> *os.File GetSponsoredAdBillingTopupReceipt(ctx, id).Execute()

One ad balance top-up's receipt as a PDF (each top-up in the billing history carries its id and receipt number).

### Example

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
    resp, r, err := apiClient.AdsApi.GetSponsoredAdBillingTopupReceipt(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetSponsoredAdBillingTopupReceipt``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSponsoredAdBillingTopupReceipt`: *os.File
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetSponsoredAdBillingTopupReceipt`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSponsoredAdBillingTopupReceiptRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

***os.File**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/pdf, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSponsoredAdCampaign

> SponsoredAdCampaignResponse GetSponsoredAdCampaign(ctx, id).From(from).To(to).Execute()

One campaign: settings, its listings (bid, suggested bid, live, per-listing stats) and keywords. A catalog boost (targetType wholesale_catalog) has `catalogs`: per boosted catalog impressions, clicks, spend, attributed trade orders and revenue, CTR and ROAS.

### Example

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
    from := "from_example" // string |  (optional)
    to := "to_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetSponsoredAdCampaign(context.Background(), id).From(from).To(to).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetSponsoredAdCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSponsoredAdCampaign`: SponsoredAdCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetSponsoredAdCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSponsoredAdCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **from** | **string** |  | 
 **to** | **string** |  | 

### Return type

**SponsoredAdCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSponsoredAdFund

> GetSponsoredAdFundResponse GetSponsoredAdFund(ctx).Refresh(refresh).Execute()

What can pay for clicks now: the billing rails in effect (ad balance and/or CBX), the ad balance and ad credit, CBX headroom, unbilled clicks, available cents, auto top-up, the saved payment method and the refundable balance. refresh=true re-reads CBX.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    refresh := true // bool |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetSponsoredAdFund(context.Background()).Refresh(refresh).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetSponsoredAdFund``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSponsoredAdFund`: GetSponsoredAdFundResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetSponsoredAdFund`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetSponsoredAdFundRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **refresh** | **bool** |  | 

### Return type

**GetSponsoredAdFundResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSponsoredAdReport

> GetSponsoredAdReportResponse GetSponsoredAdReport(ctx).From(from).To(to).Execute()

Sponsored report for a range: totals (spend, impressions, clicks, CTR, average CPC, attributed orders and revenue, ROAS), a zero-filled daily series, per-campaign rows (targetType listings | wholesale_catalog) and `catalogs`, one row per boosted catalog. Listing orders are Crossly purchases of the advertised listing within 7 days of a click by the same buyer; catalog orders are trade orders with that seller within 7 days of a catalog click by the same buyer. Catalog impressions count once per viewer per day.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    from := "from_example" // string |  (optional)
    to := "to_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.GetSponsoredAdReport(context.Background()).From(from).To(to).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetSponsoredAdReport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSponsoredAdReport`: GetSponsoredAdReportResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetSponsoredAdReport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetSponsoredAdReportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string** |  | 
 **to** | **string** |  | 

### Return type

**GetSponsoredAdReportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSponsoredAdSetting

> SponsoredAdResponse GetSponsoredAdSetting(ctx).Execute()

Ads quick settings: adsPaused, accountDailyCapCents and spentTodayCents, defaultBidStrategy, autoTopup.

### Example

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
    resp, r, err := apiClient.AdsApi.GetSponsoredAdSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.GetSponsoredAdSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSponsoredAdSetting`: SponsoredAdResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.GetSponsoredAdSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSponsoredAdSettingRequest struct via the builder pattern


### Return type

**SponsoredAdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingAdCampaigns

> ListListingAdCampaignsResponse ListListingAdCampaigns(ctx, platform).Refresh(refresh).Execute()

Your ad campaigns on one marketplace (cached up to 15 minutes; refresh=true asks the marketplace now).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    refresh := "refresh_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.ListListingAdCampaigns(context.Background(), platform).Refresh(refresh).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListListingAdCampaigns``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingAdCampaigns`: ListListingAdCampaignsResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListListingAdCampaigns`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListListingAdCampaignsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **refresh** | **string** |  | 

### Return type

**ListListingAdCampaignsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingAdPlatforms

> ListListingAdPlatformsResponse ListListingAdPlatforms(ctx).Execute()

The ads registry: each marketplace that sells promotion, its programs (kind, scope, campaign and listing fields), which verbs are wired / need a capture / are unsupported, and whether you are connected there.

### Example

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
    resp, r, err := apiClient.AdsApi.ListListingAdPlatforms(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListListingAdPlatforms``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingAdPlatforms`: ListListingAdPlatformsResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListListingAdPlatforms`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListListingAdPlatformsRequest struct via the builder pattern


### Return type

**ListListingAdPlatformsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketplaceAdCampaignCandidates

> ListMarketplaceAdCampaignCandidatesResponse ListMarketplaceAdCampaignCandidates(ctx, platform, campaignId).Q(q).Page(page).PageSize(pageSize).Execute()

Your live listings on that marketplace that are not in this campaign (otherCampaignId when they sit in another).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    campaignId := "campaignId_example" // string | 
    q := "q_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.ListMarketplaceAdCampaignCandidates(context.Background(), platform, campaignId).Q(q).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListMarketplaceAdCampaignCandidates``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketplaceAdCampaignCandidates`: ListMarketplaceAdCampaignCandidatesResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListMarketplaceAdCampaignCandidates`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMarketplaceAdCampaignCandidatesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **q** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListMarketplaceAdCampaignCandidatesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketplaceAdCampaignListings

> ListMarketplaceAdCampaignListingsResponse ListMarketplaceAdCampaignListings(ctx, platform, campaignId).Q(q).Status(status).Page(page).PageSize(pageSize).Execute()

A marketplace campaign's enrolled listings: price, ad status, rate, the rule that enrolled it. Filters q, status; paged.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    campaignId := "campaignId_example" // string | 
    q := "q_example" // string |  (optional)
    status := "status_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.ListMarketplaceAdCampaignListings(context.Background(), platform, campaignId).Q(q).Status(status).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListMarketplaceAdCampaignListings``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketplaceAdCampaignListings`: ListMarketplaceAdCampaignListingsResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListMarketplaceAdCampaignListings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListMarketplaceAdCampaignListingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **q** | **string** |  | 
 **status** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListMarketplaceAdCampaignListingsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketplaceAdRules

> ListMarketplaceAdRulesResponse ListMarketplaceAdRules(ctx).Execute()

The store's auto-enrol rules for marketplace campaigns, with each one's last run.

### Example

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
    resp, r, err := apiClient.AdsApi.ListMarketplaceAdRules(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListMarketplaceAdRules``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketplaceAdRules`: ListMarketplaceAdRulesResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListMarketplaceAdRules`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListMarketplaceAdRulesRequest struct via the builder pattern


### Return type

**ListMarketplaceAdRulesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMarketplaceAds

> ListMarketplaceAdsResponse ListMarketplaceAds(ctx).Q(q).Platform(platform).Status(status).Sort(sort).Days(days).Refresh(refresh).Page(page).PageSize(pageSize).Execute()

Every marketplace ad campaign in one list: platform, name, program, status, ad rate or budget, listings enrolled, sales while promoted and estimated ad fees over `days`. A marketplace Crossly cannot manage yet is one row with its state (not_connected, needs_capture, not_supported, error). Filters q, platform, status; sort platform | name | sales | listings; paged.

### Example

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
    platform := "platform_example" // string |  (optional)
    status := "status_example" // string |  (optional)
    sort := "sort_example" // string |  (optional)
    days := float32(8.14) // float32 | Attribution window for sales while promoted, in days. (optional)
    refresh := "refresh_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.ListMarketplaceAds(context.Background()).Q(q).Platform(platform).Status(status).Sort(sort).Days(days).Refresh(refresh).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListMarketplaceAds``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMarketplaceAds`: ListMarketplaceAdsResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListMarketplaceAds`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListMarketplaceAdsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **platform** | **string** |  | 
 **status** | **string** |  | 
 **sort** | **string** |  | 
 **days** | **float32** | Attribution window for sales while promoted, in days. | 
 **refresh** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListMarketplaceAdsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSponsoredAdBillingHistory

> ListSponsoredAdBillingHistoryResponse ListSponsoredAdBillingHistory(ctx).Kind(kind).Before(before).Limit(limit).Execute()

Billing history newest first: top-ups (status, receipt number), click charges (how each was paid: ad balance, credit, CBX, written off), credits, refunds and Boost fees. kind filters; before (ISO time) pages; limit ≤ 100.

### Example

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
    before := "before_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.ListSponsoredAdBillingHistory(context.Background()).Kind(kind).Before(before).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListSponsoredAdBillingHistory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSponsoredAdBillingHistory`: ListSponsoredAdBillingHistoryResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListSponsoredAdBillingHistory`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSponsoredAdBillingHistoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | **string** |  | 
 **before** | **string** |  | 
 **limit** | **float32** |  | 

### Return type

**ListSponsoredAdBillingHistoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSponsoredAdBillingStatements

> ListSponsoredAdBillingStatementsResponse ListSponsoredAdBillingStatements(ctx).Execute()

Months (YYYY-MM) with any ad billing activity, newest first.

### Example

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
    resp, r, err := apiClient.AdsApi.ListSponsoredAdBillingStatements(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListSponsoredAdBillingStatements``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSponsoredAdBillingStatements`: ListSponsoredAdBillingStatementsResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListSponsoredAdBillingStatements`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSponsoredAdBillingStatementsRequest struct via the builder pattern


### Return type

**ListSponsoredAdBillingStatementsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSponsoredAdBoosts

> ListSponsoredAdBoostsResponse ListSponsoredAdBoosts(ctx).Execute()

Boosted (pay-on-sale) listings: the rate, sales and fees taken so far. A boost lifts organic ranking by up to 10% and costs its rate only when the listing sells on Crossly.

### Example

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
    resp, r, err := apiClient.AdsApi.ListSponsoredAdBoosts(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListSponsoredAdBoosts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSponsoredAdBoosts`: ListSponsoredAdBoostsResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListSponsoredAdBoosts`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSponsoredAdBoostsRequest struct via the builder pattern


### Return type

**ListSponsoredAdBoostsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSponsoredAdCampaigns

> ListSponsoredAdCampaignsResponse ListSponsoredAdCampaigns(ctx).From(from).To(to).Execute()

Your Sponsored Listings campaigns with status, pacing (spent today, daily cap reached), budgets, bids, placements and stats for the range (from/to, YYYY-MM-DD; default last 30 days).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    from := "from_example" // string |  (optional)
    to := "to_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.ListSponsoredAdCampaigns(context.Background()).From(from).To(to).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListSponsoredAdCampaigns``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSponsoredAdCampaigns`: ListSponsoredAdCampaignsResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListSponsoredAdCampaigns`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSponsoredAdCampaignsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string** |  | 
 **to** | **string** |  | 

### Return type

**ListSponsoredAdCampaignsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSponsoredAdListings

> ListSponsoredAdListingsResponse ListSponsoredAdListings(ctx).From(from).To(to).Execute()

Per-listing ad performance across campaigns for a range, plus suggestions: live listings with views but few sales that are not sponsored yet, with a suggested bid.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    from := "from_example" // string |  (optional)
    to := "to_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.ListSponsoredAdListings(context.Background()).From(from).To(to).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.ListSponsoredAdListings``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSponsoredAdListings`: ListSponsoredAdListingsResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.ListSponsoredAdListings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSponsoredAdListingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string** |  | 
 **to** | **string** |  | 

### Return type

**ListSponsoredAdListingsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateAdOffsite

> UpdateAdOffsiteResponse UpdateAdOffsite(ctx).UpdateAdOffsiteRequest(updateAdOffsiteRequest).Execute()

Turn offsite ads on or off. Yours alone to set.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateAdOffsiteRequest := *openapiclient.NewUpdateAdOffsiteRequest(false) // UpdateAdOffsiteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.UpdateAdOffsite(context.Background()).UpdateAdOffsiteRequest(updateAdOffsiteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.UpdateAdOffsite``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateAdOffsite`: UpdateAdOffsiteResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.UpdateAdOffsite`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateAdOffsiteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateAdOffsiteRequest** | **UpdateAdOffsiteRequest** |  | 

### Return type

**UpdateAdOffsiteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingAdCampaign

> CreateListingAdCampaignResponse UpdateListingAdCampaign(ctx, platform, campaignId).UpdateListingAdCampaignRequest(updateListingAdCampaignRequest).Execute()

Change a marketplace campaign: name, dailyBudgetCents, endsAt (null clears), status paused | running | ended.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    campaignId := "campaignId_example" // string | 
    updateListingAdCampaignRequest := *openapiclient.NewUpdateListingAdCampaignRequest() // UpdateListingAdCampaignRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.UpdateListingAdCampaign(context.Background(), platform, campaignId).UpdateListingAdCampaignRequest(updateListingAdCampaignRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.UpdateListingAdCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingAdCampaign`: CreateListingAdCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.UpdateListingAdCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**campaignId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingAdCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateListingAdCampaignRequest** | **UpdateListingAdCampaignRequest** |  | 

### Return type

**CreateListingAdCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingAdListingRate

> UpdateListingAdListingRateResponse UpdateListingAdListingRate(ctx, platform, platformListingId).UpdateListingAdListingRateRequest(updateListingAdListingRateRequest).Execute()

Change one promoted listing's ad rate (percent of the sale) in the campaign it is in.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platform := "platform_example" // string | 
    platformListingId := "platformListingId_example" // string | 
    updateListingAdListingRateRequest := *openapiclient.NewUpdateListingAdListingRateRequest(float32(123)) // UpdateListingAdListingRateRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.UpdateListingAdListingRate(context.Background(), platform, platformListingId).UpdateListingAdListingRateRequest(updateListingAdListingRateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.UpdateListingAdListingRate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingAdListingRate`: UpdateListingAdListingRateResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.UpdateListingAdListingRate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platform** | **string** |  | 
**platformListingId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingAdListingRateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateListingAdListingRateRequest** | **UpdateListingAdListingRateRequest** |  | 

### Return type

**UpdateListingAdListingRateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateMarketplaceAdRule

> MarketplaceAdRuleResponse UpdateMarketplaceAdRule(ctx, id).UpdateMarketplaceAdRuleRequest(updateMarketplaceAdRuleRequest).Execute()

Change an auto-enrol rule: name, campaignId, filters, ratePct, maxRateByMargin, enabled.

### Example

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
    updateMarketplaceAdRuleRequest := *openapiclient.NewUpdateMarketplaceAdRuleRequest() // UpdateMarketplaceAdRuleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.UpdateMarketplaceAdRule(context.Background(), id).UpdateMarketplaceAdRuleRequest(updateMarketplaceAdRuleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.UpdateMarketplaceAdRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateMarketplaceAdRule`: MarketplaceAdRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.UpdateMarketplaceAdRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateMarketplaceAdRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateMarketplaceAdRuleRequest** | **UpdateMarketplaceAdRuleRequest** |  | 

### Return type

**MarketplaceAdRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSponsoredAdBillingAutoTopup

> SponsoredAdResponse UpdateSponsoredAdBillingAutoTopup(ctx).UpdateSponsoredAdBillingAutoTopupRequest(updateSponsoredAdBillingAutoTopupRequest).Execute()

Auto top-up: enabled, thresholdCents (top up when the ad balance drops below it), amountCents (how much). Needs a saved payment method (the first top-up saves it).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateSponsoredAdBillingAutoTopupRequest := *openapiclient.NewUpdateSponsoredAdBillingAutoTopupRequest(false) // UpdateSponsoredAdBillingAutoTopupRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.UpdateSponsoredAdBillingAutoTopup(context.Background()).UpdateSponsoredAdBillingAutoTopupRequest(updateSponsoredAdBillingAutoTopupRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.UpdateSponsoredAdBillingAutoTopup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSponsoredAdBillingAutoTopup`: SponsoredAdResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.UpdateSponsoredAdBillingAutoTopup`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSponsoredAdBillingAutoTopupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateSponsoredAdBillingAutoTopupRequest** | **UpdateSponsoredAdBillingAutoTopupRequest** |  | 

### Return type

**SponsoredAdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSponsoredAdBoost

> UpdateSponsoredAdBoostResponse UpdateSponsoredAdBoost(ctx).UpdateSponsoredAdBoostRequest(updateSponsoredAdBoostRequest).Execute()

Boost listings in bulk (platformListingIds, upliftBps 100–2000 = 1–20%), or change their rate. Your own live Crossly listings only.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateSponsoredAdBoostRequest := *openapiclient.NewUpdateSponsoredAdBoostRequest([]string{"PlatformListingIds_example"}, float32(123)) // UpdateSponsoredAdBoostRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.UpdateSponsoredAdBoost(context.Background()).UpdateSponsoredAdBoostRequest(updateSponsoredAdBoostRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.UpdateSponsoredAdBoost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSponsoredAdBoost`: UpdateSponsoredAdBoostResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.UpdateSponsoredAdBoost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSponsoredAdBoostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateSponsoredAdBoostRequest** | **UpdateSponsoredAdBoostRequest** |  | 

### Return type

**UpdateSponsoredAdBoostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSponsoredAdCampaign

> SponsoredAdCampaignResponse UpdateSponsoredAdCampaign(ctx, id).UpdateSponsoredAdCampaignRequest(updateSponsoredAdCampaignRequest).Execute()

Edit a campaign. Any of the create fields; listings and keywords, when given, replace the current set. Raising the total budget resumes a campaign stopped by it.

### Example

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
    updateSponsoredAdCampaignRequest := *openapiclient.NewUpdateSponsoredAdCampaignRequest() // UpdateSponsoredAdCampaignRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.AdsApi.UpdateSponsoredAdCampaign(context.Background(), id).UpdateSponsoredAdCampaignRequest(updateSponsoredAdCampaignRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.UpdateSponsoredAdCampaign``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSponsoredAdCampaign`: SponsoredAdCampaignResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.UpdateSponsoredAdCampaign`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSponsoredAdCampaignRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateSponsoredAdCampaignRequest** | **UpdateSponsoredAdCampaignRequest** |  | 

### Return type

**SponsoredAdCampaignResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSponsoredAdSetting

> SponsoredAdResponse UpdateSponsoredAdSetting(ctx).Execute()

Change ads quick settings: adsPaused (pause / resume every ad), accountDailyCapCents (null = no cap), defaultBidStrategy (auto | manual) for new campaigns, autoTopup {enabled, thresholdCents?, amountCents?}, railPreference (cash_first | cbx_first, both rails live only).

### Example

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
    resp, r, err := apiClient.AdsApi.UpdateSponsoredAdSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `AdsApi.UpdateSponsoredAdSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSponsoredAdSetting`: SponsoredAdResponse
    fmt.Fprintf(os.Stdout, "Response from `AdsApi.UpdateSponsoredAdSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSponsoredAdSettingRequest struct via the builder pattern


### Return type

**SponsoredAdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

