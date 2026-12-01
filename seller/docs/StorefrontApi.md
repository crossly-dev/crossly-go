# \StorefrontApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateStorefrontConsignmentConsignor**](StorefrontApi.md#CreateStorefrontConsignmentConsignor) | **Post** /v1/storefront/consignment/consignors | Add a consignor and their first agreement (the store’s default terms unless &#x60;agreement&#x60; is sent). A Stripe Connect payout method needs their &#x60;stripeAccountId&#x60;.
[**CreateStorefrontConsignmentConsignorAgreement**](StorefrontApi.md#CreateStorefrontConsignmentConsignorAgreement) | **Post** /v1/storefront/consignment/consignors/{id}/agreements | A new agreement for a consignor (new terms, or their signature: &#x60;signed&#x60; + &#x60;signatureName&#x60;). Items taken in from now on use it; items already in keep the split they came in on.
[**CreateStorefrontConsignmentConsignorItem**](StorefrontApi.md#CreateStorefrontConsignmentConsignorItem) | **Post** /v1/storefront/consignment/consignors/{id}/items | Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
[**CreateStorefrontConsignmentConsignorPayout**](StorefrontApi.md#CreateStorefrontConsignmentConsignorPayout) | **Post** /v1/storefront/consignment/consignors/{id}/payouts | Mark money paid to a consignor (&#x60;amountCents&#x60;, at most what is owed). &#x60;method&#x60; manual (default) or stripe_connect_transfer with the &#x60;stripeTransferId&#x60; you made.
[**CreateStorefrontConsignmentIntakeAccept**](StorefrontApi.md#CreateStorefrontConsignmentIntakeAccept) | **Post** /v1/storefront/consignment/intakes/{id}/accept | Accept a lot into inventory: one item per &#x60;items&#x60; entry (else &#x60;itemCount&#x60; items from the description), for &#x60;consignorId&#x60; or a new consignor from the sender. Items with photos get a Magic List AI draft (&#x60;magicDraft&#x60;, default true); nothing is published.
[**CreateStorefrontConsignmentIntakeDecline**](StorefrontApi.md#CreateStorefrontConsignmentIntakeDecline) | **Post** /v1/storefront/consignment/intakes/{id}/decline | Decline a lot, with an optional &#x60;reason&#x60;.
[**CreateStorefrontConsignmentItemResolve**](StorefrontApi.md#CreateStorefrontConsignmentItemResolve) | **Post** /v1/storefront/consignment/items/{id}/resolve | Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
[**CreateStorefrontHighlight**](StorefrontApi.md#CreateStorefrontHighlight) | **Post** /v1/storefront/highlights | Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
[**CreateStorefrontHighlightItem**](StorefrontApi.md#CreateStorefrontHighlightItem) | **Post** /v1/storefront/highlights/{id}/items | Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
[**CreateStorefrontProfileSuggestShelve**](StorefrontApi.md#CreateStorefrontProfileSuggestShelve) | **Post** /v1/storefront/profile/suggest-shelves | Profile shelves proposed from your top tags and categories (not saved).
[**CreateStorefrontReviewImport**](StorefrontApi.md#CreateStorefrontReviewImport) | **Post** /v1/storefront/reviews/import | Copy new feedback from eBay and Etsy now (or just &#x60;platform&#x60;). Each result says how many were added and updated, or why it did not run (not connected, already running).
[**CreateStorefrontReviewReply**](StorefrontApi.md#CreateStorefrontReviewReply) | **Post** /v1/storefront/reviews/{id}/reply | Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
[**CreateStorefrontReviewSuggestReply**](StorefrontApi.md#CreateStorefrontReviewSuggestReply) | **Post** /v1/storefront/reviews/{id}/suggest-reply | Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
[**CreateStorefrontSection**](StorefrontApi.md#CreateStorefrontSection) | **Post** /v1/storefront/sections | Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
[**CreateStorefrontSitePost**](StorefrontApi.md#CreateStorefrontSitePost) | **Post** /v1/storefront/site/posts | Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
[**CreateStorefrontSitePostPublish**](StorefrontApi.md#CreateStorefrontSitePostPublish) | **Post** /v1/storefront/site/posts/{id}/publish | Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
[**CreateStorefrontSitePostUnpublish**](StorefrontApi.md#CreateStorefrontSitePostUnpublish) | **Post** /v1/storefront/site/posts/{id}/unpublish | Take a Journal post down (its draft is kept).
[**CreateStorefrontSitePreview**](StorefrontApi.md#CreateStorefrontSitePreview) | **Post** /v1/storefront/site/preview | Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
[**CreateStorefrontSitePublish**](StorefrontApi.md#CreateStorefrontSitePublish) | **Post** /v1/storefront/site/publish | Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
[**CreateStorefrontSiteResolve**](StorefrontApi.md#CreateStorefrontSiteResolve) | **Post** /v1/storefront/site/resolve | The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
[**CreateStorefrontSiteStarter**](StorefrontApi.md#CreateStorefrontSiteStarter) | **Post** /v1/storefront/site/starter | Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
[**CreateStorefrontSiteSuggest**](StorefrontApi.md#CreateStorefrontSiteSuggest) | **Post** /v1/storefront/site/suggest | Auto-build: website sections proposed from your top tags and categories (not saved).
[**CreateStorefrontSiteVersionRestore**](StorefrontApi.md#CreateStorefrontSiteVersionRestore) | **Post** /v1/storefront/site/versions/{id}/restore | Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
[**CreateStorefrontTradeSitePublish**](StorefrontApi.md#CreateStorefrontTradeSitePublish) | **Post** /v1/storefront/trade-site/publish | Publish the trade site draft (a version is kept).
[**CreateStorefrontTradeSiteResolve**](StorefrontApi.md#CreateStorefrontTradeSiteResolve) | **Post** /v1/storefront/trade-site/resolve | The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
[**CreateStorefrontTradeSiteStarter**](StorefrontApi.md#CreateStorefrontTradeSiteStarter) | **Post** /v1/storefront/trade-site/starter | Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
[**CreateStorefrontTradeSiteSuggest**](StorefrontApi.md#CreateStorefrontTradeSiteSuggest) | **Post** /v1/storefront/trade-site/suggest | Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
[**DeleteStorefrontHighlight**](StorefrontApi.md#DeleteStorefrontHighlight) | **Delete** /v1/storefront/highlights/{id} | Delete a highlight and its saved stories. The original stories are unaffected.
[**DeleteStorefrontHighlightItem**](StorefrontApi.md#DeleteStorefrontHighlightItem) | **Delete** /v1/storefront/highlights/{id}/items/{itemId} | Remove one saved story from a highlight.
[**DeleteStorefrontSection**](StorefrontApi.md#DeleteStorefrontSection) | **Delete** /v1/storefront/sections/{id} | Remove a section. Listings on a removed shelf stay live.
[**DeleteStorefrontSitePost**](StorefrontApi.md#DeleteStorefrontSitePost) | **Delete** /v1/storefront/site/posts/{id} | Delete a Journal post.
[**GetStorefront**](StorefrontApi.md#GetStorefront) | **Get** /v1/storefront | Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
[**GetStorefrontConsignmentConsignor**](StorefrontApi.md#GetStorefrontConsignmentConsignor) | **Get** /v1/storefront/consignment/consignors/{id} | One consignor: their agreements (newest &#x3D; current), items (active, sold, ended, with share and due date) and payouts.
[**GetStorefrontConsignmentConsignorStatement**](StorefrontApi.md#GetStorefrontConsignmentConsignorStatement) | **Get** /v1/storefront/consignment/consignors/{id}/statement | A consignor’s statement for &#x60;month&#x60; (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
[**GetStorefrontConsignmentNeedsYou**](StorefrontApi.md#GetStorefrontConsignmentNeedsYou) | **Get** /v1/storefront/consignment/needs-you | What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
[**GetStorefrontConsignmentSetting**](StorefrontApi.md#GetStorefrontConsignmentSetting) | **Get** /v1/storefront/consignment/settings | Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
[**GetStorefrontMerch**](StorefrontApi.md#GetStorefrontMerch) | **Get** /v1/storefront/merch | Your store&#39;s live listings by tag, category, condition and brand, with the price range: what product sources can select.
[**GetStorefrontProfile**](StorefrontApi.md#GetStorefrontProfile) | **Get** /v1/storefront/profile | Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
[**GetStorefrontReviewSummary**](StorefrontApi.md#GetStorefrontReviewSummary) | **Get** /v1/storefront/reviews/summary | The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
[**GetStorefrontShipping**](StorefrontApi.md#GetStorefrontShipping) | **Get** /v1/storefront/shipping | Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
[**GetStorefrontSite**](StorefrontApi.md#GetStorefrontSite) | **Get** /v1/storefront/site | Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
[**GetStorefrontSitePost**](StorefrontApi.md#GetStorefrontSitePost) | **Get** /v1/storefront/site/posts/{id} | One Journal post: its draft, what is live, status and dates.
[**GetStorefrontTradeSite**](StorefrontApi.md#GetStorefrontTradeSite) | **Get** /v1/storefront/trade-site | Your store&#39;s trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
[**ListStorefrontConsignmentConsignors**](StorefrontApi.md#ListStorefrontConsignmentConsignors) | **Get** /v1/storefront/consignment/consignors | Your consignors with items, sold and owed (cents). Filters: &#x60;q&#x60; (name, email, phone), &#x60;status&#x60; (active | archived | all), &#x60;owed&#x60; (owed | all), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**ListStorefrontConsignmentIntakes**](StorefrontApi.md#ListStorefrontConsignmentIntakes) | **Get** /v1/storefront/consignment/intakes | Lots sent through your public Consign with us page. &#x60;status&#x60; pending (default) | accepted | declined | all, &#x60;page&#x60;, &#x60;pageSize&#x60;.
[**ListStorefrontHighlights**](StorefrontApi.md#ListStorefrontHighlights) | **Get** /v1/storefront/highlights | Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
[**ListStorefrontReviews**](StorefrontApi.md#ListStorefrontReviews) | **Get** /v1/storefront/reviews | Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: &#x60;q&#x60; (text or item), &#x60;source&#x60; (crossly | ebay | etsy | all), &#x60;rating&#x60; (1-5 | all), &#x60;reply&#x60; (needs | replied | all), &#x60;visibility&#x60; (shown | hidden | featured | all), &#x60;sort&#x60; (newest | oldest | lowest | highest), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**ListStorefrontSections**](StorefrontApi.md#ListStorefrontSections) | **Get** /v1/storefront/sections | Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
[**ListStorefrontSitePosts**](StorefrontApi.md#ListStorefrontSitePosts) | **Get** /v1/storefront/site/posts | Your website&#39;s Journal posts (drafts and published), newest change first.
[**ListStorefrontSiteVersions**](StorefrontApi.md#ListStorefrontSiteVersions) | **Get** /v1/storefront/site/versions | Saved versions of the website, newest first (publish, restore and template points; up to 30).
[**ListStorefrontStoryArchive**](StorefrontApi.md#ListStorefrontStoryArchive) | **Get** /v1/storefront/stories/archive | Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before &#x3D; meta.nextCursor of the previous page.
[**UpdateStorefront**](StorefrontApi.md#UpdateStorefront) | **Put** /v1/storefront | Update your storefront design. Omitted fields are unchanged, null clears. published&#x3D;false keeps the design as a draft and buyers see the standard storefront.
[**UpdateStorefrontConsignmentConsignor**](StorefrontApi.md#UpdateStorefrontConsignmentConsignor) | **Patch** /v1/storefront/consignment/consignors/{id} | Change a consignor’s contact, payout method, notes or default split, or archive them (&#x60;archived: true&#x60;).
[**UpdateStorefrontConsignmentSetting**](StorefrontApi.md#UpdateStorefrontConsignmentSetting) | **Patch** /v1/storefront/consignment/settings | Change the consignment settings: &#x60;accepting&#x60;, &#x60;showOnProfile&#x60;, &#x60;intro&#x60;, &#x60;terms&#x60; { splitBps, minPriceCents, durationDays, unsoldAction }.
[**UpdateStorefrontHighlight**](StorefrontApi.md#UpdateStorefrontHighlight) | **Patch** /v1/storefront/highlights/{id} | Rename a highlight or change its cover (coverUrl null &#x3D; use the first story).
[**UpdateStorefrontHighlightItemOrder**](StorefrontApi.md#UpdateStorefrontHighlightItemOrder) | **Put** /v1/storefront/highlights/{id}/items/order | Set the order of a highlight’s saved stories: every item id, first to last.
[**UpdateStorefrontHighlightOrder**](StorefrontApi.md#UpdateStorefrontHighlightOrder) | **Put** /v1/storefront/highlights/order | Set the highlight order in one call: every highlight id, first to last.
[**UpdateStorefrontProfile**](StorefrontApi.md#UpdateStorefrontProfile) | **Put** /v1/storefront/profile | Replace your shop profile (a complete ShopProfile). Saved straight away.
[**UpdateStorefrontReview**](StorefrontApi.md#UpdateStorefrontReview) | **Patch** /v1/storefront/reviews/{id} | Take a review off your showcase (&#x60;hidden&#x60;) or pin it to its front (&#x60;featured&#x60;). Hiding never removes a review from your public list or your rating.
[**UpdateStorefrontSection**](StorefrontApi.md#UpdateStorefrontSection) | **Patch** /v1/storefront/sections/{id} | Rename, show/hide, refill (listings shelves) or reconfigure a section.
[**UpdateStorefrontSectionReorder**](StorefrontApi.md#UpdateStorefrontSectionReorder) | **Put** /v1/storefront/sections/reorder | Set the section order in one atomic call: every section id, top to bottom.
[**UpdateStorefrontShipping**](StorefrontApi.md#UpdateStorefrontShipping) | **Put** /v1/storefront/shipping | Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
[**UpdateStorefrontSiteDraft**](StorefrontApi.md#UpdateStorefrontSiteDraft) | **Put** /v1/storefront/site/draft | Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
[**UpdateStorefrontSiteEnabled**](StorefrontApi.md#UpdateStorefrontSiteEnabled) | **Put** /v1/storefront/site/enabled | Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
[**UpdateStorefrontSitePost**](StorefrontApi.md#UpdateStorefrontSitePost) | **Put** /v1/storefront/site/posts/{id} | Save a Journal post&#39;s draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
[**UpdateStorefrontTradeSiteDraft**](StorefrontApi.md#UpdateStorefrontTradeSiteDraft) | **Put** /v1/storefront/trade-site/draft | Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
[**UpdateStorefrontTradeSiteEnabled**](StorefrontApi.md#UpdateStorefrontTradeSiteEnabled) | **Put** /v1/storefront/trade-site/enabled | Switch the trade site on (needs a publish first) or off.
[**UpdateStorefrontTradeSiteGating**](StorefrontApi.md#UpdateStorefrontTradeSiteGating) | **Put** /v1/storefront/trade-site/gating | Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).



## CreateStorefrontConsignmentConsignor

> CreateStorefrontConsignmentConsignorResponse CreateStorefrontConsignmentConsignor(ctx).CreateStorefrontConsignmentConsignorRequest(createStorefrontConsignmentConsignorRequest).Execute()

Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStorefrontConsignmentConsignorRequest := *openapiclient.NewCreateStorefrontConsignmentConsignorRequest("Name_example") // CreateStorefrontConsignmentConsignorRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontConsignmentConsignor(context.Background()).CreateStorefrontConsignmentConsignorRequest(createStorefrontConsignmentConsignorRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontConsignmentConsignor``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontConsignmentConsignor`: CreateStorefrontConsignmentConsignorResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontConsignmentConsignor`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontConsignmentConsignorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontConsignmentConsignorRequest** | **CreateStorefrontConsignmentConsignorRequest** |  | 

### Return type

**CreateStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontConsignmentConsignorAgreement

> CreateStorefrontConsignmentConsignorAgreementResponse CreateStorefrontConsignmentConsignorAgreement(ctx, id).CreateStorefrontConsignmentConsignorAgreementRequest(createStorefrontConsignmentConsignorAgreementRequest).Execute()

A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.

### Example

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
    createStorefrontConsignmentConsignorAgreementRequest := *openapiclient.NewCreateStorefrontConsignmentConsignorAgreementRequest(*openapiclient.NewCreateStorefrontConsignmentConsignorAgreementRequestTerms(float32(123), NullableFloat32(123), float32(123), "UnsoldAction_example")) // CreateStorefrontConsignmentConsignorAgreementRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontConsignmentConsignorAgreement(context.Background(), id).CreateStorefrontConsignmentConsignorAgreementRequest(createStorefrontConsignmentConsignorAgreementRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontConsignmentConsignorAgreement``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontConsignmentConsignorAgreement`: CreateStorefrontConsignmentConsignorAgreementResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontConsignmentConsignorAgreement`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontConsignmentConsignorAgreementRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createStorefrontConsignmentConsignorAgreementRequest** | **CreateStorefrontConsignmentConsignorAgreementRequest** |  | 

### Return type

**CreateStorefrontConsignmentConsignorAgreementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontConsignmentConsignorItem

> DeleteLiveClipResponse CreateStorefrontConsignmentConsignorItem(ctx, id).ListVaultMarketSupplyDeclaredValuesItem(listVaultMarketSupplyDeclaredValuesItem).Execute()

Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).

### Example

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
    listVaultMarketSupplyDeclaredValuesItem := *openapiclient.NewListVaultMarketSupplyDeclaredValuesItem("InventoryItemId_example") // ListVaultMarketSupplyDeclaredValuesItem |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontConsignmentConsignorItem(context.Background(), id).ListVaultMarketSupplyDeclaredValuesItem(listVaultMarketSupplyDeclaredValuesItem).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontConsignmentConsignorItem``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontConsignmentConsignorItem`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontConsignmentConsignorItem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontConsignmentConsignorItemRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **listVaultMarketSupplyDeclaredValuesItem** | **ListVaultMarketSupplyDeclaredValuesItem** |  | 

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontConsignmentConsignorPayout

> CreateStorefrontConsignmentConsignorPayoutResponse CreateStorefrontConsignmentConsignorPayout(ctx, id).CreateStorefrontConsignmentConsignorPayoutRequest(createStorefrontConsignmentConsignorPayoutRequest).Execute()

Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.

### Example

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
    createStorefrontConsignmentConsignorPayoutRequest := *openapiclient.NewCreateStorefrontConsignmentConsignorPayoutRequest(float32(123)) // CreateStorefrontConsignmentConsignorPayoutRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontConsignmentConsignorPayout(context.Background(), id).CreateStorefrontConsignmentConsignorPayoutRequest(createStorefrontConsignmentConsignorPayoutRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontConsignmentConsignorPayout``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontConsignmentConsignorPayout`: CreateStorefrontConsignmentConsignorPayoutResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontConsignmentConsignorPayout`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontConsignmentConsignorPayoutRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createStorefrontConsignmentConsignorPayoutRequest** | **CreateStorefrontConsignmentConsignorPayoutRequest** |  | 

### Return type

**CreateStorefrontConsignmentConsignorPayoutResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontConsignmentIntakeAccept

> CreateStorefrontConsignmentIntakeAcceptResponse CreateStorefrontConsignmentIntakeAccept(ctx, id).CreateStorefrontConsignmentIntakeAcceptRequest(createStorefrontConsignmentIntakeAcceptRequest).Execute()

Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.

### Example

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
    createStorefrontConsignmentIntakeAcceptRequest := *openapiclient.NewCreateStorefrontConsignmentIntakeAcceptRequest() // CreateStorefrontConsignmentIntakeAcceptRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontConsignmentIntakeAccept(context.Background(), id).CreateStorefrontConsignmentIntakeAcceptRequest(createStorefrontConsignmentIntakeAcceptRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontConsignmentIntakeAccept``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontConsignmentIntakeAccept`: CreateStorefrontConsignmentIntakeAcceptResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontConsignmentIntakeAccept`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontConsignmentIntakeAcceptRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createStorefrontConsignmentIntakeAcceptRequest** | **CreateStorefrontConsignmentIntakeAcceptRequest** |  | 

### Return type

**CreateStorefrontConsignmentIntakeAcceptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontConsignmentIntakeDecline

> CreateStorefrontConsignmentIntakeDeclineResponse CreateStorefrontConsignmentIntakeDecline(ctx, id).CreateStorefrontConsignmentIntakeDeclineRequest(createStorefrontConsignmentIntakeDeclineRequest).Execute()

Decline a lot, with an optional `reason`.

### Example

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
    createStorefrontConsignmentIntakeDeclineRequest := *openapiclient.NewCreateStorefrontConsignmentIntakeDeclineRequest() // CreateStorefrontConsignmentIntakeDeclineRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontConsignmentIntakeDecline(context.Background(), id).CreateStorefrontConsignmentIntakeDeclineRequest(createStorefrontConsignmentIntakeDeclineRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontConsignmentIntakeDecline``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontConsignmentIntakeDecline`: CreateStorefrontConsignmentIntakeDeclineResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontConsignmentIntakeDecline`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontConsignmentIntakeDeclineRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createStorefrontConsignmentIntakeDeclineRequest** | **CreateStorefrontConsignmentIntakeDeclineRequest** |  | 

### Return type

**CreateStorefrontConsignmentIntakeDeclineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontConsignmentItemResolve

> CreateStorefrontConsignmentItemResolveResponse CreateStorefrontConsignmentItemResolve(ctx, id).CreateStorefrontConsignmentItemResolveRequest(createStorefrontConsignmentItemResolveRequest).Execute()

Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).

### Example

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
    createStorefrontConsignmentItemResolveRequest := *openapiclient.NewCreateStorefrontConsignmentItemResolveRequest("Resolution_example") // CreateStorefrontConsignmentItemResolveRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontConsignmentItemResolve(context.Background(), id).CreateStorefrontConsignmentItemResolveRequest(createStorefrontConsignmentItemResolveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontConsignmentItemResolve``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontConsignmentItemResolve`: CreateStorefrontConsignmentItemResolveResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontConsignmentItemResolve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontConsignmentItemResolveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createStorefrontConsignmentItemResolveRequest** | **CreateStorefrontConsignmentItemResolveRequest** |  | 

### Return type

**CreateStorefrontConsignmentItemResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontHighlight

> CreateStorefrontHighlightResponse CreateStorefrontHighlight(ctx).CreateStorefrontHighlightRequest(createStorefrontHighlightRequest).Execute()

Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStorefrontHighlightRequest := *openapiclient.NewCreateStorefrontHighlightRequest("Title_example") // CreateStorefrontHighlightRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontHighlight(context.Background()).CreateStorefrontHighlightRequest(createStorefrontHighlightRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontHighlight``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontHighlight`: CreateStorefrontHighlightResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontHighlight`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontHighlightRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontHighlightRequest** | **CreateStorefrontHighlightRequest** |  | 

### Return type

**CreateStorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontHighlightItem

> StorefrontHighlightResponse CreateStorefrontHighlightItem(ctx, id).CreateStorefrontHighlightItemRequest(createStorefrontHighlightItemRequest).Execute()

Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.

### Example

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
    createStorefrontHighlightItemRequest := *openapiclient.NewCreateStorefrontHighlightItemRequest([]string{"StoryIds_example"}) // CreateStorefrontHighlightItemRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontHighlightItem(context.Background(), id).CreateStorefrontHighlightItemRequest(createStorefrontHighlightItemRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontHighlightItem``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontHighlightItem`: StorefrontHighlightResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontHighlightItem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontHighlightItemRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createStorefrontHighlightItemRequest** | **CreateStorefrontHighlightItemRequest** |  | 

### Return type

**StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontProfileSuggestShelve

> CreateStorefrontProfileSuggestShelveResponse CreateStorefrontProfileSuggestShelve(ctx).Execute()

Profile shelves proposed from your top tags and categories (not saved).

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontProfileSuggestShelve(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontProfileSuggestShelve``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontProfileSuggestShelve`: CreateStorefrontProfileSuggestShelveResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontProfileSuggestShelve`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontProfileSuggestShelveRequest struct via the builder pattern


### Return type

**CreateStorefrontProfileSuggestShelveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontReviewImport

> CreateStorefrontReviewImportResponse CreateStorefrontReviewImport(ctx).CreateStorefrontReviewImportRequest(createStorefrontReviewImportRequest).Execute()

Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStorefrontReviewImportRequest := *openapiclient.NewCreateStorefrontReviewImportRequest() // CreateStorefrontReviewImportRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontReviewImport(context.Background()).CreateStorefrontReviewImportRequest(createStorefrontReviewImportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontReviewImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontReviewImport`: CreateStorefrontReviewImportResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontReviewImport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontReviewImportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontReviewImportRequest** | **CreateStorefrontReviewImportRequest** |  | 

### Return type

**CreateStorefrontReviewImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontReviewReply

> UpdateStorefrontReviewResponse CreateStorefrontReviewReply(ctx, id).BodyRequest(bodyRequest).Execute()

Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.

### Example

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
    bodyRequest := *openapiclient.NewBodyRequest("Body_example") // BodyRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontReviewReply(context.Background(), id).BodyRequest(bodyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontReviewReply``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontReviewReply`: UpdateStorefrontReviewResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontReviewReply`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontReviewReplyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **bodyRequest** | **BodyRequest** |  | 

### Return type

**UpdateStorefrontReviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontReviewSuggestReply

> CreateStorefrontReviewSuggestReplyResponse CreateStorefrontReviewSuggestReply(ctx, id).CreateStorefrontReviewSuggestReplyRequest(createStorefrontReviewSuggestReplyRequest).Execute()

Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.

### Example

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
    createStorefrontReviewSuggestReplyRequest := *openapiclient.NewCreateStorefrontReviewSuggestReplyRequest() // CreateStorefrontReviewSuggestReplyRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontReviewSuggestReply(context.Background(), id).CreateStorefrontReviewSuggestReplyRequest(createStorefrontReviewSuggestReplyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontReviewSuggestReply``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontReviewSuggestReply`: CreateStorefrontReviewSuggestReplyResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontReviewSuggestReply`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontReviewSuggestReplyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createStorefrontReviewSuggestReplyRequest** | **CreateStorefrontReviewSuggestReplyRequest** |  | 

### Return type

**CreateStorefrontReviewSuggestReplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSection

> StorefrontSectionResponse CreateStorefrontSection(ctx).CreateStorefrontSectionRequest(createStorefrontSectionRequest).Execute()

Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStorefrontSectionRequest := *openapiclient.NewCreateStorefrontSectionRequest() // CreateStorefrontSectionRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSection(context.Background()).CreateStorefrontSectionRequest(createStorefrontSectionRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSection``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSection`: StorefrontSectionResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSection`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontSectionRequest** | **CreateStorefrontSectionRequest** |  | 

### Return type

**StorefrontSectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSitePost

> StorefrontSitePostResponse CreateStorefrontSitePost(ctx).CreateStorefrontSitePostRequest(createStorefrontSitePostRequest).Execute()

Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStorefrontSitePostRequest := *openapiclient.NewCreateStorefrontSitePostRequest() // CreateStorefrontSitePostRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSitePost(context.Background()).CreateStorefrontSitePostRequest(createStorefrontSitePostRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSitePost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSitePost`: StorefrontSitePostResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSitePost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSitePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontSitePostRequest** | **CreateStorefrontSitePostRequest** |  | 

### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSitePostPublish

> StorefrontSitePostResponse CreateStorefrontSitePostPublish(ctx, id).Execute()

Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSitePostPublish(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSitePostPublish``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSitePostPublish`: StorefrontSitePostResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSitePostPublish`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSitePostPublishRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSitePostUnpublish

> StorefrontSitePostResponse CreateStorefrontSitePostUnpublish(ctx, id).Execute()

Take a Journal post down (its draft is kept).

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSitePostUnpublish(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSitePostUnpublish``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSitePostUnpublish`: StorefrontSitePostResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSitePostUnpublish`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSitePostUnpublishRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSitePreview

> CreateStorefrontSitePreviewResponse CreateStorefrontSitePreview(ctx).Execute()

Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSitePreview(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSitePreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSitePreview`: CreateStorefrontSitePreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSitePreview`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSitePreviewRequest struct via the builder pattern


### Return type

**CreateStorefrontSitePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSitePublish

> StorefrontResponse2 CreateStorefrontSitePublish(ctx).Execute()

Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSitePublish(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSitePublish``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSitePublish`: StorefrontResponse2
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSitePublish`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSitePublishRequest struct via the builder pattern


### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSiteResolve

> CreateStorefrontSiteResolveResponse CreateStorefrontSiteResolve(ctx).Execute()

The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSiteResolve(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSiteResolve``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSiteResolve`: CreateStorefrontSiteResolveResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSiteResolve`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSiteResolveRequest struct via the builder pattern


### Return type

**CreateStorefrontSiteResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSiteStarter

> StorefrontResponse2 CreateStorefrontSiteStarter(ctx).Execute()

Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSiteStarter(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSiteStarter``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSiteStarter`: StorefrontResponse2
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSiteStarter`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSiteStarterRequest struct via the builder pattern


### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSiteSuggest

> CreateStorefrontSiteSuggestResponse CreateStorefrontSiteSuggest(ctx).Execute()

Auto-build: website sections proposed from your top tags and categories (not saved).

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSiteSuggest(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSiteSuggest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSiteSuggest`: CreateStorefrontSiteSuggestResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSiteSuggest`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSiteSuggestRequest struct via the builder pattern


### Return type

**CreateStorefrontSiteSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontSiteVersionRestore

> StorefrontResponse3 CreateStorefrontSiteVersionRestore(ctx, id).Execute()

Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontSiteVersionRestore(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontSiteVersionRestore``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontSiteVersionRestore`: StorefrontResponse3
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontSiteVersionRestore`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontSiteVersionRestoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontTradeSitePublish

> StorefrontResponse2 CreateStorefrontTradeSitePublish(ctx).CreateStorefrontTradeSitePublishRequest(createStorefrontTradeSitePublishRequest).Execute()

Publish the trade site draft (a version is kept).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStorefrontTradeSitePublishRequest := *openapiclient.NewCreateStorefrontTradeSitePublishRequest() // CreateStorefrontTradeSitePublishRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontTradeSitePublish(context.Background()).CreateStorefrontTradeSitePublishRequest(createStorefrontTradeSitePublishRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontTradeSitePublish``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontTradeSitePublish`: StorefrontResponse2
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontTradeSitePublish`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontTradeSitePublishRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontTradeSitePublishRequest** | **CreateStorefrontTradeSitePublishRequest** |  | 

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontTradeSiteResolve

> CreateStorefrontSiteResolveResponse CreateStorefrontTradeSiteResolve(ctx).CreateStorefrontTradeSiteResolveRequest(createStorefrontTradeSiteResolveRequest).Execute()

The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStorefrontTradeSiteResolveRequest := *openapiclient.NewCreateStorefrontTradeSiteResolveRequest(interface{}(123)) // CreateStorefrontTradeSiteResolveRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontTradeSiteResolve(context.Background()).CreateStorefrontTradeSiteResolveRequest(createStorefrontTradeSiteResolveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontTradeSiteResolve``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontTradeSiteResolve`: CreateStorefrontSiteResolveResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontTradeSiteResolve`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontTradeSiteResolveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontTradeSiteResolveRequest** | **CreateStorefrontTradeSiteResolveRequest** |  | 

### Return type

**CreateStorefrontSiteResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontTradeSiteStarter

> StorefrontResponse2 CreateStorefrontTradeSiteStarter(ctx).CreateStorefrontTradeSiteStarterRequest(createStorefrontTradeSiteStarterRequest).Execute()

Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStorefrontTradeSiteStarterRequest := *openapiclient.NewCreateStorefrontTradeSiteStarterRequest("StarterId_example") // CreateStorefrontTradeSiteStarterRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontTradeSiteStarter(context.Background()).CreateStorefrontTradeSiteStarterRequest(createStorefrontTradeSiteStarterRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontTradeSiteStarter``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontTradeSiteStarter`: StorefrontResponse2
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontTradeSiteStarter`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontTradeSiteStarterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStorefrontTradeSiteStarterRequest** | **CreateStorefrontTradeSiteStarterRequest** |  | 

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStorefrontTradeSiteSuggest

> CreateStorefrontSiteSuggestResponse CreateStorefrontTradeSiteSuggest(ctx).Execute()

Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.

### Example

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
    resp, r, err := apiClient.StorefrontApi.CreateStorefrontTradeSiteSuggest(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.CreateStorefrontTradeSiteSuggest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStorefrontTradeSiteSuggest`: CreateStorefrontSiteSuggestResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.CreateStorefrontTradeSiteSuggest`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateStorefrontTradeSiteSuggestRequest struct via the builder pattern


### Return type

**CreateStorefrontSiteSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteStorefrontHighlight

> DeleteStoryResponse DeleteStorefrontHighlight(ctx, id).Execute()

Delete a highlight and its saved stories. The original stories are unaffected.

### Example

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
    resp, r, err := apiClient.StorefrontApi.DeleteStorefrontHighlight(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.DeleteStorefrontHighlight``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteStorefrontHighlight`: DeleteStoryResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.DeleteStorefrontHighlight`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteStorefrontHighlightRequest struct via the builder pattern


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


## DeleteStorefrontHighlightItem

> StorefrontHighlightResponse DeleteStorefrontHighlightItem(ctx, id, itemId).Execute()

Remove one saved story from a highlight.

### Example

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
    itemId := "itemId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.DeleteStorefrontHighlightItem(context.Background(), id, itemId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.DeleteStorefrontHighlightItem``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteStorefrontHighlightItem`: StorefrontHighlightResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.DeleteStorefrontHighlightItem`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**itemId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteStorefrontHighlightItemRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteStorefrontSection

> DeleteLiveClipResponse DeleteStorefrontSection(ctx, id).Execute()

Remove a section. Listings on a removed shelf stay live.

### Example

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
    resp, r, err := apiClient.StorefrontApi.DeleteStorefrontSection(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.DeleteStorefrontSection``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteStorefrontSection`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.DeleteStorefrontSection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteStorefrontSectionRequest struct via the builder pattern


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


## DeleteStorefrontSitePost

> DeleteLiveClipResponse DeleteStorefrontSitePost(ctx, id).Execute()

Delete a Journal post.

### Example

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
    resp, r, err := apiClient.StorefrontApi.DeleteStorefrontSitePost(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.DeleteStorefrontSitePost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteStorefrontSitePost`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.DeleteStorefrontSitePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteStorefrontSitePostRequest struct via the builder pattern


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


## GetStorefront

> GetStorefrontResponse GetStorefront(ctx).Execute()

Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefront(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefront``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefront`: GetStorefrontResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefront`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontRequest struct via the builder pattern


### Return type

**GetStorefrontResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontConsignmentConsignor

> GetStorefrontConsignmentConsignorResponse GetStorefrontConsignmentConsignor(ctx, id).Execute()

One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontConsignmentConsignor(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontConsignmentConsignor``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontConsignmentConsignor`: GetStorefrontConsignmentConsignorResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontConsignmentConsignor`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontConsignmentConsignorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontConsignmentConsignorStatement

> GetStorefrontConsignmentConsignorStatementResponse GetStorefrontConsignmentConsignorStatement(ctx, id).Month(month).Execute()

A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.

### Example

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
    month := "month_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.GetStorefrontConsignmentConsignorStatement(context.Background(), id).Month(month).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontConsignmentConsignorStatement``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontConsignmentConsignorStatement`: GetStorefrontConsignmentConsignorStatementResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontConsignmentConsignorStatement`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontConsignmentConsignorStatementRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **month** | **string** |  | 

### Return type

**GetStorefrontConsignmentConsignorStatementResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontConsignmentNeedsYou

> GetStorefrontConsignmentNeedsYouResponse GetStorefrontConsignmentNeedsYou(ctx).Limit(limit).Execute()

What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    limit := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.GetStorefrontConsignmentNeedsYou(context.Background()).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontConsignmentNeedsYou``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontConsignmentNeedsYou`: GetStorefrontConsignmentNeedsYouResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontConsignmentNeedsYou`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontConsignmentNeedsYouRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **float32** |  | 

### Return type

**GetStorefrontConsignmentNeedsYouResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontConsignmentSetting

> GetStorefrontConsignmentSettingResponse GetStorefrontConsignmentSetting(ctx).Execute()

Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontConsignmentSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontConsignmentSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontConsignmentSetting`: GetStorefrontConsignmentSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontConsignmentSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontConsignmentSettingRequest struct via the builder pattern


### Return type

**GetStorefrontConsignmentSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontMerch

> GetStorefrontMerchResponse GetStorefrontMerch(ctx).Execute()

Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontMerch(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontMerch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontMerch`: GetStorefrontMerchResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontMerch`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontMerchRequest struct via the builder pattern


### Return type

**GetStorefrontMerchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontProfile

> GetStorefrontProfileResponse GetStorefrontProfile(ctx).Execute()

Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontProfile(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontProfile``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontProfile`: GetStorefrontProfileResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontProfile`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontProfileRequest struct via the builder pattern


### Return type

**GetStorefrontProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontReviewSummary

> GetStorefrontReviewSummaryResponse GetStorefrontReviewSummary(ctx).Execute()

The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontReviewSummary(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontReviewSummary``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontReviewSummary`: GetStorefrontReviewSummaryResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontReviewSummary`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontReviewSummaryRequest struct via the builder pattern


### Return type

**GetStorefrontReviewSummaryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontShipping

> GetStorefrontShippingResponse GetStorefrontShipping(ctx).Execute()

Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontShipping(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontShipping``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontShipping`: GetStorefrontShippingResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontShipping`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontShippingRequest struct via the builder pattern


### Return type

**GetStorefrontShippingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontSite

> StorefrontResponse3 GetStorefrontSite(ctx).Execute()

Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontSite(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontSite``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontSite`: StorefrontResponse3
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontSite`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontSiteRequest struct via the builder pattern


### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontSitePost

> StorefrontSitePostResponse GetStorefrontSitePost(ctx, id).Execute()

One Journal post: its draft, what is live, status and dates.

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontSitePost(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontSitePost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontSitePost`: StorefrontSitePostResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontSitePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontSitePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStorefrontTradeSite

> StorefrontResponse3 GetStorefrontTradeSite(ctx).Execute()

Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).

### Example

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
    resp, r, err := apiClient.StorefrontApi.GetStorefrontTradeSite(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.GetStorefrontTradeSite``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStorefrontTradeSite`: StorefrontResponse3
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.GetStorefrontTradeSite`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetStorefrontTradeSiteRequest struct via the builder pattern


### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStorefrontConsignmentConsignors

> ListStorefrontConsignmentConsignorsResponse ListStorefrontConsignmentConsignors(ctx).Q(q).Status(status).Owed(owed).Page(page).PageSize(pageSize).Execute()

Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).

### Example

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
    status := "status_example" // string |  (optional)
    owed := "owed_example" // string | owed = something is owed to them right now. (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.ListStorefrontConsignmentConsignors(context.Background()).Q(q).Status(status).Owed(owed).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.ListStorefrontConsignmentConsignors``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStorefrontConsignmentConsignors`: ListStorefrontConsignmentConsignorsResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.ListStorefrontConsignmentConsignors`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListStorefrontConsignmentConsignorsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **status** | **string** |  | 
 **owed** | **string** | owed &#x3D; something is owed to them right now. | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListStorefrontConsignmentConsignorsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStorefrontConsignmentIntakes

> ListStorefrontConsignmentIntakesResponse ListStorefrontConsignmentIntakes(ctx).Status(status).Page(page).PageSize(pageSize).Execute()

Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.

### Example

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
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.ListStorefrontConsignmentIntakes(context.Background()).Status(status).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.ListStorefrontConsignmentIntakes``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStorefrontConsignmentIntakes`: ListStorefrontConsignmentIntakesResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.ListStorefrontConsignmentIntakes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListStorefrontConsignmentIntakesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListStorefrontConsignmentIntakesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStorefrontHighlights

> ListStorefrontHighlightsResponse ListStorefrontHighlights(ctx).Execute()

Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.

### Example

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
    resp, r, err := apiClient.StorefrontApi.ListStorefrontHighlights(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.ListStorefrontHighlights``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStorefrontHighlights`: ListStorefrontHighlightsResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.ListStorefrontHighlights`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListStorefrontHighlightsRequest struct via the builder pattern


### Return type

**ListStorefrontHighlightsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStorefrontReviews

> ListStorefrontReviewsResponse ListStorefrontReviews(ctx).Q(q).Source(source).Rating(rating).Reply(reply).Visibility(visibility).Sort(sort).Page(page).PageSize(pageSize).Execute()

Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).

### Example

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
    source := "source_example" // string | REVIEW_SOURCES, or all. (optional)
    rating := "rating_example" // string |  (optional)
    reply := "reply_example" // string | needs = no reply yet; replied = has one. (optional)
    visibility := "visibility_example" // string | shown = on the showcase; hidden = taken off it; featured = pinned. (optional)
    sort := "sort_example" // string |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.ListStorefrontReviews(context.Background()).Q(q).Source(source).Rating(rating).Reply(reply).Visibility(visibility).Sort(sort).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.ListStorefrontReviews``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStorefrontReviews`: ListStorefrontReviewsResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.ListStorefrontReviews`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListStorefrontReviewsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **source** | **string** | REVIEW_SOURCES, or all. | 
 **rating** | **string** |  | 
 **reply** | **string** | needs &#x3D; no reply yet; replied &#x3D; has one. | 
 **visibility** | **string** | shown &#x3D; on the showcase; hidden &#x3D; taken off it; featured &#x3D; pinned. | 
 **sort** | **string** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**ListStorefrontReviewsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStorefrontSections

> StorefrontResponse4 ListStorefrontSections(ctx).Execute()

Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.

### Example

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
    resp, r, err := apiClient.StorefrontApi.ListStorefrontSections(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.ListStorefrontSections``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStorefrontSections`: StorefrontResponse4
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.ListStorefrontSections`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListStorefrontSectionsRequest struct via the builder pattern


### Return type

**StorefrontResponse4**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStorefrontSitePosts

> ListStorefrontSitePostsResponse ListStorefrontSitePosts(ctx).Execute()

Your website's Journal posts (drafts and published), newest change first.

### Example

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
    resp, r, err := apiClient.StorefrontApi.ListStorefrontSitePosts(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.ListStorefrontSitePosts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStorefrontSitePosts`: ListStorefrontSitePostsResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.ListStorefrontSitePosts`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListStorefrontSitePostsRequest struct via the builder pattern


### Return type

**ListStorefrontSitePostsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStorefrontSiteVersions

> ListStorefrontSiteVersionsResponse ListStorefrontSiteVersions(ctx).Execute()

Saved versions of the website, newest first (publish, restore and template points; up to 30).

### Example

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
    resp, r, err := apiClient.StorefrontApi.ListStorefrontSiteVersions(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.ListStorefrontSiteVersions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStorefrontSiteVersions`: ListStorefrontSiteVersionsResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.ListStorefrontSiteVersions`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListStorefrontSiteVersionsRequest struct via the builder pattern


### Return type

**ListStorefrontSiteVersionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStorefrontStoryArchive

> ListStorefrontStoryArchiveResponse ListStorefrontStoryArchive(ctx).Before(before).Limit(limit).Execute()

Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    before := "before_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.ListStorefrontStoryArchive(context.Background()).Before(before).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.ListStorefrontStoryArchive``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStorefrontStoryArchive`: ListStorefrontStoryArchiveResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.ListStorefrontStoryArchive`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListStorefrontStoryArchiveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **before** | **string** |  | 
 **limit** | **float32** |  | 

### Return type

**ListStorefrontStoryArchiveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefront

> GetStorefrontResponse UpdateStorefront(ctx).UpdateStorefrontRequest(updateStorefrontRequest).Execute()

Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateStorefrontRequest := *openapiclient.NewUpdateStorefrontRequest() // UpdateStorefrontRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefront(context.Background()).UpdateStorefrontRequest(updateStorefrontRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefront``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefront`: GetStorefrontResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefront`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontRequest** | **UpdateStorefrontRequest** |  | 

### Return type

**GetStorefrontResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontConsignmentConsignor

> CreateStorefrontConsignmentConsignorResponse UpdateStorefrontConsignmentConsignor(ctx, id).UpdateStorefrontConsignmentConsignorRequest(updateStorefrontConsignmentConsignorRequest).Execute()

Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).

### Example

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
    updateStorefrontConsignmentConsignorRequest := *openapiclient.NewUpdateStorefrontConsignmentConsignorRequest() // UpdateStorefrontConsignmentConsignorRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontConsignmentConsignor(context.Background(), id).UpdateStorefrontConsignmentConsignorRequest(updateStorefrontConsignmentConsignorRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontConsignmentConsignor``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontConsignmentConsignor`: CreateStorefrontConsignmentConsignorResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontConsignmentConsignor`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontConsignmentConsignorRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateStorefrontConsignmentConsignorRequest** | **UpdateStorefrontConsignmentConsignorRequest** |  | 

### Return type

**CreateStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontConsignmentSetting

> GetStorefrontConsignmentSettingResponse UpdateStorefrontConsignmentSetting(ctx).UpdateStorefrontConsignmentSettingRequest(updateStorefrontConsignmentSettingRequest).Execute()

Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateStorefrontConsignmentSettingRequest := *openapiclient.NewUpdateStorefrontConsignmentSettingRequest() // UpdateStorefrontConsignmentSettingRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontConsignmentSetting(context.Background()).UpdateStorefrontConsignmentSettingRequest(updateStorefrontConsignmentSettingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontConsignmentSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontConsignmentSetting`: GetStorefrontConsignmentSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontConsignmentSetting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontConsignmentSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontConsignmentSettingRequest** | **UpdateStorefrontConsignmentSettingRequest** |  | 

### Return type

**GetStorefrontConsignmentSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontHighlight

> StorefrontHighlightResponse UpdateStorefrontHighlight(ctx, id).UpdateStorefrontHighlightRequest(updateStorefrontHighlightRequest).Execute()

Rename a highlight or change its cover (coverUrl null = use the first story).

### Example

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
    updateStorefrontHighlightRequest := *openapiclient.NewUpdateStorefrontHighlightRequest() // UpdateStorefrontHighlightRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontHighlight(context.Background(), id).UpdateStorefrontHighlightRequest(updateStorefrontHighlightRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontHighlight``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontHighlight`: StorefrontHighlightResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontHighlight`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontHighlightRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateStorefrontHighlightRequest** | **UpdateStorefrontHighlightRequest** |  | 

### Return type

**StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontHighlightItemOrder

> StorefrontHighlightResponse UpdateStorefrontHighlightItemOrder(ctx, id).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()

Set the order of a highlight’s saved stories: every item id, first to last.

### Example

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
    createSaleBulkDeleteRequest := *openapiclient.NewCreateSaleBulkDeleteRequest([]string{"Ids_example"}) // CreateSaleBulkDeleteRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontHighlightItemOrder(context.Background(), id).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontHighlightItemOrder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontHighlightItemOrder`: StorefrontHighlightResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontHighlightItemOrder`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontHighlightItemOrderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest** |  | 

### Return type

**StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontHighlightOrder

> ListStorefrontHighlightsResponse UpdateStorefrontHighlightOrder(ctx).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()

Set the highlight order in one call: every highlight id, first to last.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createSaleBulkDeleteRequest := *openapiclient.NewCreateSaleBulkDeleteRequest([]string{"Ids_example"}) // CreateSaleBulkDeleteRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontHighlightOrder(context.Background()).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontHighlightOrder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontHighlightOrder`: ListStorefrontHighlightsResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontHighlightOrder`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontHighlightOrderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest** |  | 

### Return type

**ListStorefrontHighlightsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontProfile

> UpdateStorefrontProfileResponse UpdateStorefrontProfile(ctx).Execute()

Replace your shop profile (a complete ShopProfile). Saved straight away.

### Example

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
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontProfile(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontProfile``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontProfile`: UpdateStorefrontProfileResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontProfile`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontProfileRequest struct via the builder pattern


### Return type

**UpdateStorefrontProfileResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontReview

> UpdateStorefrontReviewResponse UpdateStorefrontReview(ctx, id).UpdateStorefrontReviewRequest(updateStorefrontReviewRequest).Execute()

Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.

### Example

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
    updateStorefrontReviewRequest := *openapiclient.NewUpdateStorefrontReviewRequest() // UpdateStorefrontReviewRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontReview(context.Background(), id).UpdateStorefrontReviewRequest(updateStorefrontReviewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontReview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontReview`: UpdateStorefrontReviewResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontReview`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontReviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateStorefrontReviewRequest** | **UpdateStorefrontReviewRequest** |  | 

### Return type

**UpdateStorefrontReviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontSection

> StorefrontSectionResponse UpdateStorefrontSection(ctx, id).UpdateStorefrontSectionRequest(updateStorefrontSectionRequest).Execute()

Rename, show/hide, refill (listings shelves) or reconfigure a section.

### Example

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
    updateStorefrontSectionRequest := *openapiclient.NewUpdateStorefrontSectionRequest() // UpdateStorefrontSectionRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontSection(context.Background(), id).UpdateStorefrontSectionRequest(updateStorefrontSectionRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontSection``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontSection`: StorefrontSectionResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontSection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontSectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateStorefrontSectionRequest** | **UpdateStorefrontSectionRequest** |  | 

### Return type

**StorefrontSectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontSectionReorder

> StorefrontResponse4 UpdateStorefrontSectionReorder(ctx).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()

Set the section order in one atomic call: every section id, top to bottom.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createSaleBulkDeleteRequest := *openapiclient.NewCreateSaleBulkDeleteRequest([]string{"Ids_example"}) // CreateSaleBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontSectionReorder(context.Background()).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontSectionReorder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontSectionReorder`: StorefrontResponse4
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontSectionReorder`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontSectionReorderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest** |  | 

### Return type

**StorefrontResponse4**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontShipping

> GetStorefrontShippingResponse UpdateStorefrontShipping(ctx).UpdateStorefrontShippingRequest(updateStorefrontShippingRequest).Execute()

Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateStorefrontShippingRequest := *openapiclient.NewUpdateStorefrontShippingRequest() // UpdateStorefrontShippingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontShipping(context.Background()).UpdateStorefrontShippingRequest(updateStorefrontShippingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontShipping``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontShipping`: GetStorefrontShippingResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontShipping`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontShippingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontShippingRequest** | **UpdateStorefrontShippingRequest** |  | 

### Return type

**GetStorefrontShippingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontSiteDraft

> StorefrontResponse2 UpdateStorefrontSiteDraft(ctx).Execute()

Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.

### Example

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
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontSiteDraft(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontSiteDraft``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontSiteDraft`: StorefrontResponse2
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontSiteDraft`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontSiteDraftRequest struct via the builder pattern


### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontSiteEnabled

> StorefrontResponse3 UpdateStorefrontSiteEnabled(ctx).Execute()

Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.

### Example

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
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontSiteEnabled(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontSiteEnabled``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontSiteEnabled`: StorefrontResponse3
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontSiteEnabled`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontSiteEnabledRequest struct via the builder pattern


### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontSitePost

> StorefrontSitePostResponse UpdateStorefrontSitePost(ctx, id).CreateStorefrontSitePostRequest(createStorefrontSitePostRequest).Execute()

Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.

### Example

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
    createStorefrontSitePostRequest := *openapiclient.NewCreateStorefrontSitePostRequest() // CreateStorefrontSitePostRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontSitePost(context.Background(), id).CreateStorefrontSitePostRequest(createStorefrontSitePostRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontSitePost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontSitePost`: StorefrontSitePostResponse
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontSitePost`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontSitePostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createStorefrontSitePostRequest** | **CreateStorefrontSitePostRequest** |  | 

### Return type

**StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontTradeSiteDraft

> StorefrontResponse2 UpdateStorefrontTradeSiteDraft(ctx).UpdateStorefrontTradeSiteDraftRequest(updateStorefrontTradeSiteDraftRequest).Execute()

Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateStorefrontTradeSiteDraftRequest := *openapiclient.NewUpdateStorefrontTradeSiteDraftRequest(interface{}(123)) // UpdateStorefrontTradeSiteDraftRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontTradeSiteDraft(context.Background()).UpdateStorefrontTradeSiteDraftRequest(updateStorefrontTradeSiteDraftRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontTradeSiteDraft``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontTradeSiteDraft`: StorefrontResponse2
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontTradeSiteDraft`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontTradeSiteDraftRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontTradeSiteDraftRequest** | **UpdateStorefrontTradeSiteDraftRequest** |  | 

### Return type

**StorefrontResponse2**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontTradeSiteEnabled

> StorefrontResponse3 UpdateStorefrontTradeSiteEnabled(ctx).EnabledRequest(enabledRequest).Execute()

Switch the trade site on (needs a publish first) or off.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    enabledRequest := *openapiclient.NewEnabledRequest(false) // EnabledRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontTradeSiteEnabled(context.Background()).EnabledRequest(enabledRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontTradeSiteEnabled``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontTradeSiteEnabled`: StorefrontResponse3
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontTradeSiteEnabled`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontTradeSiteEnabledRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **enabledRequest** | **EnabledRequest** |  | 

### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStorefrontTradeSiteGating

> StorefrontResponse3 UpdateStorefrontTradeSiteGating(ctx).UpdateStorefrontTradeSiteGatingRequest(updateStorefrontTradeSiteGatingRequest).Execute()

Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateStorefrontTradeSiteGatingRequest := *openapiclient.NewUpdateStorefrontTradeSiteGatingRequest("Gating_example") // UpdateStorefrontTradeSiteGatingRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.StorefrontApi.UpdateStorefrontTradeSiteGating(context.Background()).UpdateStorefrontTradeSiteGatingRequest(updateStorefrontTradeSiteGatingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `StorefrontApi.UpdateStorefrontTradeSiteGating``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStorefrontTradeSiteGating`: StorefrontResponse3
    fmt.Fprintf(os.Stdout, "Response from `StorefrontApi.UpdateStorefrontTradeSiteGating`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStorefrontTradeSiteGatingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateStorefrontTradeSiteGatingRequest** | **UpdateStorefrontTradeSiteGatingRequest** |  | 

### Return type

**StorefrontResponse3**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

