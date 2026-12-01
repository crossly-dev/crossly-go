# \ListingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateAiDetectionDispute**](ListingsApi.md#CreateAiDetectionDispute) | **Post** /v1/ai-detections/{id}/dispute | Dispute an AI-image detection on your photo (sends it to Crossly review).
[**CreateEvent**](ListingsApi.md#CreateEvent) | **Post** /v1/events | Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.
[**CreateEventPublish**](ListingsApi.md#CreateEventPublish) | **Post** /v1/events/{id}/publish | Publish an event: its page goes live, and with notifyFollowers your followers are told once.
[**CreateListing**](ListingsApi.md#CreateListing) | **Post** /v1/listings | Create a listing and fan out crosspost jobs across platforms.
[**CreateListingBulk**](ListingsApi.md#CreateListingBulk) | **Post** /v1/listings/bulk | Create up to 50 listings in one call, with a result per item.
[**CreateListingBulkAttachShow**](ListingsApi.md#CreateListingBulkAttachShow) | **Post** /v1/listings/bulk-attach-show | Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).
[**CreateListingBulkAutomation**](ListingsApi.md#CreateListingBulkAutomation) | **Post** /v1/listings/bulk-automation | Run a one-click bulk automation (offers, share, relist, price drop) on a selection.
[**CreateListingBulkAutomationPreview**](ListingsApi.md#CreateListingBulkAutomationPreview) | **Post** /v1/listings/bulk-automation/preview | Preview a one-click bulk automation: which listings are eligible and why the others are skipped.
[**CreateListingBulkCheckStatus**](ListingsApi.md#CreateListingBulkCheckStatus) | **Post** /v1/listings/bulk-check-status | Check listing status on platforms
[**CreateListingBulkCrosspost**](ListingsApi.md#CreateListingBulkCrosspost) | **Post** /v1/listings/bulk-crosspost | Bulk crosspost (no delist phase)
[**CreateListingBulkCrosspostPreflight**](ListingsApi.md#CreateListingBulkCrosspostPreflight) | **Post** /v1/listings/bulk-crosspost/preflight | Preflight a bulk crosspost: which marketplaces can take the selection
[**CreateListingBulkDelete**](ListingsApi.md#CreateListingBulkDelete) | **Post** /v1/listings/bulk-delete | Bulk archive + delist
[**CreateListingBulkDelist**](ListingsApi.md#CreateListingBulkDelist) | **Post** /v1/listings/bulk-delist | Bulk delist from platforms
[**CreateListingBulkDelistPreview**](ListingsApi.md#CreateListingBulkDelistPreview) | **Post** /v1/listings/bulk-delist-preview | Preview which marketplaces a delist would touch
[**CreateListingBulkDuplicate**](ListingsApi.md#CreateListingBulkDuplicate) | **Post** /v1/listings/bulk-duplicate | One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.
[**CreateListingBulkHardDelete**](ListingsApi.md#CreateListingBulkHardDelete) | **Post** /v1/listings/bulk-hard-delete | Permanently delete listings (live ones need allowLive)
[**CreateListingBulkRelist**](ListingsApi.md#CreateListingBulkRelist) | **Post** /v1/listings/bulk-relist | Bulk relist across platforms
[**CreateListingBulkUpdate**](ListingsApi.md#CreateListingBulkUpdate) | **Post** /v1/listings/bulk-update | Bulk update listing fields
[**CreateListingBulkUpdatePreview**](ListingsApi.md#CreateListingBulkUpdatePreview) | **Post** /v1/listings/bulk-update/preview | Preview a bulk listing field update
[**CreateListingById**](ListingsApi.md#CreateListingById) | **Post** /v1/listings/by-ids | Fetch hydrated listings by ID
[**CreateListingChangeSetRevert**](ListingsApi.md#CreateListingChangeSetRevert) | **Post** /v1/listings/change-sets/{id}/revert | Undo a change set.
[**CreateListingCheckDuplicate**](ListingsApi.md#CreateListingCheckDuplicate) | **Post** /v1/listings/check-duplicates | Check whether the seller already owns something matching this title/photo, and what to do about it.
[**CreateListingCombine**](ListingsApi.md#CreateListingCombine) | **Post** /v1/listings/combine | Combine duplicate listings into one: sums their stock, delists and archives the rest.
[**CreateListingCsvExport**](ListingsApi.md#CreateListingCsvExport) | **Post** /v1/listings/csv/export | Export listings as CSV: the listings list query as &#x60;filter&#x60;, or &#x60;listingIds&#x60;, with &#x60;columns&#x60; [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).
[**CreateListingCsvImportCommit**](ListingsApi.md#CreateListingCsvImportCommit) | **Post** /v1/listings/csv/import/commit | Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.
[**CreateListingCsvImportValidate**](ListingsApi.md#CreateListingCsvImportValidate) | **Post** /v1/listings/csv/import/validate | Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.
[**CreateListingDelistOutcomeRetry**](ListingsApi.md#CreateListingDelistOutcomeRetry) | **Post** /v1/listings/delist-outcomes/{id}/retry | Retry a sale&#39;s failed delist on one marketplace.
[**CreateListingDiscrepancyResolve**](ListingsApi.md#CreateListingDiscrepancyResolve) | **Post** /v1/listings/{id}/discrepancies/{discrepancyId}/resolve | Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.
[**CreateListingDuplicate**](ListingsApi.md#CreateListingDuplicate) | **Post** /v1/listings/{id}/duplicate | Copy a listing into 1-50 new drafts titled like the original (no \&quot;[COPY]\&quot; suffix; &#x60;duplicatedFromId&#x60; links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).
[**CreateListingImportByUrl**](ListingsApi.md#CreateListingImportByUrl) | **Post** /v1/listings/{id}/import-by-url | Attach a real platform listing to this listing by pasting its live URL.
[**CreateListingIssueDismiss**](ListingsApi.md#CreateListingIssueDismiss) | **Post** /v1/listings/issues/{key}/dismiss | Dismiss a listing issue for 7 or 30 days, or for good.
[**CreateListingIssueFix**](ListingsApi.md#CreateListingIssueFix) | **Post** /v1/listings/issues/{key}/fix | Run a listing issue&#39;s one-click fix.
[**CreateListingMagicFill**](ListingsApi.md#CreateListingMagicFill) | **Post** /v1/listings/{id}/magic-fill | Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.
[**CreateListingMarketplaceFit**](ListingsApi.md#CreateListingMarketplaceFit) | **Post** /v1/listings/marketplace-fit | Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.
[**CreateListingMerge**](ListingsApi.md#CreateListingMerge) | **Post** /v1/listings/merge | Merge the same item listed on different marketplaces into one listing; all stay live.
[**CreateListingPhotoCleanup**](ListingsApi.md#CreateListingPhotoCleanup) | **Post** /v1/listings/photos/cleanup | Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan&#39;s monthly photo edits (failed photos are free). Returns a jobId to poll.
[**CreateListingPhotoVariantRevert**](ListingsApi.md#CreateListingPhotoVariantRevert) | **Post** /v1/listings/photos/variants/{variantId}/revert | Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).
[**CreateListingProposal**](ListingsApi.md#CreateListingProposal) | **Post** /v1/listings/proposals | Propose listing changes for review.
[**CreateListingProposalApply**](ListingsApi.md#CreateListingProposalApply) | **Post** /v1/listings/proposals/{id}/apply | Approve proposed changes.
[**CreateListingProposalRegenerate**](ListingsApi.md#CreateListingProposalRegenerate) | **Post** /v1/listings/proposals/{id}/regenerate | Rewrite proposed changes with a new instruction.
[**CreateListingProposalReject**](ListingsApi.md#CreateListingProposalReject) | **Post** /v1/listings/proposals/{id}/reject | Reject proposed changes.
[**CreateListingPublishTaskDiscard**](ListingsApi.md#CreateListingPublishTaskDiscard) | **Post** /v1/listings/publish-tasks/{id}/discard | Discard a failed publish task.
[**CreateListingPublishTaskRetry**](ListingsApi.md#CreateListingPublishTaskRetry) | **Post** /v1/listings/publish-tasks/retry | Retry failed publish tasks.
[**CreateListingRevisionRestore**](ListingsApi.md#CreateListingRevisionRestore) | **Post** /v1/listings/{id}/revisions/{revisionId}/restore | Restore a listing to an earlier version.
[**CreateListingSchedule**](ListingsApi.md#CreateListingSchedule) | **Post** /v1/listings/schedule | Schedule a publish, delist or relist of listings for a time, or on a drip over days.
[**CreateListingSearchParse**](ListingsApi.md#CreateListingSearchParse) | **Post** /v1/listings/search/parse | Turn a request in words (\&quot;sold Nike over $50 this month\&quot;) into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in &#x60;dropped&#x60;.
[**CreateListingTagBulk**](ListingsApi.md#CreateListingTagBulk) | **Post** /v1/listings/tags/bulk | Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). &#x60;dryRun&#x60; reports what would change.
[**CreateListingTagRename**](ListingsApi.md#CreateListingTagRename) | **Post** /v1/listings/tags/rename | Rename a tag on every listing; merges into &#x60;to&#x60; when it already exists.
[**CreateListingUnschedule**](ListingsApi.md#CreateListingUnschedule) | **Post** /v1/listings/{id}/unschedule | Take a listing off the scheduled queue.
[**CreateListingWordCheck**](ListingsApi.md#CreateListingWordCheck) | **Post** /v1/listings/word-check | Check a listing&#39;s words against the store&#39;s word alerts.
[**CreateListingWordRule**](ListingsApi.md#CreateListingWordRule) | **Post** /v1/listing-word-rules | Add a word alert to the store.
[**CreateLiveDestination**](ListingsApi.md#CreateLiveDestination) | **Post** /v1/live/destinations | Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.
[**CreateLiveDestinationTest**](ListingsApi.md#CreateLiveDestinationTest) | **Post** /v1/live/destinations/{id}/test | Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.
[**CreateLiveStream**](ListingsApi.md#CreateLiveStream) | **Post** /v1/live-streams | Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); &#x60;fromVault&#x60; names those that ship from your Crossly vault.
[**CreateLiveStreamClip**](ListingsApi.md#CreateLiveStreamClip) | **Post** /v1/live-streams/{id}/clips | Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.
[**CreateLiveStreamConnection**](ListingsApi.md#CreateLiveStreamConnection) | **Post** /v1/live-streams/{id}/connection | The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured&#x3D;false (with a reason) when the deployment has no streaming provider.
[**CreateLiveStreamConnectionRotate**](ListingsApi.md#CreateLiveStreamConnectionRotate) | **Post** /v1/live-streams/{id}/connection/rotate | Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.
[**CreateLiveStreamEnd**](ListingsApi.md#CreateLiveStreamEnd) | **Post** /v1/live-streams/{id}/end | End the show. Idempotent.
[**CreateLiveStreamNextLineup**](ListingsApi.md#CreateLiveStreamNextLineup) | **Post** /v1/live-streams/next/lineup | Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.
[**CreateLiveStreamPinLaunch**](ListingsApi.md#CreateLiveStreamPinLaunch) | **Post** /v1/live-streams/{id}/pin-launch | Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns &#x60;{ ok }&#x60;.
[**CreateLiveStreamStart**](ListingsApi.md#CreateLiveStreamStart) | **Post** /v1/live-streams/{id}/start | Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.
[**CreatePassport**](ListingsApi.md#CreatePassport) | **Post** /v1/passports | Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).
[**CreatePassportDraft**](ListingsApi.md#CreatePassportDraft) | **Post** /v1/passports/drafts | Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.
[**CreatePassportDraftActivate**](ListingsApi.md#CreatePassportDraftActivate) | **Post** /v1/passports/drafts/{id}/activate | Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.
[**CreatePassportDraftCaptureLink**](ListingsApi.md#CreatePassportDraftCaptureLink) | **Post** /v1/passports/drafts/{id}/capture-link | A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.
[**CreatePassportPrint**](ListingsApi.md#CreatePassportPrint) | **Post** /v1/passports/print | Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.
[**CreatePassportRevoke**](ListingsApi.md#CreatePassportRevoke) | **Post** /v1/passports/{id}/revoke | Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.
[**CreatePassportTag**](ListingsApi.md#CreatePassportTag) | **Post** /v1/passports/{id}/tag | Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.
[**CreateRentalBulkRentable**](ListingsApi.md#CreateRentalBulkRentable) | **Post** /v1/rentals/bulk-rentable | Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).
[**CreateShopLimitRequest**](ListingsApi.md#CreateShopLimitRequest) | **Post** /v1/shop-limits/requests | Ask for a higher Crossly Shop selling limit.
[**CreateStory**](ListingsApi.md#CreateStory) | **Post** /v1/stories | Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.
[**CreateVariationGroup**](ListingsApi.md#CreateVariationGroup) | **Post** /v1/variation-groups | Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\&quot;buy any 3\&quot;).
[**CreateVariationGroupGenerate**](ListingsApi.md#CreateVariationGroupGenerate) | **Post** /v1/variation-groups/generate | Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.
[**CreateVariationGroupGenerateMatrix**](ListingsApi.md#CreateVariationGroupGenerateMatrix) | **Post** /v1/variation-groups/generate-matrix | Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.
[**CreateVariationGroupPublish**](ListingsApi.md#CreateVariationGroupPublish) | **Post** /v1/variation-groups/{id}/publish | Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.
[**CreateVideoStudioFinalize**](ListingsApi.md#CreateVideoStudioFinalize) | **Post** /v1/video-studio/finalize | Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing&#39;s video.
[**CreateVideoStudioUploadUrl**](ListingsApi.md#CreateVideoStudioUploadUrl) | **Post** /v1/video-studio/upload-url | Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.
[**DeleteEvent**](ListingsApi.md#DeleteEvent) | **Delete** /v1/events/{id} | Delete a draft, or cancel a published event (its page then says it was called off).
[**DeleteListing**](ListingsApi.md#DeleteListing) | **Delete** /v1/listings/{id} | Delist a listing (optionally narrowed to specific platforms via ?platforms&#x3D;).
[**DeleteListingTag**](ListingsApi.md#DeleteListingTag) | **Delete** /v1/listings/tags/{tag} | Remove a tag (any case) from every listing.
[**DeleteListingWordRule**](ListingsApi.md#DeleteListingWordRule) | **Delete** /v1/listing-word-rules/{id} | Remove a word alert.
[**DeleteLiveClip**](ListingsApi.md#DeleteLiveClip) | **Delete** /v1/live-clips/{clipId} | Take a clip down.
[**DeleteLiveDestination**](ListingsApi.md#DeleteLiveDestination) | **Delete** /v1/live/destinations/{id} | Remove a simulcast destination. Refused while a live show is sending to it.
[**DeleteLiveStreamPinLaunch**](ListingsApi.md#DeleteLiveStreamPinLaunch) | **Delete** /v1/live-streams/{id}/pin-launch | Unpin the launch from your live show. Returns &#x60;{ ok }&#x60;.
[**DeleteRentalOffer**](ListingsApi.md#DeleteRentalOffer) | **Delete** /v1/rentals/offers/{platformListingId} | Stop offering a listing for rent (existing bookings stand).
[**DeleteStory**](ListingsApi.md#DeleteStory) | **Delete** /v1/stories/{id} | Take one story slide down before it expires.
[**DeleteVariationGroup**](ListingsApi.md#DeleteVariationGroup) | **Delete** /v1/variation-groups/{id} | Dissolve a group. Its options stay as ordinary listings.
[**GetEvent**](ListingsApi.md#GetEvent) | **Get** /v1/events/{id} | One of your events.
[**GetEventAnalytic**](ListingsApi.md#GetEventAnalytic) | **Get** /v1/events/{id}/analytics | Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).
[**GetListing**](ListingsApi.md#GetListing) | **Get** /v1/listings/{id} | Get one listing with its platform rows.
[**GetListingChangeSet**](ListingsApi.md#GetListingChangeSet) | **Get** /v1/listings/change-sets/{id} | Get a change set with its revisions.
[**GetListingCsvColumn**](ListingsApi.md#GetListingCsvColumn) | **Get** /v1/listings/csv/columns | The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.
[**GetListingDefault**](ListingsApi.md#GetListingDefault) | **Get** /v1/listing-defaults | Get the store&#39;s listing defaults.
[**GetListingFacet**](ListingsApi.md#GetListingFacet) | **Get** /v1/listings/facets | Distinct brands + categories across listings + inventory.
[**GetListingPhotoCleanup**](ListingsApi.md#GetListingPhotoCleanup) | **Get** /v1/listings/photos/cleanup/{jobId} | A photo cleanup&#39;s progress and every photo it replaced (sourceUrl → url, with the variant id to revert).
[**GetListingProposal**](ListingsApi.md#GetListingProposal) | **Get** /v1/listings/proposals/{id} | Get a proposal with its items.
[**GetListingReadiness**](ListingsApi.md#GetListingReadiness) | **Get** /v1/listings/{id}/readiness | Check whether a listing has everything each marketplace requires before publishing.
[**GetListingSkuExist**](ListingsApi.md#GetListingSkuExist) | **Get** /v1/listings/sku-exists | Check whether a SKU is already used by one of this user&#39;s items.
[**GetListingWordRule**](ListingsApi.md#GetListingWordRule) | **Get** /v1/listing-word-rules | List the store&#39;s word alerts.
[**GetLiveDestination**](ListingsApi.md#GetLiveDestination) | **Get** /v1/live/destinations | The store&#39;s simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported&#x3D;false when this deployment&#39;s video provider cannot re-broadcast.
[**GetLiveSetting**](ListingsApi.md#GetLiveSetting) | **Get** /v1/live-settings | The store&#39;s live-show defaults: the control room&#39;s preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool&#39;s starting entry rule (follow | comment + keyword | tip) and winner count.
[**GetLiveShowUpcoming**](ListingsApi.md#GetLiveShowUpcoming) | **Get** /v1/live/shows/upcoming | Your shows that can still take listings (scheduled or live), soonest first. include&#x3D;whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).
[**GetLiveStreamAnalytic**](ListingsApi.md#GetLiveStreamAnalytic) | **Get** /v1/live-streams/{id}/analytics | A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.
[**GetLiveStreamDestination**](ListingsApi.md#GetLiveStreamDestination) | **Get** /v1/live-streams/{id}/destinations | Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly&#39;s chat and checkout.
[**GetLiveStreamPromote**](ListingsApi.md#GetLiveStreamPromote) | **Get** /v1/live-streams/{id}/promote | A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).
[**GetLiveStreamPromoteSetting**](ListingsApi.md#GetLiveStreamPromoteSetting) | **Get** /v1/live-streams/promote-settings | Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).
[**GetLiveStreamRecap**](ListingsApi.md#GetLiveStreamRecap) | **Get** /v1/live-streams/{id}/recap | The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.
[**GetPassport**](ListingsApi.md#GetPassport) | **Get** /v1/passports/{id} | One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.
[**GetPassportDraft**](ListingsApi.md#GetPassportDraft) | **Get** /v1/passports/drafts/{id} | A passport draft and its passports (photos, serial, tag and label state of each).
[**GetPassportPrint**](ListingsApi.md#GetPassportPrint) | **Get** /v1/passports/print/{jobId} | Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.
[**GetPricingSetting**](ListingsApi.md#GetPricingSetting) | **Get** /v1/pricing/settings | Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.
[**GetPricingSoldComp**](ListingsApi.md#GetPricingSoldComp) | **Get** /v1/pricing/sold-comps | What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.
[**GetRentalPolicy**](ListingsApi.md#GetRentalPolicy) | **Get** /v1/rentals/policy | The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.
[**GetRentalSetting**](ListingsApi.md#GetRentalSetting) | **Get** /v1/rentals/settings | The store’s rental defaults (every item inherits them) and its payout timing.
[**GetShopLimit**](ListingsApi.md#GetShopLimit) | **Get** /v1/shop-limits | Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.
[**GetStockxCatalog**](ListingsApi.md#GetStockxCatalog) | **Get** /v1/stockx/catalog | Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.
[**GetStockxCatalogVariantMarketData**](ListingsApi.md#GetStockxCatalogVariantMarketData) | **Get** /v1/stockx/catalog/{productId}/variants/{variantId}/market-data | Lowest ask, highest bid and suggested prices for one StockX size.
[**GetStoryAnalytic**](ListingsApi.md#GetStoryAnalytic) | **Get** /v1/stories/{id}/analytics | One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.
[**ListCalendar**](ListingsApi.md#ListCalendar) | **Get** /v1/calendar | Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.
[**ListEventAttendees**](ListingsApi.md#ListEventAttendees) | **Get** /v1/events/{id}/attendees | Who RSVPd: display name, avatar, going or interested, and when. No contact details.
[**ListEvents**](ListingsApi.md#ListEvents) | **Get** /v1/events | Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.
[**ListListingAiDetections**](ListingsApi.md#ListListingAiDetections) | **Get** /v1/listings/{id}/ai-detections | Crossly&#39;s AI-image detections for a listing&#39;s photos.
[**ListListingChangeSets**](ListingsApi.md#ListListingChangeSets) | **Get** /v1/listings/change-sets | List change sets (edits that can be undone).
[**ListListingDelistOutcomes**](ListingsApi.md#ListListingDelistOutcomes) | **Get** /v1/listings/delist-outcomes | List delist outcomes: per sale, what happened on every other marketplace.
[**ListListingDiscrepancies**](ListingsApi.md#ListListingDiscrepancies) | **Get** /v1/listings/{id}/discrepancies | List detected marketplace-drift discrepancies for a listing.
[**ListListingIds**](ListingsApi.md#ListListingIds) | **Get** /v1/listings/ids | Filter listings → return matching id list (no pagination).
[**ListListingIssues**](ListingsApi.md#ListListingIssues) | **Get** /v1/listings/issues | List listing issues: what needs attention across the inventory, each with a one-click fix.
[**ListListingProposals**](ListingsApi.md#ListListingProposals) | **Get** /v1/listings/proposals | List proposed listing changes.
[**ListListingPublishTasks**](ListingsApi.md#ListListingPublishTasks) | **Get** /v1/listings/publish-tasks | List publish tasks (the Publishing queue).
[**ListListingRevisions**](ListingsApi.md#ListListingRevisions) | **Get** /v1/listings/{id}/revisions | List a listing&#39;s revisions.
[**ListListingScheduled**](ListingsApi.md#ListListingScheduled) | **Get** /v1/listings/scheduled | List the scheduled queue: every publish, delist and relist booked in a window, soonest first.
[**ListListingTagSuggest**](ListingsApi.md#ListListingTagSuggest) | **Get** /v1/listings/tags/suggest | Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); &#x60;known&#x60; &#x3D; you already use the tag.
[**ListListingTags**](ListingsApi.md#ListListingTags) | **Get** /v1/listings/tags | Your listing tags with how many listings carry each, most used first (case-insensitive; &#x60;q&#x60; filters).
[**ListListings**](ListingsApi.md#ListListings) | **Get** /v1/listings | List active platform listings.
[**ListLiveStreamClips**](ListingsApi.md#ListLiveStreamClips) | **Get** /v1/live-streams/{id}/clips | The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.
[**ListLiveStreams**](ListingsApi.md#ListLiveStreams) | **Get** /v1/live-streams | Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.
[**ListPassportEvents**](ListingsApi.md#ListPassportEvents) | **Get** /v1/passports/{id}/events | A passport’s event history, newest first (never a buyer or a price).
[**ListPassportPrintTargets**](ListingsApi.md#ListPassportPrintTargets) | **Get** /v1/passports/print-targets | Your printer agents (online, printers, default) and the passport label templates each can print.
[**ListPassports**](ListingsApi.md#ListPassports) | **Get** /v1/passports | Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.
[**ListRentalOffers**](ListingsApi.md#ListRentalOffers) | **Get** /v1/rentals/offers | What you offer for rent. Each offer carries &#x60;policy&#x60;: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with &#x60;returnPolicyOverride&#x60; when the offer writes its own return text.
[**ListStockxCatalogVariants**](ListingsApi.md#ListStockxCatalogVariants) | **Get** /v1/stockx/catalog/{productId}/variants | List the sizes (variants) of a StockX catalog product.
[**ListStories**](ListingsApi.md#ListStories) | **Get** /v1/stories | Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.
[**ListStoryAuto**](ListingsApi.md#ListStoryAuto) | **Get** /v1/stories/auto | Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.
[**UpdateEvent**](ListingsApi.md#UpdateEvent) | **Patch** /v1/events/{id} | Edit an event. Omitted fields are unchanged; null clears.
[**UpdateHotspot**](ListingsApi.md#UpdateHotspot) | **Put** /v1/hotspots | Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.
[**UpdateListing**](ListingsApi.md#UpdateListing) | **Patch** /v1/listings/{id} | Edit a listing and fan out update jobs to existing platform listings.
[**UpdateListingAssignee**](ListingsApi.md#UpdateListingAssignee) | **Patch** /v1/listings/assignee | Assign many listings to a teammate, round robin across several, or unassign them (null).
[**UpdateListingAssigneeById**](ListingsApi.md#UpdateListingAssigneeById) | **Patch** /v1/listings/{id}/assignee | Assign one listing to a teammate, or unassign it (null).
[**UpdateListingCsvPreset**](ListingsApi.md#UpdateListingCsvPreset) | **Put** /v1/listings/csv/presets | Replace the store&#39;s saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).
[**UpdateListingCustom**](ListingsApi.md#UpdateListingCustom) | **Put** /v1/listings/{id}/customs | Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.
[**UpdateListingDefault**](ListingsApi.md#UpdateListingDefault) | **Put** /v1/listing-defaults | Update the store&#39;s listing defaults.
[**UpdateListingPlatformListing**](ListingsApi.md#UpdateListingPlatformListing) | **Patch** /v1/listings/{id}/platform-listings/{plId} | Set one marketplace copy&#39;s price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy&#39;s own currency.
[**UpdateListingWordRule**](ListingsApi.md#UpdateListingWordRule) | **Patch** /v1/listing-word-rules/{id} | Change a word alert.
[**UpdateLiveDestination**](ListingsApi.md#UpdateLiveDestination) | **Patch** /v1/live/destinations/{id} | Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).
[**UpdateLiveSetting**](ListingsApi.md#UpdateLiveSetting) | **Put** /v1/live-settings | Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.
[**UpdateLiveStream**](ListingsApi.md#UpdateLiveStream) | **Patch** /v1/live-streams/{id} | Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).
[**UpdateLiveStreamDestination**](ListingsApi.md#UpdateLiveStreamDestination) | **Put** /v1/live-streams/{id}/destinations | Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.
[**UpdateLiveStreamLineup**](ListingsApi.md#UpdateLiveStreamLineup) | **Put** /v1/live-streams/{id}/lineup | Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. &#x60;fromVault&#x60; names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted &#x3D; every item keeps its source): when one sells the vault ships it, you never pack it.
[**UpdateLiveStreamPromote**](ListingsApi.md#UpdateLiveStreamPromote) | **Put** /v1/live-streams/{id}/promote | Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.
[**UpdateLiveStreamPromoteSetting**](ListingsApi.md#UpdateLiveStreamPromoteSetting) | **Put** /v1/live-streams/promote-settings | Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.
[**UpdatePassport**](ListingsApi.md#UpdatePassport) | **Patch** /v1/passports/{id} | Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).
[**UpdatePassportDraft**](ListingsApi.md#UpdatePassportDraft) | **Patch** /v1/passports/drafts/{id} | Move a draft to a step, pick its label template, add items or remove draft passports.
[**UpdatePricingSetting**](ListingsApi.md#UpdatePricingSetting) | **Put** /v1/pricing/settings | Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.
[**UpdateRentalOffer**](ListingsApi.md#UpdateRentalOffer) | **Put** /v1/rentals/offers/{platformListingId} | Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.
[**UpdateRentalSetting**](ListingsApi.md#UpdateRentalSetting) | **Put** /v1/rentals/settings | Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).
[**UpdateStoryAuto**](ListingsApi.md#UpdateStoryAuto) | **Put** /v1/stories/auto/{kind} | Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.
[**UpdateVariationGroup**](ListingsApi.md#UpdateVariationGroup) | **Patch** /v1/variation-groups/{id} | Retitle a group, rename its axis, or change a group&#39;s purchase rule (written into every member&#39;s description).



## CreateAiDetectionDispute

> CreateAiDetectionDisputeResponse CreateAiDetectionDispute(ctx, id).Execute()

Dispute an AI-image detection on your photo (sends it to Crossly review).

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateAiDetectionDispute(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateAiDetectionDispute``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateAiDetectionDispute`: CreateAiDetectionDisputeResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateAiDetectionDispute`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateAiDetectionDisputeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateAiDetectionDisputeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateEvent

> EventResponse CreateEvent(ctx).CreateEventRequest(createEventRequest).Execute()

Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createEventRequest := *openapiclient.NewCreateEventRequest("Kind_example", "Title_example", "StartsAt_example") // CreateEventRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateEvent(context.Background()).CreateEventRequest(createEventRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateEvent``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateEvent`: EventResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateEvent`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateEventRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createEventRequest** | **CreateEventRequest** |  | 

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateEventPublish

> EventResponse CreateEventPublish(ctx, id).Execute()

Publish an event: its page goes live, and with notifyFollowers your followers are told once.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateEventPublish(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateEventPublish``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateEventPublish`: EventResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateEventPublish`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateEventPublishRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListing

> CreateListingResponse CreateListing(ctx).CreateListingRequest(createListingRequest).Execute()

Create a listing and fan out crosspost jobs across platforms.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingRequest := *openapiclient.NewCreateListingRequest([]string{"Platforms_example"}, map[string]interface{}{"key": interface{}(123)}) // CreateListingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListing(context.Background()).CreateListingRequest(createListingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListing`: CreateListingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListing`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingRequest** | **CreateListingRequest** |  | 

### Return type

**CreateListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulk

> CreateListingBulkResponse CreateListingBulk(ctx).CreateListingBulkRequest(createListingBulkRequest).Execute()

Create up to 50 listings in one call, with a result per item.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkRequest := *openapiclient.NewCreateListingBulkRequest([]interface{}{nil}) // CreateListingBulkRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulk(context.Background()).CreateListingBulkRequest(createListingBulkRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulk``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulk`: CreateListingBulkResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulk`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkRequest** | **CreateListingBulkRequest** |  | 

### Return type

**CreateListingBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkAttachShow

> CreateListingBulkAttachShowResponse CreateListingBulkAttachShow(ctx).Execute()

Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateListingBulkAttachShow(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkAttachShow``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkAttachShow`: CreateListingBulkAttachShowResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkAttachShow`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkAttachShowRequest struct via the builder pattern


### Return type

**CreateListingBulkAttachShowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkAutomation

> CreateListingBulkAutomationResponse CreateListingBulkAutomation(ctx).Execute()

Run a one-click bulk automation (offers, share, relist, price drop) on a selection.



### Example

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
    resp, r, err := apiClient.ListingsApi.CreateListingBulkAutomation(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkAutomation``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkAutomation`: CreateListingBulkAutomationResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkAutomation`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkAutomationRequest struct via the builder pattern


### Return type

**CreateListingBulkAutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkAutomationPreview

> CreateAiExtractReceiptResponse CreateListingBulkAutomationPreview(ctx).Execute()

Preview a one-click bulk automation: which listings are eligible and why the others are skipped.



### Example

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
    resp, r, err := apiClient.ListingsApi.CreateListingBulkAutomationPreview(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkAutomationPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkAutomationPreview`: CreateAiExtractReceiptResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkAutomationPreview`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkAutomationPreviewRequest struct via the builder pattern


### Return type

**CreateAiExtractReceiptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkCheckStatus

> CreateListingBulkDeleteResponse CreateListingBulkCheckStatus(ctx).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()

Check listing status on platforms

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkDeleteRequest := *openapiclient.NewCreateListingBulkDeleteRequest([]string{"ListingIds_example"}) // CreateListingBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkCheckStatus(context.Background()).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkCheckStatus``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkCheckStatus`: CreateListingBulkDeleteResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkCheckStatus`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkCheckStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest** |  | 

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkCrosspost

> CreateListingBulkCrosspostResponse CreateListingBulkCrosspost(ctx).CreateListingBulkCrosspostRequest(createListingBulkCrosspostRequest).Execute()

Bulk crosspost (no delist phase)

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkCrosspostRequest := *openapiclient.NewCreateListingBulkCrosspostRequest([]string{"ListingIds_example"}) // CreateListingBulkCrosspostRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkCrosspost(context.Background()).CreateListingBulkCrosspostRequest(createListingBulkCrosspostRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkCrosspost``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkCrosspost`: CreateListingBulkCrosspostResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkCrosspost`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkCrosspostRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkCrosspostRequest** | **CreateListingBulkCrosspostRequest** |  | 

### Return type

**CreateListingBulkCrosspostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkCrosspostPreflight

> CreateListingBulkCrosspostPreflightResponse CreateListingBulkCrosspostPreflight(ctx).CreateListingBulkCrosspostPreflightRequest(createListingBulkCrosspostPreflightRequest).Execute()

Preflight a bulk crosspost: which marketplaces can take the selection

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkCrosspostPreflightRequest := *openapiclient.NewCreateListingBulkCrosspostPreflightRequest([]string{"ListingIds_example"}) // CreateListingBulkCrosspostPreflightRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkCrosspostPreflight(context.Background()).CreateListingBulkCrosspostPreflightRequest(createListingBulkCrosspostPreflightRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkCrosspostPreflight``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkCrosspostPreflight`: CreateListingBulkCrosspostPreflightResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkCrosspostPreflight`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkCrosspostPreflightRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkCrosspostPreflightRequest** | **CreateListingBulkCrosspostPreflightRequest** |  | 

### Return type

**CreateListingBulkCrosspostPreflightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkDelete

> CreateListingBulkDeleteResponse CreateListingBulkDelete(ctx).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()

Bulk archive + delist

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkDeleteRequest := *openapiclient.NewCreateListingBulkDeleteRequest([]string{"ListingIds_example"}) // CreateListingBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkDelete(context.Background()).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkDelete``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkDelete`: CreateListingBulkDeleteResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkDelete`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest** |  | 

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkDelist

> CreateListingBulkDeleteResponse CreateListingBulkDelist(ctx).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()

Bulk delist from platforms

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkDeleteRequest := *openapiclient.NewCreateListingBulkDeleteRequest([]string{"ListingIds_example"}) // CreateListingBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkDelist(context.Background()).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkDelist``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkDelist`: CreateListingBulkDeleteResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkDelist`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkDelistRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest** |  | 

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkDelistPreview

> CreateListingBulkDelistPreviewResponse CreateListingBulkDelistPreview(ctx).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()

Preview which marketplaces a delist would touch

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkDeleteRequest := *openapiclient.NewCreateListingBulkDeleteRequest([]string{"ListingIds_example"}) // CreateListingBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkDelistPreview(context.Background()).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkDelistPreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkDelistPreview`: CreateListingBulkDelistPreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkDelistPreview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkDelistPreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest** |  | 

### Return type

**CreateListingBulkDelistPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkDuplicate

> CreateListingBulkDuplicateResponse CreateListingBulkDuplicate(ctx).CreateListingBulkDuplicateRequest(createListingBulkDuplicateRequest).Execute()

One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkDuplicateRequest := *openapiclient.NewCreateListingBulkDuplicateRequest([]string{"Ids_example"}) // CreateListingBulkDuplicateRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkDuplicate(context.Background()).CreateListingBulkDuplicateRequest(createListingBulkDuplicateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkDuplicate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkDuplicate`: CreateListingBulkDuplicateResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkDuplicate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkDuplicateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDuplicateRequest** | **CreateListingBulkDuplicateRequest** |  | 

### Return type

**CreateListingBulkDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkHardDelete

> CreateListingBulkHardDeleteResponse CreateListingBulkHardDelete(ctx).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()

Permanently delete listings (live ones need allowLive)

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkDeleteRequest := *openapiclient.NewCreateListingBulkDeleteRequest([]string{"ListingIds_example"}) // CreateListingBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkHardDelete(context.Background()).CreateListingBulkDeleteRequest(createListingBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkHardDelete``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkHardDelete`: CreateListingBulkHardDeleteResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkHardDelete`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkHardDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest** |  | 

### Return type

**CreateListingBulkHardDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkRelist

> CreateListingBulkDeleteResponse CreateListingBulkRelist(ctx).CreateListingBulkRelistRequest(createListingBulkRelistRequest).Execute()

Bulk relist across platforms

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkRelistRequest := *openapiclient.NewCreateListingBulkRelistRequest([]string{"ListingIds_example"}) // CreateListingBulkRelistRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkRelist(context.Background()).CreateListingBulkRelistRequest(createListingBulkRelistRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkRelist``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkRelist`: CreateListingBulkDeleteResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkRelist`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkRelistRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkRelistRequest** | **CreateListingBulkRelistRequest** |  | 

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkUpdate

> CreateListingBulkUpdateResponse CreateListingBulkUpdate(ctx).CreateListingBulkUpdateRequest(createListingBulkUpdateRequest).Execute()

Bulk update listing fields

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkUpdateRequest := *openapiclient.NewCreateListingBulkUpdateRequest([]openapiclient.CreateListingBulkUpdateRequestRows{*openapiclient.NewCreateListingBulkUpdateRequestRows("Id_example", *openapiclient.NewCreateListingBulkUpdateRequestRowsFields())}) // CreateListingBulkUpdateRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkUpdate(context.Background()).CreateListingBulkUpdateRequest(createListingBulkUpdateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkUpdate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkUpdate`: CreateListingBulkUpdateResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkUpdate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkUpdateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkUpdateRequest** | **CreateListingBulkUpdateRequest** |  | 

### Return type

**CreateListingBulkUpdateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingBulkUpdatePreview

> CreateListingBulkUpdatePreviewResponse CreateListingBulkUpdatePreview(ctx).CreateListingBulkUpdatePreviewRequest(createListingBulkUpdatePreviewRequest).Execute()

Preview a bulk listing field update

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingBulkUpdatePreviewRequest := *openapiclient.NewCreateListingBulkUpdatePreviewRequest([]string{"ListingIds_example"}, *openapiclient.NewCreateListingBulkUpdatePreviewRequestUpdates()) // CreateListingBulkUpdatePreviewRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingBulkUpdatePreview(context.Background()).CreateListingBulkUpdatePreviewRequest(createListingBulkUpdatePreviewRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingBulkUpdatePreview``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingBulkUpdatePreview`: CreateListingBulkUpdatePreviewResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingBulkUpdatePreview`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingBulkUpdatePreviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkUpdatePreviewRequest** | **CreateListingBulkUpdatePreviewRequest** |  | 

### Return type

**CreateListingBulkUpdatePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingById

> CreateListingByIdResponse CreateListingById(ctx).CreateListingByIdRequest(createListingByIdRequest).Execute()

Fetch hydrated listings by ID

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingByIdRequest := *openapiclient.NewCreateListingByIdRequest([]string{"Ids_example"}) // CreateListingByIdRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingById(context.Background()).CreateListingByIdRequest(createListingByIdRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingById`: CreateListingByIdResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingById`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingByIdRequest** | **CreateListingByIdRequest** |  | 

### Return type

**CreateListingByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingChangeSetRevert

> CreateListingChangeSetRevertResponse CreateListingChangeSetRevert(ctx, id).Execute()

Undo a change set.



### Example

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
    resp, r, err := apiClient.ListingsApi.CreateListingChangeSetRevert(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingChangeSetRevert``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingChangeSetRevert`: CreateListingChangeSetRevertResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingChangeSetRevert`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingChangeSetRevertRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateListingChangeSetRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingCheckDuplicate

> CreateListingCheckDuplicateResponse CreateListingCheckDuplicate(ctx).CreateListingCheckDuplicateRequest(createListingCheckDuplicateRequest).Execute()

Check whether the seller already owns something matching this title/photo, and what to do about it.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingCheckDuplicateRequest := *openapiclient.NewCreateListingCheckDuplicateRequest() // CreateListingCheckDuplicateRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingCheckDuplicate(context.Background()).CreateListingCheckDuplicateRequest(createListingCheckDuplicateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingCheckDuplicate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingCheckDuplicate`: CreateListingCheckDuplicateResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingCheckDuplicate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingCheckDuplicateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCheckDuplicateRequest** | **CreateListingCheckDuplicateRequest** |  | 

### Return type

**CreateListingCheckDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingCombine

> CreateListingCombineResponse CreateListingCombine(ctx).CreateListingMergeRequest(createListingMergeRequest).Execute()

Combine duplicate listings into one: sums their stock, delists and archives the rest.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingMergeRequest := *openapiclient.NewCreateListingMergeRequest("KeepListingId_example", []string{"MergeListingIds_example"}) // CreateListingMergeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingCombine(context.Background()).CreateListingMergeRequest(createListingMergeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingCombine``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingCombine`: CreateListingCombineResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingCombine`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingCombineRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMergeRequest** | **CreateListingMergeRequest** |  | 

### Return type

**CreateListingCombineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingCsvExport

> string CreateListingCsvExport(ctx).Execute()

Export listings as CSV: the listings list query as `filter`, or `listingIds`, with `columns` [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateListingCsvExport(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingCsvExport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingCsvExport`: string
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingCsvExport`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingCsvExportRequest struct via the builder pattern


### Return type

**string**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/csv, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingCsvImportCommit

> CreateListingCsvImportCommitResponse CreateListingCsvImportCommit(ctx).CreateListingCsvImportCommitRequest(createListingCsvImportCommitRequest).Execute()

Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingCsvImportCommitRequest := *openapiclient.NewCreateListingCsvImportCommitRequest("Csv_example") // CreateListingCsvImportCommitRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingCsvImportCommit(context.Background()).CreateListingCsvImportCommitRequest(createListingCsvImportCommitRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingCsvImportCommit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingCsvImportCommit`: CreateListingCsvImportCommitResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingCsvImportCommit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingCsvImportCommitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCsvImportCommitRequest** | **CreateListingCsvImportCommitRequest** |  | 

### Return type

**CreateListingCsvImportCommitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingCsvImportValidate

> CreateListingCsvImportValidateResponse CreateListingCsvImportValidate(ctx).CreateListingCsvImportCommitRequest(createListingCsvImportCommitRequest).Execute()

Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingCsvImportCommitRequest := *openapiclient.NewCreateListingCsvImportCommitRequest("Csv_example") // CreateListingCsvImportCommitRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingCsvImportValidate(context.Background()).CreateListingCsvImportCommitRequest(createListingCsvImportCommitRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingCsvImportValidate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingCsvImportValidate`: CreateListingCsvImportValidateResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingCsvImportValidate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingCsvImportValidateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCsvImportCommitRequest** | **CreateListingCsvImportCommitRequest** |  | 

### Return type

**CreateListingCsvImportValidateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingDelistOutcomeRetry

> CreateListingDelistOutcomeRetryResponse CreateListingDelistOutcomeRetry(ctx, id).CreateListingDelistOutcomeRetryRequest(createListingDelistOutcomeRetryRequest).Execute()

Retry a sale's failed delist on one marketplace.



### Example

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
    createListingDelistOutcomeRetryRequest := *openapiclient.NewCreateListingDelistOutcomeRetryRequest("Platform_example") // CreateListingDelistOutcomeRetryRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingDelistOutcomeRetry(context.Background(), id).CreateListingDelistOutcomeRetryRequest(createListingDelistOutcomeRetryRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingDelistOutcomeRetry``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingDelistOutcomeRetry`: CreateListingDelistOutcomeRetryResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingDelistOutcomeRetry`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingDelistOutcomeRetryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingDelistOutcomeRetryRequest** | **CreateListingDelistOutcomeRetryRequest** |  | 

### Return type

**CreateListingDelistOutcomeRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingDiscrepancyResolve

> CreateListingDiscrepancyResolveResponse CreateListingDiscrepancyResolve(ctx, id, discrepancyId).CreateListingDiscrepancyResolveRequest(createListingDiscrepancyResolveRequest).Execute()

Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.

### Example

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
    discrepancyId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    createListingDiscrepancyResolveRequest := *openapiclient.NewCreateListingDiscrepancyResolveRequest("Action_example") // CreateListingDiscrepancyResolveRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingDiscrepancyResolve(context.Background(), id, discrepancyId).CreateListingDiscrepancyResolveRequest(createListingDiscrepancyResolveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingDiscrepancyResolve``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingDiscrepancyResolve`: CreateListingDiscrepancyResolveResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingDiscrepancyResolve`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**discrepancyId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingDiscrepancyResolveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **createListingDiscrepancyResolveRequest** | **CreateListingDiscrepancyResolveRequest** |  | 

### Return type

**CreateListingDiscrepancyResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingDuplicate

> CreateListingDuplicateResponse CreateListingDuplicate(ctx, id).CreateListingDuplicateRequest(createListingDuplicateRequest).Execute()

Copy a listing into 1-50 new drafts titled like the original (no \"[COPY]\" suffix; `duplicatedFromId` links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).

### Example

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
    createListingDuplicateRequest := *openapiclient.NewCreateListingDuplicateRequest() // CreateListingDuplicateRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingDuplicate(context.Background(), id).CreateListingDuplicateRequest(createListingDuplicateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingDuplicate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingDuplicate`: CreateListingDuplicateResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingDuplicate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingDuplicateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingDuplicateRequest** | **CreateListingDuplicateRequest** |  | 

### Return type

**CreateListingDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingImportByUrl

> CreateListingImportByUrlResponse CreateListingImportByUrl(ctx, id).CreateListingImportByUrlRequest(createListingImportByUrlRequest).Execute()

Attach a real platform listing to this listing by pasting its live URL.

### Example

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
    createListingImportByUrlRequest := *openapiclient.NewCreateListingImportByUrlRequest("Platform_example", "Url_example") // CreateListingImportByUrlRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingImportByUrl(context.Background(), id).CreateListingImportByUrlRequest(createListingImportByUrlRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingImportByUrl``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingImportByUrl`: CreateListingImportByUrlResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingImportByUrl`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingImportByUrlRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingImportByUrlRequest** | **CreateListingImportByUrlRequest** |  | 

### Return type

**CreateListingImportByUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingIssueDismiss

> CreateListingIssueDismissResponse CreateListingIssueDismiss(ctx, key).CreateListingIssueDismissRequest(createListingIssueDismissRequest).Execute()

Dismiss a listing issue for 7 or 30 days, or for good.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    key := "key_example" // string | The issue key (from GET /api/v1/listings/issues).
    createListingIssueDismissRequest := *openapiclient.NewCreateListingIssueDismissRequest(interface{}(123)) // CreateListingIssueDismissRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingIssueDismiss(context.Background(), key).CreateListingIssueDismissRequest(createListingIssueDismissRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingIssueDismiss``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingIssueDismiss`: CreateListingIssueDismissResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingIssueDismiss`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**key** | **string** | The issue key (from GET /api/v1/listings/issues). | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingIssueDismissRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingIssueDismissRequest** | **CreateListingIssueDismissRequest** |  | 

### Return type

**CreateListingIssueDismissResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingIssueFix

> CreateListingIssueFixResponse CreateListingIssueFix(ctx, key).Execute()

Run a listing issue's one-click fix.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    key := "key_example" // string | The issue key (from GET /api/v1/listings/issues).

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingIssueFix(context.Background(), key).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingIssueFix``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingIssueFix`: CreateListingIssueFixResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingIssueFix`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**key** | **string** | The issue key (from GET /api/v1/listings/issues). | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingIssueFixRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateListingIssueFixResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingMagicFill

> CreateListingMagicFillResponse CreateListingMagicFill(ctx, id).CreateListingMagicFillRequest(createListingMagicFillRequest).Execute()

Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.

### Example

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
    createListingMagicFillRequest := *openapiclient.NewCreateListingMagicFillRequest("Platform_example") // CreateListingMagicFillRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingMagicFill(context.Background(), id).CreateListingMagicFillRequest(createListingMagicFillRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingMagicFill``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingMagicFill`: CreateListingMagicFillResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingMagicFill`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingMagicFillRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingMagicFillRequest** | **CreateListingMagicFillRequest** |  | 

### Return type

**CreateListingMagicFillResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingMarketplaceFit

> CreateListingMarketplaceFitResponse CreateListingMarketplaceFit(ctx).CreateListingMarketplaceFitRequest(createListingMarketplaceFitRequest).Execute()

Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingMarketplaceFitRequest := *openapiclient.NewCreateListingMarketplaceFitRequest() // CreateListingMarketplaceFitRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingMarketplaceFit(context.Background()).CreateListingMarketplaceFitRequest(createListingMarketplaceFitRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingMarketplaceFit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingMarketplaceFit`: CreateListingMarketplaceFitResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingMarketplaceFit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingMarketplaceFitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMarketplaceFitRequest** | **CreateListingMarketplaceFitRequest** |  | 

### Return type

**CreateListingMarketplaceFitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingMerge

> CreateListingMergeResponse CreateListingMerge(ctx).CreateListingMergeRequest(createListingMergeRequest).Execute()

Merge the same item listed on different marketplaces into one listing; all stay live.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingMergeRequest := *openapiclient.NewCreateListingMergeRequest("KeepListingId_example", []string{"MergeListingIds_example"}) // CreateListingMergeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingMerge(context.Background()).CreateListingMergeRequest(createListingMergeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingMerge``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingMerge`: CreateListingMergeResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingMerge`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingMergeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMergeRequest** | **CreateListingMergeRequest** |  | 

### Return type

**CreateListingMergeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingPhotoCleanup

> CreateListingPhotoCleanupResponse CreateListingPhotoCleanup(ctx).CreateListingPhotoCleanupRequest(createListingPhotoCleanupRequest).Execute()

Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan's monthly photo edits (failed photos are free). Returns a jobId to poll.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingPhotoCleanupRequest := *openapiclient.NewCreateListingPhotoCleanupRequest([]string{"Ops_example"}) // CreateListingPhotoCleanupRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingPhotoCleanup(context.Background()).CreateListingPhotoCleanupRequest(createListingPhotoCleanupRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingPhotoCleanup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingPhotoCleanup`: CreateListingPhotoCleanupResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingPhotoCleanup`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingPhotoCleanupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingPhotoCleanupRequest** | **CreateListingPhotoCleanupRequest** |  | 

### Return type

**CreateListingPhotoCleanupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingPhotoVariantRevert

> CreateListingPhotoVariantRevertResponse CreateListingPhotoVariantRevert(ctx, variantId).Execute()

Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    variantId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingPhotoVariantRevert(context.Background(), variantId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingPhotoVariantRevert``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingPhotoVariantRevert`: CreateListingPhotoVariantRevertResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingPhotoVariantRevert`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**variantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingPhotoVariantRevertRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateListingPhotoVariantRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingProposal

> ListingProposalResponse CreateListingProposal(ctx).CreateListingProposalRequest(createListingProposalRequest).Execute()

Propose listing changes for review.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingProposalRequest := *openapiclient.NewCreateListingProposalRequest() // CreateListingProposalRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingProposal(context.Background()).CreateListingProposalRequest(createListingProposalRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingProposal``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingProposal`: ListingProposalResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingProposal`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingProposalRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingProposalRequest** | **CreateListingProposalRequest** |  | 

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingProposalApply

> CreateListingProposalApplyResponse CreateListingProposalApply(ctx, id).CreateListingProposalApplyRequest(createListingProposalApplyRequest).Execute()

Approve proposed changes.



### Example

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
    createListingProposalApplyRequest := *openapiclient.NewCreateListingProposalApplyRequest() // CreateListingProposalApplyRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingProposalApply(context.Background(), id).CreateListingProposalApplyRequest(createListingProposalApplyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingProposalApply``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingProposalApply`: CreateListingProposalApplyResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingProposalApply`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingProposalApplyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingProposalApplyRequest** | **CreateListingProposalApplyRequest** |  | 

### Return type

**CreateListingProposalApplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingProposalRegenerate

> ListingProposalResponse CreateListingProposalRegenerate(ctx, id).CreateListingProposalRegenerateRequest(createListingProposalRegenerateRequest).Execute()

Rewrite proposed changes with a new instruction.



### Example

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
    createListingProposalRegenerateRequest := *openapiclient.NewCreateListingProposalRegenerateRequest("Instructions_example") // CreateListingProposalRegenerateRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingProposalRegenerate(context.Background(), id).CreateListingProposalRegenerateRequest(createListingProposalRegenerateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingProposalRegenerate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingProposalRegenerate`: ListingProposalResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingProposalRegenerate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingProposalRegenerateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingProposalRegenerateRequest** | **CreateListingProposalRegenerateRequest** |  | 

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingProposalReject

> ListingProposalResponse CreateListingProposalReject(ctx, id).CreateInventoryCsvExportRequest(createInventoryCsvExportRequest).Execute()

Reject proposed changes.



### Example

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
    createInventoryCsvExportRequest := *openapiclient.NewCreateInventoryCsvExportRequest() // CreateInventoryCsvExportRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingProposalReject(context.Background(), id).CreateInventoryCsvExportRequest(createInventoryCsvExportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingProposalReject``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingProposalReject`: ListingProposalResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingProposalReject`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingProposalRejectRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createInventoryCsvExportRequest** | **CreateInventoryCsvExportRequest** |  | 

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingPublishTaskDiscard

> CreateListingPublishTaskDiscardResponse CreateListingPublishTaskDiscard(ctx, id).Execute()

Discard a failed publish task.



### Example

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
    resp, r, err := apiClient.ListingsApi.CreateListingPublishTaskDiscard(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingPublishTaskDiscard``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingPublishTaskDiscard`: CreateListingPublishTaskDiscardResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingPublishTaskDiscard`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingPublishTaskDiscardRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateListingPublishTaskDiscardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingPublishTaskRetry

> CreateListingPublishTaskRetryResponse CreateListingPublishTaskRetry(ctx).CreateListingPublishTaskRetryRequest(createListingPublishTaskRetryRequest).Execute()

Retry failed publish tasks.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingPublishTaskRetryRequest := *openapiclient.NewCreateListingPublishTaskRetryRequest([]string{"TaskIds_example"}) // CreateListingPublishTaskRetryRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingPublishTaskRetry(context.Background()).CreateListingPublishTaskRetryRequest(createListingPublishTaskRetryRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingPublishTaskRetry``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingPublishTaskRetry`: CreateListingPublishTaskRetryResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingPublishTaskRetry`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingPublishTaskRetryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingPublishTaskRetryRequest** | **CreateListingPublishTaskRetryRequest** |  | 

### Return type

**CreateListingPublishTaskRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingRevisionRestore

> CreateListingChangeSetRevertResponse CreateListingRevisionRestore(ctx, id, revisionId).Execute()

Restore a listing to an earlier version.



### Example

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
    revisionId := "revisionId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingRevisionRestore(context.Background(), id, revisionId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingRevisionRestore``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingRevisionRestore`: CreateListingChangeSetRevertResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingRevisionRestore`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**revisionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingRevisionRestoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**CreateListingChangeSetRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingSchedule

> CreateListingScheduleResponse CreateListingSchedule(ctx).CreateListingScheduleRequest(createListingScheduleRequest).Execute()

Schedule a publish, delist or relist of listings for a time, or on a drip over days.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingScheduleRequest := *openapiclient.NewCreateListingScheduleRequest([]string{"Ids_example"}, "Mode_example") // CreateListingScheduleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingSchedule(context.Background()).CreateListingScheduleRequest(createListingScheduleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingSchedule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingSchedule`: CreateListingScheduleResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingSchedule`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingScheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingScheduleRequest** | **CreateListingScheduleRequest** |  | 

### Return type

**CreateListingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingSearchParse

> CreateListingSearchParseResponse CreateListingSearchParse(ctx).CreateListingSearchParseRequest(createListingSearchParseRequest).Execute()

Turn a request in words (\"sold Nike over $50 this month\") into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in `dropped`.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingSearchParseRequest := *openapiclient.NewCreateListingSearchParseRequest("Q_example") // CreateListingSearchParseRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingSearchParse(context.Background()).CreateListingSearchParseRequest(createListingSearchParseRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingSearchParse``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingSearchParse`: CreateListingSearchParseResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingSearchParse`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingSearchParseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingSearchParseRequest** | **CreateListingSearchParseRequest** |  | 

### Return type

**CreateListingSearchParseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingTagBulk

> CreateListingTagBulkResponse CreateListingTagBulk(ctx).CreateListingTagBulkRequest(createListingTagBulkRequest).Execute()

Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). `dryRun` reports what would change.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingTagBulkRequest := *openapiclient.NewCreateListingTagBulkRequest([]string{"ListingIds_example"}) // CreateListingTagBulkRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingTagBulk(context.Background()).CreateListingTagBulkRequest(createListingTagBulkRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingTagBulk``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingTagBulk`: CreateListingTagBulkResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingTagBulk`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingTagBulkRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingTagBulkRequest** | **CreateListingTagBulkRequest** |  | 

### Return type

**CreateListingTagBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingTagRename

> CreateListingTagRenameResponse CreateListingTagRename(ctx).CreateListingTagRenameRequest(createListingTagRenameRequest).Execute()

Rename a tag on every listing; merges into `to` when it already exists.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createListingTagRenameRequest := *openapiclient.NewCreateListingTagRenameRequest("From_example", "To_example") // CreateListingTagRenameRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingTagRename(context.Background()).CreateListingTagRenameRequest(createListingTagRenameRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingTagRename``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingTagRename`: CreateListingTagRenameResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingTagRename`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingTagRenameRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingTagRenameRequest** | **CreateListingTagRenameRequest** |  | 

### Return type

**CreateListingTagRenameResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingUnschedule

> CreateListingUnscheduleResponse CreateListingUnschedule(ctx, id).CreateListingUnscheduleRequest(createListingUnscheduleRequest).Execute()

Take a listing off the scheduled queue.



### Example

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
    createListingUnscheduleRequest := *openapiclient.NewCreateListingUnscheduleRequest() // CreateListingUnscheduleRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateListingUnschedule(context.Background(), id).CreateListingUnscheduleRequest(createListingUnscheduleRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingUnschedule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingUnschedule`: CreateListingUnscheduleResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingUnschedule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingUnscheduleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createListingUnscheduleRequest** | **CreateListingUnscheduleRequest** |  | 

### Return type

**CreateListingUnscheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingWordCheck

> CreateListingWordCheckResponse CreateListingWordCheck(ctx).Execute()

Check a listing's words against the store's word alerts.



### Example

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
    resp, r, err := apiClient.ListingsApi.CreateListingWordCheck(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingWordCheck``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingWordCheck`: CreateListingWordCheckResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingWordCheck`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingWordCheckRequest struct via the builder pattern


### Return type

**CreateListingWordCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateListingWordRule

> CreateListingWordRuleResponse CreateListingWordRule(ctx).Execute()

Add a word alert to the store.



### Example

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
    resp, r, err := apiClient.ListingsApi.CreateListingWordRule(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateListingWordRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateListingWordRule`: CreateListingWordRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateListingWordRule`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateListingWordRuleRequest struct via the builder pattern


### Return type

**CreateListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveDestination

> LiveDestinationResponse CreateLiveDestination(ctx).CreateLiveDestinationRequest(createLiveDestinationRequest).Execute()

Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createLiveDestinationRequest := *openapiclient.NewCreateLiveDestinationRequest("Platform_example", "StreamKey_example") // CreateLiveDestinationRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateLiveDestination(context.Background()).CreateLiveDestinationRequest(createLiveDestinationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveDestination``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveDestination`: LiveDestinationResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveDestination`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveDestinationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveDestinationRequest** | **CreateLiveDestinationRequest** |  | 

### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveDestinationTest

> LiveDestinationResponse CreateLiveDestinationTest(ctx, id).Execute()

Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateLiveDestinationTest(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveDestinationTest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveDestinationTest`: LiveDestinationResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveDestinationTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveDestinationTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveStream

> LiveStreamResponse CreateLiveStream(ctx).CreateLiveStreamRequest(createLiveStreamRequest).Execute()

Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); `fromVault` names those that ship from your Crossly vault.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createLiveStreamRequest := *openapiclient.NewCreateLiveStreamRequest("Title_example", "ScheduledAt_example") // CreateLiveStreamRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateLiveStream(context.Background()).CreateLiveStreamRequest(createLiveStreamRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveStream``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveStream`: LiveStreamResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveStream`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveStreamRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveStreamRequest** | **CreateLiveStreamRequest** |  | 

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveStreamClip

> CreateLiveStreamClipResponse CreateLiveStreamClip(ctx, id).CreateLiveStreamClipRequest(createLiveStreamClipRequest).Execute()

Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.

### Example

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
    createLiveStreamClipRequest := *openapiclient.NewCreateLiveStreamClipRequest(interface{}(123), interface{}(123)) // CreateLiveStreamClipRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateLiveStreamClip(context.Background(), id).CreateLiveStreamClipRequest(createLiveStreamClipRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveStreamClip``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveStreamClip`: CreateLiveStreamClipResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveStreamClip`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveStreamClipRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createLiveStreamClipRequest** | **CreateLiveStreamClipRequest** |  | 

### Return type

**CreateLiveStreamClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveStreamConnection

> CreateLiveStreamConnectionResponse CreateLiveStreamConnection(ctx, id).Execute()

The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured=false (with a reason) when the deployment has no streaming provider.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateLiveStreamConnection(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveStreamConnection``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveStreamConnection`: CreateLiveStreamConnectionResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveStreamConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveStreamConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateLiveStreamConnectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveStreamConnectionRotate

> CreateLiveStreamConnectionResponse CreateLiveStreamConnectionRotate(ctx, id).Execute()

Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateLiveStreamConnectionRotate(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveStreamConnectionRotate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveStreamConnectionRotate`: CreateLiveStreamConnectionResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveStreamConnectionRotate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveStreamConnectionRotateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateLiveStreamConnectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveStreamEnd

> LiveStreamResponse CreateLiveStreamEnd(ctx, id).Execute()

End the show. Idempotent.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateLiveStreamEnd(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveStreamEnd``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveStreamEnd`: LiveStreamResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveStreamEnd`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveStreamEndRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveStreamNextLineup

> CreateLiveStreamNextLineupResponse CreateLiveStreamNextLineup(ctx).CreateLiveStreamNextLineupRequest(createLiveStreamNextLineupRequest).Execute()

Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createLiveStreamNextLineupRequest := *openapiclient.NewCreateLiveStreamNextLineupRequest("VaultItemId_example") // CreateLiveStreamNextLineupRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateLiveStreamNextLineup(context.Background()).CreateLiveStreamNextLineupRequest(createLiveStreamNextLineupRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveStreamNextLineup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveStreamNextLineup`: CreateLiveStreamNextLineupResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveStreamNextLineup`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveStreamNextLineupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveStreamNextLineupRequest** | **CreateLiveStreamNextLineupRequest** |  | 

### Return type

**CreateLiveStreamNextLineupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLiveStreamPinLaunch

> OkResponse CreateLiveStreamPinLaunch(ctx, id).Execute()

Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns `{ ok }`.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateLiveStreamPinLaunch(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveStreamPinLaunch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveStreamPinLaunch`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveStreamPinLaunch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveStreamPinLaunchRequest struct via the builder pattern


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


## CreateLiveStreamStart

> LiveStreamResponse CreateLiveStreamStart(ctx, id).Execute()

Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateLiveStreamStart(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateLiveStreamStart``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLiveStreamStart`: LiveStreamResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateLiveStreamStart`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateLiveStreamStartRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePassport

> PassportResponse CreatePassport(ctx).CreatePassportRequest(createPassportRequest).Execute()

Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createPassportRequest := *openapiclient.NewCreatePassportRequest() // CreatePassportRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreatePassport(context.Background()).CreatePassportRequest(createPassportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreatePassport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePassport`: PassportResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreatePassport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePassportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportRequest** | **CreatePassportRequest** |  | 

### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePassportDraft

> PassportDraftResponse CreatePassportDraft(ctx).CreatePassportDraftRequest(createPassportDraftRequest).Execute()

Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createPassportDraftRequest := *openapiclient.NewCreatePassportDraftRequest() // CreatePassportDraftRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreatePassportDraft(context.Background()).CreatePassportDraftRequest(createPassportDraftRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreatePassportDraft``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePassportDraft`: PassportDraftResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreatePassportDraft`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePassportDraftRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportDraftRequest** | **CreatePassportDraftRequest** |  | 

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePassportDraftActivate

> PassportDraftResponse CreatePassportDraftActivate(ctx, id).Execute()

Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreatePassportDraftActivate(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreatePassportDraftActivate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePassportDraftActivate`: PassportDraftResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreatePassportDraftActivate`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePassportDraftActivateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePassportDraftCaptureLink

> CreatePassportDraftCaptureLinkResponse CreatePassportDraftCaptureLink(ctx, id).Execute()

A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreatePassportDraftCaptureLink(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreatePassportDraftCaptureLink``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePassportDraftCaptureLink`: CreatePassportDraftCaptureLinkResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreatePassportDraftCaptureLink`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePassportDraftCaptureLinkRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreatePassportDraftCaptureLinkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePassportPrint

> CreatePassportPrintResponse CreatePassportPrint(ctx).CreatePassportPrintRequest(createPassportPrintRequest).Execute()

Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createPassportPrintRequest := *openapiclient.NewCreatePassportPrintRequest([]string{"PassportIds_example"}, "Template_example") // CreatePassportPrintRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreatePassportPrint(context.Background()).CreatePassportPrintRequest(createPassportPrintRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreatePassportPrint``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePassportPrint`: CreatePassportPrintResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreatePassportPrint`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreatePassportPrintRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportPrintRequest** | **CreatePassportPrintRequest** |  | 

### Return type

**CreatePassportPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePassportRevoke

> PassportResponse CreatePassportRevoke(ctx, id).Execute()

Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreatePassportRevoke(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreatePassportRevoke``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePassportRevoke`: PassportResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreatePassportRevoke`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePassportRevokeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreatePassportTag

> PassportResponse CreatePassportTag(ctx, id).CreatePassportTagRequest(createPassportTagRequest).Execute()

Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.

### Example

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
    createPassportTagRequest := *openapiclient.NewCreatePassportTagRequest("TagUid_example") // CreatePassportTagRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreatePassportTag(context.Background(), id).CreatePassportTagRequest(createPassportTagRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreatePassportTag``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreatePassportTag`: PassportResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreatePassportTag`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePassportTagRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createPassportTagRequest** | **CreatePassportTagRequest** |  | 

### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateRentalBulkRentable

> CreateRentalBulkRentableResponse CreateRentalBulkRentable(ctx).CreateRentalBulkRentableRequest(createRentalBulkRentableRequest).Execute()

Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createRentalBulkRentableRequest := *openapiclient.NewCreateRentalBulkRentableRequest([]string{"ListingIds_example"}) // CreateRentalBulkRentableRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateRentalBulkRentable(context.Background()).CreateRentalBulkRentableRequest(createRentalBulkRentableRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateRentalBulkRentable``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateRentalBulkRentable`: CreateRentalBulkRentableResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateRentalBulkRentable`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateRentalBulkRentableRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createRentalBulkRentableRequest** | **CreateRentalBulkRentableRequest** |  | 

### Return type

**CreateRentalBulkRentableResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateShopLimitRequest

> CreateShopLimitRequestResponse CreateShopLimitRequest(ctx).CreateShopLimitRequestRequest(createShopLimitRequestRequest).Execute()

Ask for a higher Crossly Shop selling limit.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createShopLimitRequestRequest := *openapiclient.NewCreateShopLimitRequestRequest("Reason_example") // CreateShopLimitRequestRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateShopLimitRequest(context.Background()).CreateShopLimitRequestRequest(createShopLimitRequestRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateShopLimitRequest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateShopLimitRequest`: CreateShopLimitRequestResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateShopLimitRequest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateShopLimitRequestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createShopLimitRequestRequest** | **CreateShopLimitRequestRequest** |  | 

### Return type

**CreateShopLimitRequestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateStory

> CreateStoryResponse CreateStory(ctx).CreateStoryRequest(createStoryRequest).Execute()

Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createStoryRequest := *openapiclient.NewCreateStoryRequest([]openapiclient.CreateStoryRequestSlides{*openapiclient.NewCreateStoryRequestSlides("MediaUrl_example")}) // CreateStoryRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateStory(context.Background()).CreateStoryRequest(createStoryRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateStory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateStory`: CreateStoryResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateStory`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateStoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoryRequest** | **CreateStoryRequest** |  | 

### Return type

**CreateStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateVariationGroup

> CreateVariationGroupResponse CreateVariationGroup(ctx).CreateVariationGroupRequest(createVariationGroupRequest).Execute()

Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\"buy any 3\").

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createVariationGroupRequest := *openapiclient.NewCreateVariationGroupRequest([]openapiclient.CreateVariationGroupRequestMembers{*openapiclient.NewCreateVariationGroupRequestMembers("ListingId_example")}) // CreateVariationGroupRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateVariationGroup(context.Background()).CreateVariationGroupRequest(createVariationGroupRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateVariationGroup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateVariationGroup`: CreateVariationGroupResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateVariationGroup`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateVariationGroupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupRequest** | **CreateVariationGroupRequest** |  | 

### Return type

**CreateVariationGroupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateVariationGroupGenerate

> CreateVariationGroupGenerateResponse CreateVariationGroupGenerate(ctx).CreateVariationGroupGenerateRequest(createVariationGroupGenerateRequest).Execute()

Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createVariationGroupGenerateRequest := *openapiclient.NewCreateVariationGroupGenerateRequest("SourceListingId_example", "AxisName_example", "SourceValue_example", []openapiclient.CreateVariationGroupGenerateRequestOptions{*openapiclient.NewCreateVariationGroupGenerateRequestOptions("Value_example")}) // CreateVariationGroupGenerateRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateVariationGroupGenerate(context.Background()).CreateVariationGroupGenerateRequest(createVariationGroupGenerateRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateVariationGroupGenerate``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateVariationGroupGenerate`: CreateVariationGroupGenerateResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateVariationGroupGenerate`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateVariationGroupGenerateRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupGenerateRequest** | **CreateVariationGroupGenerateRequest** |  | 

### Return type

**CreateVariationGroupGenerateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateVariationGroupGenerateMatrix

> CreateVariationGroupGenerateMatrixResponse CreateVariationGroupGenerateMatrix(ctx).CreateVariationGroupGenerateMatrixRequest(createVariationGroupGenerateMatrixRequest).Execute()

Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createVariationGroupGenerateMatrixRequest := *openapiclient.NewCreateVariationGroupGenerateMatrixRequest("SourceListingId_example", []openapiclient.CreateVariationGroupGenerateMatrixRequestAxes{*openapiclient.NewCreateVariationGroupGenerateMatrixRequestAxes("Name_example", []string{"Values_example"})}, map[string]interface{}{"key": interface{}(123)}, []openapiclient.CreateVariationGroupGenerateMatrixRequestCells{*openapiclient.NewCreateVariationGroupGenerateMatrixRequestCells(map[string]interface{}{"key": interface{}(123)})}) // CreateVariationGroupGenerateMatrixRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateVariationGroupGenerateMatrix(context.Background()).CreateVariationGroupGenerateMatrixRequest(createVariationGroupGenerateMatrixRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateVariationGroupGenerateMatrix``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateVariationGroupGenerateMatrix`: CreateVariationGroupGenerateMatrixResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateVariationGroupGenerateMatrix`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateVariationGroupGenerateMatrixRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupGenerateMatrixRequest** | **CreateVariationGroupGenerateMatrixRequest** |  | 

### Return type

**CreateVariationGroupGenerateMatrixResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateVariationGroupPublish

> CreateVariationGroupPublishResponse CreateVariationGroupPublish(ctx, id).CreateVariationGroupPublishRequest(createVariationGroupPublishRequest).Execute()

Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.

### Example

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
    createVariationGroupPublishRequest := *openapiclient.NewCreateVariationGroupPublishRequest([]string{"Platforms_example"}) // CreateVariationGroupPublishRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateVariationGroupPublish(context.Background(), id).CreateVariationGroupPublishRequest(createVariationGroupPublishRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateVariationGroupPublish``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateVariationGroupPublish`: CreateVariationGroupPublishResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateVariationGroupPublish`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateVariationGroupPublishRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createVariationGroupPublishRequest** | **CreateVariationGroupPublishRequest** |  | 

### Return type

**CreateVariationGroupPublishResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateVideoStudioFinalize

> CreateVideoStudioFinalizeResponse CreateVideoStudioFinalize(ctx).CreateVideoStudioFinalizeRequest(createVideoStudioFinalizeRequest).Execute()

Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing's video.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createVideoStudioFinalizeRequest := *openapiclient.NewCreateVideoStudioFinalizeRequest("ObjectKey_example") // CreateVideoStudioFinalizeRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.CreateVideoStudioFinalize(context.Background()).CreateVideoStudioFinalizeRequest(createVideoStudioFinalizeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateVideoStudioFinalize``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateVideoStudioFinalize`: CreateVideoStudioFinalizeResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateVideoStudioFinalize`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateVideoStudioFinalizeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVideoStudioFinalizeRequest** | **CreateVideoStudioFinalizeRequest** |  | 

### Return type

**CreateVideoStudioFinalizeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateVideoStudioUploadUrl

> CreateVideoStudioUploadUrlResponse CreateVideoStudioUploadUrl(ctx).Execute()

Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.

### Example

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
    resp, r, err := apiClient.ListingsApi.CreateVideoStudioUploadUrl(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.CreateVideoStudioUploadUrl``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateVideoStudioUploadUrl`: CreateVideoStudioUploadUrlResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.CreateVideoStudioUploadUrl`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateVideoStudioUploadUrlRequest struct via the builder pattern


### Return type

**CreateVideoStudioUploadUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteEvent

> DeleteEventResponse DeleteEvent(ctx, id).Execute()

Delete a draft, or cancel a published event (its page then says it was called off).

### Example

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
    resp, r, err := apiClient.ListingsApi.DeleteEvent(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteEvent``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteEvent`: DeleteEventResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteEvent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteEventRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteEventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteListing

> DeleteListingResponse DeleteListing(ctx, id).Platforms(platforms).PlatformListingIds(platformListingIds).Execute()

Delist a listing (optionally narrowed to specific platforms via ?platforms=).

### Example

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
    platforms := "platforms_example" // string | Comma-separated platform slugs to limit the delist fan-out. (optional)
    platformListingIds := "platformListingIds_example" // string | Comma-separated platform listing ids — end only those copies (e.g. one eBay site's copy). (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.DeleteListing(context.Background(), id).Platforms(platforms).PlatformListingIds(platformListingIds).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteListing`: DeleteListingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteListing`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **platforms** | **string** | Comma-separated platform slugs to limit the delist fan-out. | 
 **platformListingIds** | **string** | Comma-separated platform listing ids — end only those copies (e.g. one eBay site&#39;s copy). | 

### Return type

**DeleteListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteListingTag

> UpdatedResponse DeleteListingTag(ctx, tag).Execute()

Remove a tag (any case) from every listing.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    tag := "tag_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.DeleteListingTag(context.Background(), tag).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteListingTag``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteListingTag`: UpdatedResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteListingTag`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**tag** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteListingTagRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdatedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteListingWordRule

> DeleteListingWordRuleResponse DeleteListingWordRule(ctx, id).Execute()

Remove a word alert.



### Example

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
    resp, r, err := apiClient.ListingsApi.DeleteListingWordRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteListingWordRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteListingWordRule`: DeleteListingWordRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteListingWordRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteListingWordRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteLiveClip

> DeleteLiveClipResponse DeleteLiveClip(ctx, clipId).Execute()

Take a clip down.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    clipId := "clipId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.DeleteLiveClip(context.Background(), clipId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteLiveClip``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteLiveClip`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteLiveClip`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**clipId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLiveClipRequest struct via the builder pattern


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


## DeleteLiveDestination

> DeleteStoryResponse DeleteLiveDestination(ctx, id).Execute()

Remove a simulcast destination. Refused while a live show is sending to it.

### Example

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
    resp, r, err := apiClient.ListingsApi.DeleteLiveDestination(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteLiveDestination``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteLiveDestination`: DeleteStoryResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteLiveDestination`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLiveDestinationRequest struct via the builder pattern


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


## DeleteLiveStreamPinLaunch

> OkResponse DeleteLiveStreamPinLaunch(ctx, id).Execute()

Unpin the launch from your live show. Returns `{ ok }`.

### Example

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
    resp, r, err := apiClient.ListingsApi.DeleteLiveStreamPinLaunch(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteLiveStreamPinLaunch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteLiveStreamPinLaunch`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteLiveStreamPinLaunch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLiveStreamPinLaunchRequest struct via the builder pattern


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


## DeleteRentalOffer

> DeleteLiveClipResponse DeleteRentalOffer(ctx, platformListingId).Execute()

Stop offering a listing for rent (existing bookings stand).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platformListingId := "platformListingId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.DeleteRentalOffer(context.Background(), platformListingId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteRentalOffer``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteRentalOffer`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteRentalOffer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platformListingId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteRentalOfferRequest struct via the builder pattern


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


## DeleteStory

> DeleteStoryResponse DeleteStory(ctx, id).Execute()

Take one story slide down before it expires.

### Example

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
    resp, r, err := apiClient.ListingsApi.DeleteStory(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteStory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteStory`: DeleteStoryResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteStory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteStoryRequest struct via the builder pattern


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


## DeleteVariationGroup

> DeleteLiveClipResponse DeleteVariationGroup(ctx, id).Execute()

Dissolve a group. Its options stay as ordinary listings.

### Example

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
    resp, r, err := apiClient.ListingsApi.DeleteVariationGroup(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.DeleteVariationGroup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteVariationGroup`: DeleteLiveClipResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.DeleteVariationGroup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteVariationGroupRequest struct via the builder pattern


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


## GetEvent

> EventResponse GetEvent(ctx, id).Execute()

One of your events.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetEvent(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetEvent``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetEvent`: EventResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetEvent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetEventRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetEventAnalytic

> GetEventAnalyticResponse GetEventAnalytic(ctx, id).Execute()

Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).

### Example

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
    resp, r, err := apiClient.ListingsApi.GetEventAnalytic(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetEventAnalytic``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetEventAnalytic`: GetEventAnalyticResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetEventAnalytic`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetEventAnalyticRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetEventAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListing

> GetListingResponse GetListing(ctx, id).Execute()

Get one listing with its platform rows.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetListing(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListing`: GetListingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListing`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingChangeSet

> GetListingChangeSetResponse GetListingChangeSet(ctx, id).Execute()

Get a change set with its revisions.



### Example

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
    resp, r, err := apiClient.ListingsApi.GetListingChangeSet(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingChangeSet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingChangeSet`: GetListingChangeSetResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingChangeSet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingChangeSetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetListingChangeSetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingCsvColumn

> GetListingCsvColumnResponse GetListingCsvColumn(ctx).Execute()

The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetListingCsvColumn(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingCsvColumn``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingCsvColumn`: GetListingCsvColumnResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingCsvColumn`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingCsvColumnRequest struct via the builder pattern


### Return type

**GetListingCsvColumnResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingDefault

> GetListingDefaultResponse GetListingDefault(ctx).Execute()

Get the store's listing defaults.



### Example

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
    resp, r, err := apiClient.ListingsApi.GetListingDefault(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingDefault``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingDefault`: GetListingDefaultResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingDefault`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingDefaultRequest struct via the builder pattern


### Return type

**GetListingDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingFacet

> GetListingFacetResponse GetListingFacet(ctx).Execute()

Distinct brands + categories across listings + inventory.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetListingFacet(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingFacet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingFacet`: GetListingFacetResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingFacet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingFacetRequest struct via the builder pattern


### Return type

**GetListingFacetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingPhotoCleanup

> GetListingPhotoCleanupResponse GetListingPhotoCleanup(ctx, jobId).Execute()

A photo cleanup's progress and every photo it replaced (sourceUrl → url, with the variant id to revert).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    jobId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetListingPhotoCleanup(context.Background(), jobId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingPhotoCleanup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingPhotoCleanup`: GetListingPhotoCleanupResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingPhotoCleanup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**jobId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingPhotoCleanupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetListingPhotoCleanupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingProposal

> ListingProposalResponse GetListingProposal(ctx, id).Execute()

Get a proposal with its items.



### Example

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
    resp, r, err := apiClient.ListingsApi.GetListingProposal(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingProposal``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingProposal`: ListingProposalResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingProposal`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingProposalRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingReadiness

> GetListingReadinessResponse GetListingReadiness(ctx, id).Platforms(platforms).Execute()

Check whether a listing has everything each marketplace requires before publishing.

### Example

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
    platforms := "platforms_example" // string | Comma-separated platform ids. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetListingReadiness(context.Background(), id).Platforms(platforms).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingReadiness``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingReadiness`: GetListingReadinessResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingReadiness`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingReadinessRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **platforms** | **string** | Comma-separated platform ids. | 

### Return type

**GetListingReadinessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingSkuExist

> GetListingSkuExistResponse GetListingSkuExist(ctx).Sku(sku).Execute()

Check whether a SKU is already used by one of this user's items.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    sku := "sku_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetListingSkuExist(context.Background()).Sku(sku).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingSkuExist``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingSkuExist`: GetListingSkuExistResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingSkuExist`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetListingSkuExistRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sku** | **string** |  | 

### Return type

**GetListingSkuExistResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetListingWordRule

> GetListingWordRuleResponse GetListingWordRule(ctx).Execute()

List the store's word alerts.



### Example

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
    resp, r, err := apiClient.ListingsApi.GetListingWordRule(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetListingWordRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetListingWordRule`: GetListingWordRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetListingWordRule`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetListingWordRuleRequest struct via the builder pattern


### Return type

**GetListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLiveDestination

> GetLiveDestinationResponse GetLiveDestination(ctx).Execute()

The store's simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported=false when this deployment's video provider cannot re-broadcast.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetLiveDestination(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetLiveDestination``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLiveDestination`: GetLiveDestinationResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetLiveDestination`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetLiveDestinationRequest struct via the builder pattern


### Return type

**GetLiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLiveSetting

> GetLiveSettingResponse GetLiveSetting(ctx).Execute()

The store's live-show defaults: the control room's preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool's starting entry rule (follow | comment + keyword | tip) and winner count.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetLiveSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetLiveSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLiveSetting`: GetLiveSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetLiveSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetLiveSettingRequest struct via the builder pattern


### Return type

**GetLiveSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLiveShowUpcoming

> GetLiveShowUpcomingResponse GetLiveShowUpcoming(ctx).Include(include).Execute()

Your shows that can still take listings (scheduled or live), soonest first. include=whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    include := "include_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetLiveShowUpcoming(context.Background()).Include(include).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetLiveShowUpcoming``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLiveShowUpcoming`: GetLiveShowUpcomingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetLiveShowUpcoming`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetLiveShowUpcomingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **include** | **string** |  | 

### Return type

**GetLiveShowUpcomingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLiveStreamAnalytic

> GetLiveStreamAnalyticResponse GetLiveStreamAnalytic(ctx, id).Execute()

A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetLiveStreamAnalytic(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetLiveStreamAnalytic``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLiveStreamAnalytic`: GetLiveStreamAnalyticResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetLiveStreamAnalytic`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLiveStreamAnalyticRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetLiveStreamAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLiveStreamDestination

> GetLiveStreamDestinationResponse GetLiveStreamDestination(ctx, id).Execute()

Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly's chat and checkout.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetLiveStreamDestination(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetLiveStreamDestination``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLiveStreamDestination`: GetLiveStreamDestinationResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetLiveStreamDestination`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLiveStreamDestinationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetLiveStreamDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLiveStreamPromote

> GetLiveStreamPromoteResponse GetLiveStreamPromote(ctx, id).Execute()

A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).

### Example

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
    resp, r, err := apiClient.ListingsApi.GetLiveStreamPromote(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetLiveStreamPromote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLiveStreamPromote`: GetLiveStreamPromoteResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetLiveStreamPromote`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLiveStreamPromoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetLiveStreamPromoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLiveStreamPromoteSetting

> GetLiveStreamPromoteSettingResponse GetLiveStreamPromoteSetting(ctx).Execute()

Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).

### Example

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
    resp, r, err := apiClient.ListingsApi.GetLiveStreamPromoteSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetLiveStreamPromoteSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLiveStreamPromoteSetting`: GetLiveStreamPromoteSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetLiveStreamPromoteSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetLiveStreamPromoteSettingRequest struct via the builder pattern


### Return type

**GetLiveStreamPromoteSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLiveStreamRecap

> GetLiveStreamRecapResponse GetLiveStreamRecap(ctx, id).Execute()

The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetLiveStreamRecap(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetLiveStreamRecap``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLiveStreamRecap`: GetLiveStreamRecapResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetLiveStreamRecap`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLiveStreamRecapRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetLiveStreamRecapResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPassport

> GetPassportResponse GetPassport(ctx, id).Execute()

One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetPassport(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetPassport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPassport`: GetPassportResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetPassport`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPassportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetPassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPassportDraft

> PassportDraftResponse GetPassportDraft(ctx, id).Execute()

A passport draft and its passports (photos, serial, tag and label state of each).

### Example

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
    resp, r, err := apiClient.ListingsApi.GetPassportDraft(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetPassportDraft``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPassportDraft`: PassportDraftResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetPassportDraft`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPassportDraftRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPassportPrint

> GetPassportPrintResponse GetPassportPrint(ctx, jobId).Execute()

Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    jobId := "jobId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetPassportPrint(context.Background(), jobId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetPassportPrint``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPassportPrint`: GetPassportPrintResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetPassportPrint`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**jobId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPassportPrintRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetPassportPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPricingSetting

> GetPricingSettingResponse GetPricingSetting(ctx).Execute()

Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetPricingSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetPricingSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPricingSetting`: GetPricingSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetPricingSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetPricingSettingRequest struct via the builder pattern


### Return type

**GetPricingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPricingSoldComp

> GetPricingSoldCompResponse GetPricingSoldComp(ctx).MarketSkuId(marketSkuId).Condition(condition).ListingId(listingId).Execute()

What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    marketSkuId := "marketSkuId_example" // string |  (optional)
    condition := "condition_example" // string |  (optional)
    listingId := "listingId_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetPricingSoldComp(context.Background()).MarketSkuId(marketSkuId).Condition(condition).ListingId(listingId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetPricingSoldComp``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPricingSoldComp`: GetPricingSoldCompResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetPricingSoldComp`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetPricingSoldCompRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketSkuId** | **string** |  | 
 **condition** | **string** |  | 
 **listingId** | **string** |  | 

### Return type

**GetPricingSoldCompResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetRentalPolicy

> GetRentalPolicyResponse GetRentalPolicy(ctx).ListingId(listingId).Execute()

The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    listingId := "listingId_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetRentalPolicy(context.Background()).ListingId(listingId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetRentalPolicy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRentalPolicy`: GetRentalPolicyResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetRentalPolicy`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetRentalPolicyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listingId** | **string** |  | 

### Return type

**GetRentalPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetRentalSetting

> GetRentalSettingResponse GetRentalSetting(ctx).Execute()

The store’s rental defaults (every item inherits them) and its payout timing.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetRentalSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetRentalSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRentalSetting`: GetRentalSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetRentalSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetRentalSettingRequest struct via the builder pattern


### Return type

**GetRentalSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetShopLimit

> GetShopLimitResponse GetShopLimit(ctx).Execute()

Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.



### Example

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
    resp, r, err := apiClient.ListingsApi.GetShopLimit(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetShopLimit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetShopLimit`: GetShopLimitResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetShopLimit`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetShopLimitRequest struct via the builder pattern


### Return type

**GetShopLimitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStockxCatalog

> GetStockxCatalogResponse GetStockxCatalog(ctx).Q(q).Page(page).PageSize(pageSize).Execute()

Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    q := "q_example" // string | 
    page := int32(56) // int32 |  (optional)
    pageSize := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetStockxCatalog(context.Background()).Q(q).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetStockxCatalog``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStockxCatalog`: GetStockxCatalogResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetStockxCatalog`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetStockxCatalogRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **page** | **int32** |  | 
 **pageSize** | **int32** |  | 

### Return type

**GetStockxCatalogResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStockxCatalogVariantMarketData

> GetStockxCatalogVariantMarketDataResponse GetStockxCatalogVariantMarketData(ctx, productId, variantId).Currency(currency).Execute()

Lowest ask, highest bid and suggested prices for one StockX size.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    productId := "productId_example" // string | 
    variantId := "variantId_example" // string | 
    currency := "currency_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.GetStockxCatalogVariantMarketData(context.Background(), productId, variantId).Currency(currency).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetStockxCatalogVariantMarketData``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStockxCatalogVariantMarketData`: GetStockxCatalogVariantMarketDataResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetStockxCatalogVariantMarketData`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**productId** | **string** |  | 
**variantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetStockxCatalogVariantMarketDataRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **currency** | **string** |  | 

### Return type

**GetStockxCatalogVariantMarketDataResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetStoryAnalytic

> GetStoryAnalyticResponse GetStoryAnalytic(ctx, id).Execute()

One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.

### Example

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
    resp, r, err := apiClient.ListingsApi.GetStoryAnalytic(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.GetStoryAnalytic``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetStoryAnalytic`: GetStoryAnalyticResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.GetStoryAnalytic`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetStoryAnalyticRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetStoryAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCalendar

> ListCalendarResponse ListCalendar(ctx).From(from).To(to).Kinds(kinds).Execute()

Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    from := "from_example" // string | Start: YYYY-MM-DD or an ISO 8601 date-time. (optional)
    to := "to_example" // string | End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time. (optional)
    kinds := "kinds_example" // string | Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end. Default: every kind. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListCalendar(context.Background()).From(from).To(to).Kinds(kinds).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListCalendar``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCalendar`: ListCalendarResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListCalendar`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListCalendarRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string** | Start: YYYY-MM-DD or an ISO 8601 date-time. | 
 **to** | **string** | End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time. | 
 **kinds** | **string** | Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end. Default: every kind. | 

### Return type

**ListCalendarResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListEventAttendees

> ListEventAttendeesResponse ListEventAttendees(ctx, id).Execute()

Who RSVPd: display name, avatar, going or interested, and when. No contact details.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListEventAttendees(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListEventAttendees``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListEventAttendees`: ListEventAttendeesResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListEventAttendees`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListEventAttendeesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListEventAttendeesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListEvents

> ListEventsResponse ListEvents(ctx).Execute()

Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListEvents(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListEvents``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListEvents`: ListEventsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListEvents`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListEventsRequest struct via the builder pattern


### Return type

**ListEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingAiDetections

> ListListingAiDetectionsResponse ListListingAiDetections(ctx, id).Execute()

Crossly's AI-image detections for a listing's photos.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListListingAiDetections(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingAiDetections``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingAiDetections`: ListListingAiDetectionsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingAiDetections`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListListingAiDetectionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListListingAiDetectionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingChangeSets

> ListListingChangeSetsResponse ListListingChangeSets(ctx).Limit(limit).Before(before).Source(source).Execute()

List change sets (edits that can be undone).



### Example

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
    before := "before_example" // string |  (optional)
    source := "source_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingChangeSets(context.Background()).Limit(limit).Before(before).Source(source).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingChangeSets``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingChangeSets`: ListListingChangeSetsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingChangeSets`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingChangeSetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **float32** |  | 
 **before** | **string** |  | 
 **source** | **string** |  | 

### Return type

**ListListingChangeSetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingDelistOutcomes

> ListListingDelistOutcomesResponse ListListingDelistOutcomes(ctx).From(from).Status(status).ListingId(listingId).Page(page).Limit(limit).Execute()

List delist outcomes: per sale, what happened on every other marketplace.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    from := "from_example" // string | Only sales from this time on (ISO date or date-time). (optional)
    status := "status_example" // string |  (optional)
    listingId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only this listing's sales. (optional)
    page := int32(56) // int32 |  (optional)
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingDelistOutcomes(context.Background()).From(from).Status(status).ListingId(listingId).Page(page).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingDelistOutcomes``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingDelistOutcomes`: ListListingDelistOutcomesResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingDelistOutcomes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingDelistOutcomesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string** | Only sales from this time on (ISO date or date-time). | 
 **status** | **string** |  | 
 **listingId** | **string** | Only this listing&#39;s sales. | 
 **page** | **int32** |  | 
 **limit** | **int32** |  | 

### Return type

**ListListingDelistOutcomesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingDiscrepancies

> ListListingDiscrepanciesResponse ListListingDiscrepancies(ctx, id).Execute()

List detected marketplace-drift discrepancies for a listing.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListListingDiscrepancies(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingDiscrepancies``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingDiscrepancies`: ListListingDiscrepanciesResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingDiscrepancies`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListListingDiscrepanciesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListListingDiscrepanciesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingIds

> ListListingIdsResponse ListListingIds(ctx).Execute()

Filter listings → return matching id list (no pagination).

### Example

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
    resp, r, err := apiClient.ListingsApi.ListListingIds(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingIds``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingIds`: ListListingIdsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingIds`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListListingIdsRequest struct via the builder pattern


### Return type

**ListListingIdsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingIssues

> ListListingIssuesResponse ListListingIssues(ctx).Type_(type_).ListingId(listingId).Page(page).Limit(limit).Execute()

List listing issues: what needs attention across the inventory, each with a one-click fix.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    type_ := "type__example" // string |  (optional)
    listingId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only this listing's issues. (optional)
    page := int32(56) // int32 |  (optional)
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingIssues(context.Background()).Type_(type_).ListingId(listingId).Page(page).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingIssues``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingIssues`: ListListingIssuesResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingIssues`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingIssuesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type_** | **string** |  | 
 **listingId** | **string** | Only this listing&#39;s issues. | 
 **page** | **int32** |  | 
 **limit** | **int32** |  | 

### Return type

**ListListingIssuesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingProposals

> ListListingProposalsResponse ListListingProposals(ctx).Status(status).Source(source).Limit(limit).Before(before).Execute()

List proposed listing changes.



### Example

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
    source := "source_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)
    before := "before_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingProposals(context.Background()).Status(status).Source(source).Limit(limit).Before(before).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingProposals``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingProposals`: ListListingProposalsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingProposals`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingProposalsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** |  | 
 **source** | **string** |  | 
 **limit** | **float32** |  | 
 **before** | **string** |  | 

### Return type

**ListListingProposalsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingPublishTasks

> ListListingPublishTasksResponse ListListingPublishTasks(ctx).State(state).Limit(limit).Cursor(cursor).Platform(platform).ListingId(listingId).Execute()

List publish tasks (the Publishing queue).



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    state := "state_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)
    cursor := "cursor_example" // string |  (optional)
    platform := "platform_example" // string |  (optional)
    listingId := "listingId_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingPublishTasks(context.Background()).State(state).Limit(limit).Cursor(cursor).Platform(platform).ListingId(listingId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingPublishTasks``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingPublishTasks`: ListListingPublishTasksResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingPublishTasks`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingPublishTasksRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **state** | **string** |  | 
 **limit** | **float32** |  | 
 **cursor** | **string** |  | 
 **platform** | **string** |  | 
 **listingId** | **string** |  | 

### Return type

**ListListingPublishTasksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingRevisions

> ListListingRevisionsResponse ListListingRevisions(ctx, id).Limit(limit).Before(before).Execute()

List a listing's revisions.



### Example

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
    limit := float32(8.14) // float32 |  (optional)
    before := "before_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingRevisions(context.Background(), id).Limit(limit).Before(before).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingRevisions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingRevisions`: ListListingRevisionsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingRevisions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListListingRevisionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **float32** |  | 
 **before** | **string** |  | 

### Return type

**ListListingRevisionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingScheduled

> ListListingScheduledResponse ListListingScheduled(ctx).From(from).To(to).Verb(verb).Execute()

List the scheduled queue: every publish, delist and relist booked in a window, soonest first.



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
    from := time.Now() // time.Time |  (optional)
    to := time.Now() // time.Time |  (optional)
    verb := "verb_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingScheduled(context.Background()).From(from).To(to).Verb(verb).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingScheduled``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingScheduled`: ListListingScheduledResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingScheduled`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingScheduledRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **time.Time** |  | 
 **to** | **time.Time** |  | 
 **verb** | **string** |  | 

### Return type

**ListListingScheduledResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingTagSuggest

> ListListingTagSuggestResponse ListListingTagSuggest(ctx).ListingId(listingId).Execute()

Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); `known` = you already use the tag.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    listingId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingTagSuggest(context.Background()).ListingId(listingId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingTagSuggest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingTagSuggest`: ListListingTagSuggestResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingTagSuggest`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingTagSuggestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listingId** | **string** |  | 

### Return type

**ListListingTagSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListingTags

> ListListingTagsResponse ListListingTags(ctx).Q(q).Limit(limit).Execute()

Your listing tags with how many listings carry each, most used first (case-insensitive; `q` filters).

### Example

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
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListingTags(context.Background()).Q(q).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListingTags``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListingTags`: ListListingTagsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListingTags`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingTagsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **limit** | **int32** |  | 

### Return type

**ListListingTagsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListListings

> ListListingsResponse ListListings(ctx).Page(page).Limit(limit).Platform(platform).Status(status).Sku(sku).UpdatedSince(updatedSince).Kind(kind).Tag(tag).StillLive(stillLive).Assignee(assignee).SortBy(sortBy).SortOrder(sortOrder).ListedDaysMin(listedDaysMin).ListedDaysMax(listedDaysMax).NoPriceChangeDays(noPriceChangeDays).EngagementMin(engagementMin).Execute()

List active platform listings.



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
    page := int32(56) // int32 |  (optional) (default to 1)
    limit := int32(56) // int32 |  (optional) (default to 25)
    platform := "platform_example" // string |  (optional)
    status := "status_example" // string |  (optional)
    sku := "sku_example" // string | Exact SKU match: look up the row a supplier product maps to. (optional)
    updatedSince := time.Now() // time.Time | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. (optional)
    kind := "kind_example" // string | Physical goods or Web3 assets (NFT listings). Omit for both. (optional)
    tag := []string{"Inner_example"} // []string | Only listings carrying ANY of these tags (case-insensitive): repeat `tag` or comma-separate. (optional)
    stillLive := true // bool | Only listings still active on at least one marketplace. With status=sold: sold items still buyable somewhere (a delist failed, is pending or never ran). (optional)
    assignee := "assignee_example" // string | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id. (optional)
    sortBy := "sortBy_example" // string | Order (default created_at). health = quality score (asc = worst first); days_listed = days since first listed (desc = stalest first); last_price_change = when the price last changed (asc = longest unchanged); likes / watchers / views = current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first). (optional)
    sortOrder := "sortOrder_example" // string | Default desc. (optional)
    listedDaysMin := int32(56) // int32 | Listed at least this many days. (optional)
    listedDaysMax := int32(56) // int32 | Listed at most this many days. (optional)
    noPriceChangeDays := int32(56) // int32 | The price has not changed for at least this many days. (optional)
    engagementMin := int32(56) // int32 | At least this many likes + watchers across the listing's marketplaces. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListListings(context.Background()).Page(page).Limit(limit).Platform(platform).Status(status).Sku(sku).UpdatedSince(updatedSince).Kind(kind).Tag(tag).StillLive(stillLive).Assignee(assignee).SortBy(sortBy).SortOrder(sortOrder).ListedDaysMin(listedDaysMin).ListedDaysMax(listedDaysMax).NoPriceChangeDays(noPriceChangeDays).EngagementMin(engagementMin).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListListings``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListListings`: ListListingsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListListings`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListListingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int32** |  | [default to 1]
 **limit** | **int32** |  | [default to 25]
 **platform** | **string** |  | 
 **status** | **string** |  | 
 **sku** | **string** | Exact SKU match: look up the row a supplier product maps to. | 
 **updatedSince** | **time.Time** | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. | 
 **kind** | **string** | Physical goods or Web3 assets (NFT listings). Omit for both. | 
 **tag** | **[]string** | Only listings carrying ANY of these tags (case-insensitive): repeat &#x60;tag&#x60; or comma-separate. | 
 **stillLive** | **bool** | Only listings still active on at least one marketplace. With status&#x3D;sold: sold items still buyable somewhere (a delist failed, is pending or never ran). | 
 **assignee** | **string** | Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | 
 **sortBy** | **string** | Order (default created_at). health &#x3D; quality score (asc &#x3D; worst first); days_listed &#x3D; days since first listed (desc &#x3D; stalest first); last_price_change &#x3D; when the price last changed (asc &#x3D; longest unchanged); likes / watchers / views &#x3D; current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first). | 
 **sortOrder** | **string** | Default desc. | 
 **listedDaysMin** | **int32** | Listed at least this many days. | 
 **listedDaysMax** | **int32** | Listed at most this many days. | 
 **noPriceChangeDays** | **int32** | The price has not changed for at least this many days. | 
 **engagementMin** | **int32** | At least this many likes + watchers across the listing&#39;s marketplaces. | 

### Return type

**ListListingsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLiveStreamClips

> ListLiveStreamClipsResponse ListLiveStreamClips(ctx, id).Execute()

The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListLiveStreamClips(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListLiveStreamClips``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLiveStreamClips`: ListLiveStreamClipsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListLiveStreamClips`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListLiveStreamClipsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListLiveStreamClipsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLiveStreams

> ListLiveStreamsResponse ListLiveStreams(ctx).Execute()

Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListLiveStreams(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListLiveStreams``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLiveStreams`: ListLiveStreamsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListLiveStreams`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListLiveStreamsRequest struct via the builder pattern


### Return type

**ListLiveStreamsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListPassportEvents

> ListPassportEventsResponse ListPassportEvents(ctx, id).Execute()

A passport’s event history, newest first (never a buyer or a price).

### Example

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
    resp, r, err := apiClient.ListingsApi.ListPassportEvents(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListPassportEvents``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListPassportEvents`: ListPassportEventsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListPassportEvents`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPassportEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListPassportEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListPassportPrintTargets

> ListPassportPrintTargetsResponse ListPassportPrintTargets(ctx).Execute()

Your printer agents (online, printers, default) and the passport label templates each can print.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListPassportPrintTargets(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListPassportPrintTargets``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListPassportPrintTargets`: ListPassportPrintTargetsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListPassportPrintTargets`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListPassportPrintTargetsRequest struct via the builder pattern


### Return type

**ListPassportPrintTargetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListPassports

> ListPassportsResponse ListPassports(ctx).Q(q).Status(status).Custody(custody).Tag(tag).Printed(printed).ItemId(itemId).PlatformListingId(platformListingId).Cursor(cursor).Limit(limit).Execute()

Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.

### Example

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
    custody := "custody_example" // string |  (optional)
    tag := "tag_example" // string |  (optional)
    printed := "printed_example" // string |  (optional)
    itemId := "itemId_example" // string |  (optional)
    platformListingId := "platformListingId_example" // string |  (optional)
    cursor := "cursor_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListPassports(context.Background()).Q(q).Status(status).Custody(custody).Tag(tag).Printed(printed).ItemId(itemId).PlatformListingId(platformListingId).Cursor(cursor).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListPassports``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListPassports`: ListPassportsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListPassports`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListPassportsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **status** | **string** |  | 
 **custody** | **string** |  | 
 **tag** | **string** |  | 
 **printed** | **string** |  | 
 **itemId** | **string** |  | 
 **platformListingId** | **string** |  | 
 **cursor** | **string** |  | 
 **limit** | **float32** |  | 

### Return type

**ListPassportsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListRentalOffers

> ListRentalOffersResponse ListRentalOffers(ctx).Execute()

What you offer for rent. Each offer carries `policy`: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with `returnPolicyOverride` when the offer writes its own return text.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListRentalOffers(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListRentalOffers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListRentalOffers`: ListRentalOffersResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListRentalOffers`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListRentalOffersRequest struct via the builder pattern


### Return type

**ListRentalOffersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStockxCatalogVariants

> ListStockxCatalogVariantsResponse ListStockxCatalogVariants(ctx, productId).Execute()

List the sizes (variants) of a StockX catalog product.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    productId := "productId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.ListStockxCatalogVariants(context.Background(), productId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListStockxCatalogVariants``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStockxCatalogVariants`: ListStockxCatalogVariantsResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListStockxCatalogVariants`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**productId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListStockxCatalogVariantsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListStockxCatalogVariantsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStories

> ListStoriesResponse ListStories(ctx).Execute()

Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListStories(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListStories``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStories`: ListStoriesResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListStories`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListStoriesRequest struct via the builder pattern


### Return type

**ListStoriesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListStoryAuto

> ListStoryAutoResponse ListStoryAuto(ctx).Execute()

Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.

### Example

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
    resp, r, err := apiClient.ListingsApi.ListStoryAuto(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.ListStoryAuto``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListStoryAuto`: ListStoryAutoResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.ListStoryAuto`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListStoryAutoRequest struct via the builder pattern


### Return type

**ListStoryAutoResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateEvent

> EventResponse UpdateEvent(ctx, id).UpdateEventRequest(updateEventRequest).Execute()

Edit an event. Omitted fields are unchanged; null clears.

### Example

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
    updateEventRequest := *openapiclient.NewUpdateEventRequest() // UpdateEventRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateEvent(context.Background(), id).UpdateEventRequest(updateEventRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateEvent``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateEvent`: EventResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateEvent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateEventRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateEventRequest** | **UpdateEventRequest** |  | 

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateHotspot

> UpdateHotspotResponse UpdateHotspot(ctx).UpdateHotspotRequest(updateHotspotRequest).Execute()

Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateHotspotRequest := *openapiclient.NewUpdateHotspotRequest("TargetType_example", "TargetId_example", []openapiclient.UpdateHotspotRequestSpots{*openapiclient.NewUpdateHotspotRequestSpots("PlatformListingId_example", float32(123), float32(123))}) // UpdateHotspotRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateHotspot(context.Background()).UpdateHotspotRequest(updateHotspotRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateHotspot``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateHotspot`: UpdateHotspotResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateHotspot`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateHotspotRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateHotspotRequest** | **UpdateHotspotRequest** |  | 

### Return type

**UpdateHotspotResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListing

> UpdateListingResponse UpdateListing(ctx, id).UpdateListingRequest(updateListingRequest).Execute()

Edit a listing and fan out update jobs to existing platform listings.



### Example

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
    updateListingRequest := *openapiclient.NewUpdateListingRequest() // UpdateListingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateListing(context.Background(), id).UpdateListingRequest(updateListingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListing`: UpdateListingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateListing`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateListingRequest** | **UpdateListingRequest** |  | 

### Return type

**UpdateListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingAssignee

> UpdateOrderAssigneeResponse UpdateListingAssignee(ctx).Execute()

Assign many listings to a teammate, round robin across several, or unassign them (null).

### Example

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
    resp, r, err := apiClient.ListingsApi.UpdateListingAssignee(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateListingAssignee``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingAssignee`: UpdateOrderAssigneeResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateListingAssignee`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingAssigneeRequest struct via the builder pattern


### Return type

**UpdateOrderAssigneeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingAssigneeById

> UpdateOrderAssigneeByIdResponse UpdateListingAssigneeById(ctx, id).Execute()

Assign one listing to a teammate, or unassign it (null).

### Example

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
    resp, r, err := apiClient.ListingsApi.UpdateListingAssigneeById(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateListingAssigneeById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingAssigneeById`: UpdateOrderAssigneeByIdResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateListingAssigneeById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingAssigneeByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdateOrderAssigneeByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingCsvPreset

> UpdateListingCsvPresetResponse UpdateListingCsvPreset(ctx).Execute()

Replace the store's saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).

### Example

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
    resp, r, err := apiClient.ListingsApi.UpdateListingCsvPreset(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateListingCsvPreset``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingCsvPreset`: UpdateListingCsvPresetResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateListingCsvPreset`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingCsvPresetRequest struct via the builder pattern


### Return type

**UpdateListingCsvPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingCustom

> UpdateListingCustomResponse UpdateListingCustom(ctx, id).UpdateListingCustomRequest(updateListingCustomRequest).Execute()

Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.

### Example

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
    updateListingCustomRequest := *openapiclient.NewUpdateListingCustomRequest() // UpdateListingCustomRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateListingCustom(context.Background(), id).UpdateListingCustomRequest(updateListingCustomRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateListingCustom``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingCustom`: UpdateListingCustomResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateListingCustom`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingCustomRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateListingCustomRequest** | **UpdateListingCustomRequest** |  | 

### Return type

**UpdateListingCustomResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingDefault

> UpdateListingDefaultResponse UpdateListingDefault(ctx).Execute()

Update the store's listing defaults.



### Example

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
    resp, r, err := apiClient.ListingsApi.UpdateListingDefault(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateListingDefault``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingDefault`: UpdateListingDefaultResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateListingDefault`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingDefaultRequest struct via the builder pattern


### Return type

**UpdateListingDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingPlatformListing

> UpdateListingPlatformListingResponse UpdateListingPlatformListing(ctx, id, plId).UpdateListingPlatformListingRequest(updateListingPlatformListingRequest).Execute()

Set one marketplace copy's price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy's own currency.

### Example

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
    plId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    updateListingPlatformListingRequest := *openapiclient.NewUpdateListingPlatformListingRequest(float32(123)) // UpdateListingPlatformListingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateListingPlatformListing(context.Background(), id, plId).UpdateListingPlatformListingRequest(updateListingPlatformListingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateListingPlatformListing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingPlatformListing`: UpdateListingPlatformListingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateListingPlatformListing`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**plId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingPlatformListingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateListingPlatformListingRequest** | **UpdateListingPlatformListingRequest** |  | 

### Return type

**UpdateListingPlatformListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateListingWordRule

> CreateListingWordRuleResponse UpdateListingWordRule(ctx, id).Execute()

Change a word alert.



### Example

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
    resp, r, err := apiClient.ListingsApi.UpdateListingWordRule(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateListingWordRule``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateListingWordRule`: CreateListingWordRuleResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateListingWordRule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateListingWordRuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLiveDestination

> LiveDestinationResponse UpdateLiveDestination(ctx, id).UpdateLiveDestinationRequest(updateLiveDestinationRequest).Execute()

Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).

### Example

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
    updateLiveDestinationRequest := *openapiclient.NewUpdateLiveDestinationRequest() // UpdateLiveDestinationRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateLiveDestination(context.Background(), id).UpdateLiveDestinationRequest(updateLiveDestinationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateLiveDestination``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLiveDestination`: LiveDestinationResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateLiveDestination`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLiveDestinationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateLiveDestinationRequest** | **UpdateLiveDestinationRequest** |  | 

### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLiveSetting

> GetLiveSettingResponse UpdateLiveSetting(ctx).UpdateLiveSettingRequest(updateLiveSettingRequest).Execute()

Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateLiveSettingRequest := *openapiclient.NewUpdateLiveSettingRequest() // UpdateLiveSettingRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateLiveSetting(context.Background()).UpdateLiveSettingRequest(updateLiveSettingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateLiveSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLiveSetting`: GetLiveSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateLiveSetting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLiveSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLiveSettingRequest** | **UpdateLiveSettingRequest** |  | 

### Return type

**GetLiveSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLiveStream

> LiveStreamResponse UpdateLiveStream(ctx, id).UpdateLiveStreamRequest(updateLiveStreamRequest).Execute()

Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).

### Example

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
    updateLiveStreamRequest := *openapiclient.NewUpdateLiveStreamRequest() // UpdateLiveStreamRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateLiveStream(context.Background(), id).UpdateLiveStreamRequest(updateLiveStreamRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateLiveStream``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLiveStream`: LiveStreamResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateLiveStream`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLiveStreamRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateLiveStreamRequest** | **UpdateLiveStreamRequest** |  | 

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLiveStreamDestination

> GetLiveStreamDestinationResponse UpdateLiveStreamDestination(ctx, id).UpdateLiveStreamDestinationRequest(updateLiveStreamDestinationRequest).Execute()

Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.

### Example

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
    updateLiveStreamDestinationRequest := *openapiclient.NewUpdateLiveStreamDestinationRequest([]string{"DestinationIds_example"}) // UpdateLiveStreamDestinationRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateLiveStreamDestination(context.Background(), id).UpdateLiveStreamDestinationRequest(updateLiveStreamDestinationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateLiveStreamDestination``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLiveStreamDestination`: GetLiveStreamDestinationResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateLiveStreamDestination`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLiveStreamDestinationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateLiveStreamDestinationRequest** | **UpdateLiveStreamDestinationRequest** |  | 

### Return type

**GetLiveStreamDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLiveStreamLineup

> UpdateLiveStreamLineupResponse UpdateLiveStreamLineup(ctx, id).UpdateLiveStreamLineupRequest(updateLiveStreamLineupRequest).Execute()

Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. `fromVault` names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted = every item keeps its source): when one sells the vault ships it, you never pack it.

### Example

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
    updateLiveStreamLineupRequest := *openapiclient.NewUpdateLiveStreamLineupRequest([]string{"PlatformListingIds_example"}) // UpdateLiveStreamLineupRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateLiveStreamLineup(context.Background(), id).UpdateLiveStreamLineupRequest(updateLiveStreamLineupRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateLiveStreamLineup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLiveStreamLineup`: UpdateLiveStreamLineupResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateLiveStreamLineup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLiveStreamLineupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateLiveStreamLineupRequest** | **UpdateLiveStreamLineupRequest** |  | 

### Return type

**UpdateLiveStreamLineupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLiveStreamPromote

> GetLiveStreamPromoteResponse UpdateLiveStreamPromote(ctx, id).UpdateLiveStreamPromoteRequest(updateLiveStreamPromoteRequest).Execute()

Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.

### Example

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
    updateLiveStreamPromoteRequest := *openapiclient.NewUpdateLiveStreamPromoteRequest() // UpdateLiveStreamPromoteRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateLiveStreamPromote(context.Background(), id).UpdateLiveStreamPromoteRequest(updateLiveStreamPromoteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateLiveStreamPromote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLiveStreamPromote`: GetLiveStreamPromoteResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateLiveStreamPromote`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLiveStreamPromoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateLiveStreamPromoteRequest** | **UpdateLiveStreamPromoteRequest** |  | 

### Return type

**GetLiveStreamPromoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLiveStreamPromoteSetting

> GetLiveStreamPromoteSettingResponse UpdateLiveStreamPromoteSetting(ctx).UpdateLiveStreamPromoteSettingRequest(updateLiveStreamPromoteSettingRequest).Execute()

Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateLiveStreamPromoteSettingRequest := *openapiclient.NewUpdateLiveStreamPromoteSettingRequest() // UpdateLiveStreamPromoteSettingRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateLiveStreamPromoteSetting(context.Background()).UpdateLiveStreamPromoteSettingRequest(updateLiveStreamPromoteSettingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateLiveStreamPromoteSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLiveStreamPromoteSetting`: GetLiveStreamPromoteSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateLiveStreamPromoteSetting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLiveStreamPromoteSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLiveStreamPromoteSettingRequest** | **UpdateLiveStreamPromoteSettingRequest** |  | 

### Return type

**GetLiveStreamPromoteSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePassport

> UpdatePassportResponse UpdatePassport(ctx, id).UpdatePassportRequest(updatePassportRequest).Execute()

Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).

### Example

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
    updatePassportRequest := *openapiclient.NewUpdatePassportRequest() // UpdatePassportRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdatePassport(context.Background(), id).UpdatePassportRequest(updatePassportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdatePassport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePassport`: UpdatePassportResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdatePassport`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePassportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePassportRequest** | **UpdatePassportRequest** |  | 

### Return type

**UpdatePassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePassportDraft

> PassportDraftResponse UpdatePassportDraft(ctx, id).UpdatePassportDraftRequest(updatePassportDraftRequest).Execute()

Move a draft to a step, pick its label template, add items or remove draft passports.

### Example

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
    updatePassportDraftRequest := *openapiclient.NewUpdatePassportDraftRequest() // UpdatePassportDraftRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdatePassportDraft(context.Background(), id).UpdatePassportDraftRequest(updatePassportDraftRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdatePassportDraft``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePassportDraft`: PassportDraftResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdatePassportDraft`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePassportDraftRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePassportDraftRequest** | **UpdatePassportDraftRequest** |  | 

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdatePricingSetting

> GetPricingSettingResponse UpdatePricingSetting(ctx).UpdatePricingSettingRequest(updatePricingSettingRequest).Execute()

Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updatePricingSettingRequest := *openapiclient.NewUpdatePricingSettingRequest() // UpdatePricingSettingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdatePricingSetting(context.Background()).UpdatePricingSettingRequest(updatePricingSettingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdatePricingSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdatePricingSetting`: GetPricingSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdatePricingSetting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePricingSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePricingSettingRequest** | **UpdatePricingSettingRequest** |  | 

### Return type

**GetPricingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateRentalOffer

> UpdateRentalOfferResponse UpdateRentalOffer(ctx, platformListingId).UpdateRentalOfferRequest(updateRentalOfferRequest).Execute()

Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    platformListingId := "platformListingId_example" // string | 
    updateRentalOfferRequest := *openapiclient.NewUpdateRentalOfferRequest(float32(123), float32(123), float32(123), float32(123), float32(123)) // UpdateRentalOfferRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateRentalOffer(context.Background(), platformListingId).UpdateRentalOfferRequest(updateRentalOfferRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateRentalOffer``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateRentalOffer`: UpdateRentalOfferResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateRentalOffer`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**platformListingId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateRentalOfferRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateRentalOfferRequest** | **UpdateRentalOfferRequest** |  | 

### Return type

**UpdateRentalOfferResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateRentalSetting

> GetRentalSettingResponse UpdateRentalSetting(ctx).UpdateRentalSettingRequest(updateRentalSettingRequest).Execute()

Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateRentalSettingRequest := *openapiclient.NewUpdateRentalSettingRequest() // UpdateRentalSettingRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateRentalSetting(context.Background()).UpdateRentalSettingRequest(updateRentalSettingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateRentalSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateRentalSetting`: GetRentalSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateRentalSetting`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateRentalSettingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateRentalSettingRequest** | **UpdateRentalSettingRequest** |  | 

### Return type

**GetRentalSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateStoryAuto

> UpdateStoryAutoResponse UpdateStoryAuto(ctx, kind).EnabledRequest(enabledRequest).Execute()

Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    kind := "kind_example" // string | 
    enabledRequest := *openapiclient.NewEnabledRequest(false) // EnabledRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateStoryAuto(context.Background(), kind).EnabledRequest(enabledRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateStoryAuto``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateStoryAuto`: UpdateStoryAutoResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateStoryAuto`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**kind** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateStoryAutoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **enabledRequest** | **EnabledRequest** |  | 

### Return type

**UpdateStoryAutoResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateVariationGroup

> CreateVariationGroupResponse UpdateVariationGroup(ctx, id).UpdateVariationGroupRequest(updateVariationGroupRequest).Execute()

Retitle a group, rename its axis, or change a group's purchase rule (written into every member's description).

### Example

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
    updateVariationGroupRequest := *openapiclient.NewUpdateVariationGroupRequest() // UpdateVariationGroupRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.ListingsApi.UpdateVariationGroup(context.Background(), id).UpdateVariationGroupRequest(updateVariationGroupRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `ListingsApi.UpdateVariationGroup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateVariationGroup`: CreateVariationGroupResponse
    fmt.Fprintf(os.Stdout, "Response from `ListingsApi.UpdateVariationGroup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateVariationGroupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateVariationGroupRequest** | **UpdateVariationGroupRequest** |  | 

### Return type

**CreateVariationGroupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

