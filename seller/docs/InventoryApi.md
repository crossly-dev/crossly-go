# \InventoryApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateCatalogMatchConfirm**](InventoryApi.md#CreateCatalogMatchConfirm) | **Post** /v1/catalog-matches/{id}/confirm | Confirm a catalog-match suggestion: links the item to the catalog product (sets its market_sku_id), so sold comps and market pricing apply to it.
[**CreateCatalogMatchDismiss**](InventoryApi.md#CreateCatalogMatchDismiss) | **Post** /v1/catalog-matches/{id}/dismiss | Dismiss a catalog-match suggestion. That product is never suggested for this item again.
[**CreateInventory**](InventoryApi.md#CreateInventory) | **Post** /v1/inventory | Create a new inventory item.
[**CreateInventoryAdjust**](InventoryApi.md#CreateInventoryAdjust) | **Post** /v1/inventory/{id}/adjust | Adjust stock with a reason.
[**CreateInventoryBulkArchive**](InventoryApi.md#CreateInventoryBulkArchive) | **Post** /v1/inventory/bulk-archive | Bulk archive inventory items (soft).
[**CreateInventoryBulkDelete**](InventoryApi.md#CreateInventoryBulkDelete) | **Post** /v1/inventory/bulk-delete | Bulk delete inventory items (delinks listings).
[**CreateInventoryBulkLabel**](InventoryApi.md#CreateInventoryBulkLabel) | **Post** /v1/inventory/bulk-labels | Bulk add/remove labels on inventory items.
[**CreateInventoryBulkQuantity**](InventoryApi.md#CreateInventoryBulkQuantity) | **Post** /v1/inventory/bulk-quantity | Set / add / subtract stock across many items, or set a stock per item; syncs live listings.
[**CreateInventoryBulkRestore**](InventoryApi.md#CreateInventoryBulkRestore) | **Post** /v1/inventory/bulk-restore | Restore archived inventory items (status returns to active, or sold_out when no stock).
[**CreateInventoryCatalogMatchRefresh**](InventoryApi.md#CreateInventoryCatalogMatchRefresh) | **Post** /v1/inventory/{id}/catalog-matches/refresh | Run catalog matching for one item now. An identifier (UPC, style code, catalogue number) that resolves to exactly one product links it; otherwise likely products are returned as suggestions to confirm.
[**CreateInventoryCsvExport**](InventoryApi.md#CreateInventoryCsvExport) | **Post** /v1/inventory/csv/export | Export inventory as CSV. Round-trips back through csv/import.
[**CreateInventoryCsvImport**](InventoryApi.md#CreateInventoryCsvImport) | **Post** /v1/inventory/csv/import | Import a CSV. Rows whose sku matches an existing item update it; others are added. Pass dryRun to preview.
[**CreateInventoryHoldRelease**](InventoryApi.md#CreateInventoryHoldRelease) | **Post** /v1/inventory/holds/{holdId}/release | Release an inventory hold.
[**CreateInventoryLabelPrint**](InventoryApi.md#CreateInventoryLabelPrint) | **Post** /v1/inventory/labels/print | Print inventory labels: SKU / QR labels for items, or bin labels for locations.
[**CreateInventoryLabelRename**](InventoryApi.md#CreateInventoryLabelRename) | **Post** /v1/inventory/labels/rename | Rename a label across every inventory item.
[**CreateInventoryMerge**](InventoryApi.md#CreateInventoryMerge) | **Post** /v1/inventory/merge | Merge inventory items that are the same physical item into one (stock is not summed).
[**CreateInventoryMove**](InventoryApi.md#CreateInventoryMove) | **Post** /v1/inventory/move | Move inventory items to a location.
[**CreateInventoryStockCountApply**](InventoryApi.md#CreateInventoryStockCountApply) | **Post** /v1/inventory/stock-counts/{id}/apply | Apply a stock count as a recount.
[**CreateInventoryUnitIdentifier**](InventoryApi.md#CreateInventoryUnitIdentifier) | **Post** /v1/inventory/{id}/units/identifiers | Record a serial, IMEI, or licence key against an inventory item.
[**CreateInventoryUnitLookup**](InventoryApi.md#CreateInventoryUnitLookup) | **Post** /v1/inventory/units/lookup | Find a unit by identifier, or by any scanned code.
[**CreateLocation**](InventoryApi.md#CreateLocation) | **Post** /v1/locations | Create an inventory location.
[**CreateRestockOrder**](InventoryApi.md#CreateRestockOrder) | **Post** /v1/restock-orders | Create a restock purchase order.
[**CreateRestockOrderPayWithFunding**](InventoryApi.md#CreateRestockOrderPayWithFunding) | **Post** /v1/restock-orders/{id}/pay-with-funding | Pay a restock purchase order with Crossly Funding.
[**CreateRestockOrderReceive**](InventoryApi.md#CreateRestockOrderReceive) | **Post** /v1/restock-orders/{id}/receive | Receive units of a restock purchase order into stock.
[**CreateSpatialPropertyDeedLease**](InventoryApi.md#CreateSpatialPropertyDeedLease) | **Post** /v1/spatial/property/deeds/{id}/lease | Offer your plot for lease.
[**CreateSpatialPropertyDeedList**](InventoryApi.md#CreateSpatialPropertyDeedList) | **Post** /v1/spatial/property/deeds/{id}/list | List your plot for resale.
[**CreateSpatialPropertyDeedMaintenance**](InventoryApi.md#CreateSpatialPropertyDeedMaintenance) | **Post** /v1/spatial/property/deeds/{id}/maintenance | Pay a plot&#39;s maintenance forward.
[**CreateSpatialPropertyLeaseAccept**](InventoryApi.md#CreateSpatialPropertyLeaseAccept) | **Post** /v1/spatial/property/leases/{id}/accept | Take a plot on lease.
[**CreateSpatialPropertyLeaseEnd**](InventoryApi.md#CreateSpatialPropertyLeaseEnd) | **Post** /v1/spatial/property/leases/{id}/end | End a lease (owner or tenant).
[**CreateSpatialPropertyLeaseRent**](InventoryApi.md#CreateSpatialPropertyLeaseRent) | **Post** /v1/spatial/property/leases/{id}/rent | Pay rent forward.
[**CreateSpatialPropertyListingBuy**](InventoryApi.md#CreateSpatialPropertyListingBuy) | **Post** /v1/spatial/property/listings/{id}/buy | Buy a plot on the resale market, in CBX.
[**CreateSpatialPropertyListingCancel**](InventoryApi.md#CreateSpatialPropertyListingCancel) | **Post** /v1/spatial/property/listings/{id}/cancel | Take your plot off the market.
[**CreateSpatialShopStaffPay**](InventoryApi.md#CreateSpatialShopStaffPay) | **Post** /v1/spatial/shop/staff/{grantId}/pay | Pay a staff member&#39;s wage forward.
[**CreateSpatialStreetClaim**](InventoryApi.md#CreateSpatialStreetClaim) | **Post** /v1/spatial/streets/{slug}/claim | Put your shop on a street.
[**CreateSpatialStreetOwnedUpkeep**](InventoryApi.md#CreateSpatialStreetOwnedUpkeep) | **Post** /v1/spatial/streets/owned/{id}/upkeep | Pay a street&#39;s upkeep forward.
[**CreateSpatialStreetPlotBuy**](InventoryApi.md#CreateSpatialStreetPlotBuy) | **Post** /v1/spatial/streets/{slug}/plots/{number}/buy | Buy a vacant plot from Crossly, in CBX.
[**CreateSpatialStreetRequest**](InventoryApi.md#CreateSpatialStreetRequest) | **Post** /v1/spatial/streets/requests | Ask to found a street.
[**CreateSpatialStreetRequestFound**](InventoryApi.md#CreateSpatialStreetRequestFound) | **Post** /v1/spatial/streets/requests/{id}/found | Found an approved street, in CBX.
[**DeleteInventory**](InventoryApi.md#DeleteInventory) | **Delete** /v1/inventory/{id} | Soft-archive an inventory item.
[**DeleteLocation**](InventoryApi.md#DeleteLocation) | **Delete** /v1/locations/{id} | Archive an inventory location.
[**DeleteRestockOrder**](InventoryApi.md#DeleteRestockOrder) | **Delete** /v1/restock-orders/{id} | Delete a draft restock purchase order.
[**DeleteSpatialStreetPlot**](InventoryApi.md#DeleteSpatialStreetPlot) | **Delete** /v1/spatial/streets/{slug}/plot | Take your shop off a street.
[**GetGameEventSummary**](InventoryApi.md#GetGameEventSummary) | **Get** /v1/games/events/{eventId}/summary | The results of one of your metaverse events (a Branding event of type scavenger_hunt or pack_break): for a hunt -- status, place, coins and clues, players, finishers, winners (place, masked name, when) and the rewards paid or failed per kind; for a pack break -- status, whether it is live on the stage, spots, spots sold and hits revealed. 404 for an event that is not a World event of yours.
[**GetGameHuntBuild**](InventoryApi.md#GetGameHuntBuild) | **Get** /v1/games/hunts/{id}/build | One of your scavenger hunts as the in-world builder sees it: place, rules (days, time limit, hints, winners, ordered), rewards, the build document (coins and clue signs with positions), what still blocks publishing, and buildLink -- the Worlds app link that opens the builder. Read-only: coins are placed in the World.
[**GetGameLeaderboard**](InventoryApi.md#GetGameLeaderboard) | **Get** /v1/games/leaderboards | Game leaderboards: for each of Price Guess (wins, then points), scavenger hunts (finished) and speed trades (won), the top ten this week (Monday 00:00 UTC on) under week and of all time under all -- rank, name, named, value and, for Price Guess, score. A name appears only for somebody who chose to be seen by name in Crossly World; everyone else is \&quot;A player\&quot; in their place.
[**GetHome**](InventoryApi.md#GetHome) | **Get** /v1/homes/{slug} | A home by its address, as you may see it: open homes to anybody, friends-only homes to mutual follows, locked homes to their owner. 404 when you may not enter.
[**GetHomeMine**](InventoryApi.md#GetHomeMine) | **Get** /v1/homes/mine | Your Crossly World home: its address, privacy (open / friends / locked), theme, the room, the layout (each piece with what it shows -- things you no longer own are left out at read time) and the guestbook. Made on first read.
[**GetInventory**](InventoryApi.md#GetInventory) | **Get** /v1/inventory/{id} | Get one inventory item with platform listings.
[**GetInventoryAging**](InventoryApi.md#GetInventoryAging) | **Get** /v1/inventory/aging | Unsold stock by days since first listed (unlisted, 0-7, 7-30, 30-90, 90+), each bucket with items, units, known cost (items without a cost counted separately) and listed value.
[**GetInventoryCatalogMatch**](InventoryApi.md#GetInventoryCatalogMatch) | **Get** /v1/inventory/{id}/catalog-matches | One inventory item&#39;s catalog binding (if confirmed) and its pending match suggestions.
[**GetInventoryFacet**](InventoryApi.md#GetInventoryFacet) | **Get** /v1/inventory/facets | Distinct brands + categories across this user&#39;s inventory.
[**GetInventoryKit**](InventoryApi.md#GetInventoryKit) | **Get** /v1/inventory/{id}/kit | Get an inventory kit&#39;s contents.
[**GetInventoryLabel**](InventoryApi.md#GetInventoryLabel) | **Get** /v1/inventory/labels | List every distinct label across this user&#39;s inventory.
[**GetInventoryLabelPrintSetting**](InventoryApi.md#GetInventoryLabelPrintSetting) | **Get** /v1/inventory/labels/print-settings | The store&#39;s default label template and fields, and every template.
[**GetInventoryLabelStat**](InventoryApi.md#GetInventoryLabelStat) | **Get** /v1/inventory/labels/stats | List distinct labels with usage counts + colors.
[**GetInventorySellThrough**](InventoryApi.md#GetInventorySellThrough) | **Get** /v1/inventory/sell-through | Cohort sell-through: of the items first listed in the window (default 30-60 days ago), the share sold within 30 days of listing, with n, immature items left out, and the change vs the previous window in percentage points (pp).
[**GetInventorySkuExist**](InventoryApi.md#GetInventorySkuExist) | **Get** /v1/inventory/sku-exists | Check whether a SKU is already in use on this user&#39;s inventory.
[**GetInventoryStale**](InventoryApi.md#GetInventoryStale) | **Get** /v1/inventory/stale | Stale listings: active listings live at least &#x60;days&#x60; (60, 90 default, or 180) since they first went live, oldest first, each with days listed, likes and known shelf cost in cents (null when unknown); the page carries the cost tied up in the whole set and how many have no known cost.
[**GetInventoryStockCount**](InventoryApi.md#GetInventoryStockCount) | **Get** /v1/inventory/stock-counts/{id} | Get a stock count with its lines.
[**GetInventoryStockCountVariance**](InventoryApi.md#GetInventoryStockCountVariance) | **Get** /v1/inventory/stock-counts/{id}/variance | Get what a stock count found against the books.
[**GetInventoryValueHistory**](InventoryApi.md#GetInventoryValueHistory) | **Get** /v1/inventory/value-history | Cost and listed value of unsold stock over time, oldest first (one point per nightly snapshot).
[**GetLocationContent**](InventoryApi.md#GetLocationContent) | **Get** /v1/locations/{id}/contents | Get what is stored in one inventory location.
[**GetMainStage**](InventoryApi.md#GetMainStage) | **Get** /v1/main-stage | The Crossly World Main Stage right now: the live show (title, kind, host lineup), the stream on its big screen while a lineup host is on air, how many people are there (it holds 64 per copy and opens copies as it fills) and what is on next.
[**GetPetMine**](InventoryApi.md#GetPetMine) | **Get** /v1/pets/mine | Your Crossly World pets: every kind (cat, dog, slab bot) with whether you own it, when it was earned and the ways to earn it (a quest or a reputation level -- pets are never sold), plus the pet walking beside you and the one greeting visitors at your shop door.
[**GetReputation**](InventoryApi.md#GetReputation) | **Get** /v1/reputation/{profile} | Somebody&#39;s public reputation levels by their storefront handle: the level on each track and their nameplate badge. 404 for an unknown handle.
[**GetReputationMine**](InventoryApi.md#GetReputationMine) | **Get** /v1/reputation/mine | Your Crossly World reputation: four tracks (trader, collector, seller, host) with points, level, what each level has unlocked and the next unlock, and how the points were earned (recency-weighted; a lost dispute or a failed authentication costs points). Earned from real activity only; nothing buys a level.
[**GetRestockOrder**](InventoryApi.md#GetRestockOrder) | **Get** /v1/restock-orders/{id} | Get a restock purchase order with its lines and receipts.
[**GetSpatialAddress**](InventoryApi.md#GetSpatialAddress) | **Get** /v1/spatial/address/{street}/{number} | The shop at an address.
[**GetSpatialAuctionPublic**](InventoryApi.md#GetSpatialAuctionPublic) | **Get** /v1/spatial/auction/public/{slug} | A shared saleroom, opened by its public share handle.
[**GetSpatialAuctionRoom**](InventoryApi.md#GetSpatialAuctionRoom) | **Get** /v1/spatial/auction/rooms/{sceneId} | What the rostrum says in this room, right now.
[**GetSpatialEmote**](InventoryApi.md#GetSpatialEmote) | **Get** /v1/spatial/emotes | Your Crossly World emotes: every emote pack (unlocked or not, with the quest that unlocks it), your 8-slot emote wheel as stored and as it shows (labels, locks, ready dots), and the moments earned and not yet played.
[**GetSpatialEmployeeConfig**](InventoryApi.md#GetSpatialEmployeeConfig) | **Get** /v1/spatial/employee/config | How the shop employee in one of your rooms is configured.
[**GetSpatialParty**](InventoryApi.md#GetSpatialParty) | **Get** /v1/spatial/party | Your Crossly World party: party is null when you are in none, else its id, leader and up to 8 members (each with the place and copy they are in right now, or null), plus the invites it has out. invites lists the invites waiting for you.
[**GetSpatialProperty**](InventoryApi.md#GetSpatialProperty) | **Get** /v1/spatial/property | Your plots and tenancies.
[**GetSpatialPublic**](InventoryApi.md#GetSpatialPublic) | **Get** /v1/spatial/public/{slug} | A shared room, as a visitor sees it.
[**GetSpatialScene**](InventoryApi.md#GetSpatialScene) | **Get** /v1/spatial/scenes/{id} | A solved room: every item, where it sits, and why.
[**GetSpatialSceneWarehouse**](InventoryApi.md#GetSpatialSceneWarehouse) | **Get** /v1/spatial/scenes/{id}/warehouse | A warehouse room: your racks, where they stand, and what is on each.
[**GetSpatialShopStaff**](InventoryApi.md#GetSpatialShopStaff) | **Get** /v1/spatial/shop/staff | Your shop&#39;s staff and their wages.
[**GetSpatialStreet**](InventoryApi.md#GetSpatialStreet) | **Get** /v1/spatial/streets/{slug} | A street: every plot and the shop open on each.
[**GetSpatialStreetFounding**](InventoryApi.md#GetSpatialStreetFounding) | **Get** /v1/spatial/streets/founding | What founding a street costs.
[**GetSpatialStreetPlotQuote**](InventoryApi.md#GetSpatialStreetPlotQuote) | **Get** /v1/spatial/streets/{slug}/plots/{number}/quote | What a plot costs.
[**GetWorldPulse**](InventoryApi.md#GetWorldPulse) | **Get** /v1/world/pulse | Crossly World&#39;s pulse, aggregated with no people in it: the public world shops that made a sale today (slugs only -- never counts, amounts or buyers), the times the world&#39;s shops passed each sales milestone today (each fires a fireworks show), and what Crossly Cares took in this month against the Commons fountain&#39;s mark.
[**GetWorldRoomFunnel**](InventoryApi.md#GetWorldRoomFunnel) | **Get** /v1/world/rooms/{sceneId}/funnel | Your room&#39;s funnel over the last &#x60;days&#x60; (1-35, default 30): visitors (people, once a day), looks, items opened, checkouts started from the room, paid sales and revenueCents. Sales count only lines the room itself put in a cart.
[**GetWorldShelf**](InventoryApi.md#GetWorldShelf) | **Get** /v1/world/shelf/{listingSlug} | Where a Crossly listing sits on a shelf in a public room right now (roomSlug, roomName, itemId), or data:null when it is in no room.
[**GetWorldSkusCheapest**](InventoryApi.md#GetWorldSkusCheapest) | **Get** /v1/world/skus/{skuId}/cheapest | The cheapest copy of a catalogue piece for sale on Crossly now, matched by the catalogue id (listingSlug, priceCents, and the room and item when it stands on a shelf), or data:null.
[**ListCatalogMatches**](InventoryApi.md#ListCatalogMatches) | **Get** /v1/catalog-matches | Pending catalog-match suggestions: inventory items that look like a catalog product, awaiting your confirm.
[**ListFestivals**](InventoryApi.md#ListFestivals) | **Get** /v1/festivals | Live and upcoming Crossly World festivals, soonest first: a weekend when every street wears one decor and the festival quest line (limited pins) counts. meta.live is the festival on now, if any.
[**ListGameBreakUpcoming**](InventoryApi.md#ListGameBreakUpcoming) | **Get** /v1/games/breaks/upcoming | Pack breaks staged on shop stages in Crossly World, live first then soonest: the break, its shop, start time, spots (taken or not, buyer masked), hits revealed so far, and buyUrl -- the break&#39;s page on crossly.net, the only place a spot is bought (null once every spot has sold).
[**ListGameHuntMine**](InventoryApi.md#ListGameHuntMine) | **Get** /v1/games/hunts/mine | Your scavenger hunts (spec WD6: made from Branding events, built in Crossly World), newest first: title, place slug, the event it belongs to (eventId), your discount code if it rewards one, whether it is a draft (not yet built and published), live or ended, its coins, and how many people finished.
[**ListGameHunts**](InventoryApi.md#ListGameHunts) | **Get** /v1/games/hunts | Scavenger hunts running now in Crossly World shops and pop-up stalls, ending soonest first: title, shop (name and slug -- for a hunt at a stall, the street slug, with stall.bookingId set), how many tokens, what finishing unlocks (\&quot;10% off\&quot; -- never the code), when it ends and how many people have finished. Optional place filters to one shop or street slug.
[**ListGameResultMine**](InventoryApi.md#ListGameResultMine) | **Get** /v1/games/results/mine | Your market-game results, newest first: game (price_guess, price_guess_solo, hunt, speed_trade, break_host), the round/hunt/trade/break id, score, whether you won, Bucks prize in cents (0 while prizes are pins only) and detail. meta.unlocks lists the hunt coupons you earned (with their codes); meta.hits the break hits pulled for spots you bought, with the order each ships with.
[**ListHomeMineBuilders**](InventoryApi.md#ListHomeMineBuilders) | **Get** /v1/homes/mine/builders | Your co-builders: friends you let rearrange your home in the world (move, turn, take out your things, add free furniture; never your bought pieces). Each: userId, name, friends (false once the friendship ended: listed but powerless).
[**ListHomeOfTheWeek**](InventoryApi.md#ListHomeOfTheWeek) | **Get** /v1/homes/of-the-week | Home of the week: open homes by how many different people signed their guestbook in the last 7 days, most first.
[**ListInventory**](InventoryApi.md#ListInventory) | **Get** /v1/inventory | List inventory items.
[**ListInventoryActivity**](InventoryApi.md#ListInventoryActivity) | **Get** /v1/inventory/{id}/activity | Activity log for an inventory item (created/sold/edited/etc.).
[**ListInventoryAdjustments**](InventoryApi.md#ListInventoryAdjustments) | **Get** /v1/inventory/adjustments | List stock adjustments (the adjustments ledger).
[**ListInventoryHoldIssues**](InventoryApi.md#ListInventoryHoldIssues) | **Get** /v1/inventory/holds/issues | List the stock problems the holds ledger finds.
[**ListInventoryHolds**](InventoryApi.md#ListInventoryHolds) | **Get** /v1/inventory/{id}/holds | List the holds on an inventory item.
[**ListInventoryIds**](InventoryApi.md#ListInventoryIds) | **Get** /v1/inventory/ids | Filter inventory → return matching id list.
[**ListInventoryReorder**](InventoryApi.md#ListInventoryReorder) | **Get** /v1/inventory/reorder | List items due a restock (at or below their reorder point).
[**ListInventoryStockCounts**](InventoryApi.md#ListInventoryStockCounts) | **Get** /v1/inventory/stock-counts | List stock counts.
[**ListInventoryUnits**](InventoryApi.md#ListInventoryUnits) | **Get** /v1/inventory/{id}/units | List the individually identified units of an inventory item.
[**ListJobAppraisals**](InventoryApi.md#ListJobAppraisals) | **Get** /v1/jobs/appraisals | Open price checks appraisers can answer (Collector level 3+ holding 3+ pieces in the category), newest first, optionally one market category. Each has its bounty; meta.payOn says whether bounties are paid yet.
[**ListJobShifts**](InventoryApi.md#ListJobShifts) | **Get** /v1/jobs/shifts | Open shifts on the Crossly World Jobs board, soonest first: shop staff shifts in boutiques and grading-desk helper shifts, each with its window, place and pay. meta.payOn says whether Crossly is paying jobs yet.
[**ListLocations**](InventoryApi.md#ListLocations) | **Get** /v1/locations | List the store&#39;s inventory locations (warehouses, zones, shelves, bins).
[**ListMainStageEvents**](InventoryApi.md#ListMainStageEvents) | **Get** /v1/main-stage/events | Live and upcoming Main Stage events, soonest first: brand launches, creator meetups, talks, live sales and festival shows, each with its window and host lineup.
[**ListRestockOrders**](InventoryApi.md#ListRestockOrders) | **Get** /v1/restock-orders | List restock purchase orders.
[**ListSpatialAuctionRoomLots**](InventoryApi.md#ListSpatialAuctionRoomLots) | **Get** /v1/spatial/auction/rooms/{sceneId}/lots | The catalogue: every lot in the session this room is hosting.
[**ListSpatialAuctionRooms**](InventoryApi.md#ListSpatialAuctionRooms) | **Get** /v1/spatial/auction/rooms | Rooms of yours that are hosting an auction.
[**ListSpatialDeedListings**](InventoryApi.md#ListSpatialDeedListings) | **Get** /v1/spatial/deeds/listings | Plots for resale.
[**ListSpatialEmployeeSessions**](InventoryApi.md#ListSpatialEmployeeSessions) | **Get** /v1/spatial/employee/sessions | The itemised bill: one row per customer-conversation.
[**ListSpatialEmployeeUsage**](InventoryApi.md#ListSpatialEmployeeUsage) | **Get** /v1/spatial/employee/usage | What your shop employees cost over a period, per room.
[**ListSpatialMoments**](InventoryApi.md#ListSpatialMoments) | **Get** /v1/spatial/moments | Your moment emotes, newest first: unbox (a Crossly purchase delivered), slab_flip (a card graded through Crossly Grading), handshake (a trade-table shake settled). Each plays once in a room; playedAt is null until then. ready&#x3D;true lists only the unplayed ones.
[**ListSpatialPartyWishlist**](InventoryApi.md#ListSpatialPartyWishlist) | **Get** /v1/spatial/party/wishlist | Your party&#39;s shared wishlist, newest first: each listing (title, price in cents, image, shop slug while it is live), who added it, and every member&#39;s thumb up or down with the totals. Empty when you are in no party.
[**ListSpatialPublic**](InventoryApi.md#ListSpatialPublic) | **Get** /v1/spatial/public | Public rooms anyone can walk into.
[**ListSpatialPublicOffers**](InventoryApi.md#ListSpatialPublicOffers) | **Get** /v1/spatial/public/{slug}/offers | What is for sale in a shared room.
[**ListSpatialSceneMovements**](InventoryApi.md#ListSpatialSceneMovements) | **Get** /v1/spatial/scenes/{id}/movements | Stock movements in a room over a time window.
[**ListSpatialScenes**](InventoryApi.md#ListSpatialScenes) | **Get** /v1/spatial/scenes | The rooms this account has.
[**ListSpatialShopAddresses**](InventoryApi.md#ListSpatialShopAddresses) | **Get** /v1/spatial/shop/addresses | Your shop&#39;s addresses.
[**ListSpatialStaffing**](InventoryApi.md#ListSpatialStaffing) | **Get** /v1/spatial/staffing | Shops you work in.
[**ListSpatialStreetMine**](InventoryApi.md#ListSpatialStreetMine) | **Get** /v1/spatial/streets/mine | Streets your store holds.
[**ListSpatialStreets**](InventoryApi.md#ListSpatialStreets) | **Get** /v1/spatial/streets | Every street in the world.
[**ListWorldBlocks**](InventoryApi.md#ListWorldBlocks) | **Get** /v1/world/blocks | The people you blocked in Crossly World, as you saw them (label, never the account behind a pseudonym), oldest first. Blocks are made in a room, on the person.
[**ListWorldItemSearch**](InventoryApi.md#ListWorldItemSearch) | **Get** /v1/world/items/search | Find an item on a shelf anywhere in Crossly World: what public rooms have for sale now, by title or catalogue name (q, 2+ characters). Each hit names the room (roomSlug) and the item (itemId); /c/&lt;roomSlug&gt;?item&#x3D;&lt;itemId&gt; opens it there.
[**ListWorldRoomWants**](InventoryApi.md#ListWorldRoomWants) | **Get** /v1/world/rooms/{sceneId}/wants | Items your room shows but does not sell that visitors said they would buy (\&quot;I&#39;d buy this\&quot;), most wanted first: itemId and how many people.
[**SearchInventoryUnits**](InventoryApi.md#SearchInventoryUnits) | **Get** /v1/inventory/units | Search the identified units of your store (serials, IMEIs) across every item.
[**UpdateInventory**](InventoryApi.md#UpdateInventory) | **Patch** /v1/inventory/{id} | Update an inventory item (partial).
[**UpdateInventoryAssignee**](InventoryApi.md#UpdateInventoryAssignee) | **Patch** /v1/inventory/assignee | Assign many inventory items to a teammate, round robin across several, or unassign them (null).
[**UpdateInventoryAssigneeById**](InventoryApi.md#UpdateInventoryAssigneeById) | **Patch** /v1/inventory/{id}/assignee | Assign one inventory item to a teammate, or unassign it (null).
[**UpdateInventoryKit**](InventoryApi.md#UpdateInventoryKit) | **Put** /v1/inventory/{id}/kit | Set an inventory kit&#39;s contents.
[**UpdateInventoryLabelPrintSetting**](InventoryApi.md#UpdateInventoryLabelPrintSetting) | **Put** /v1/inventory/labels/print-settings | Set the store&#39;s default label template and fields.
[**UpdateLocation**](InventoryApi.md#UpdateLocation) | **Patch** /v1/locations/{id} | Change an inventory location.
[**UpdateRestockOrder**](InventoryApi.md#UpdateRestockOrder) | **Patch** /v1/restock-orders/{id} | Update a restock purchase order, send it or close it.
[**UpdateSpatialEmployeeConfig**](InventoryApi.md#UpdateSpatialEmployeeConfig) | **Put** /v1/spatial/employee/config | Create or replace the shop employee in one of your rooms.
[**UpdateSpatialShopStaffWage**](InventoryApi.md#UpdateSpatialShopStaffWage) | **Put** /v1/spatial/shop/staff/{grantId}/wage | Set a staff member&#39;s weekly wage.



## CreateCatalogMatchConfirm

> CreateCatalogMatchConfirmResponse CreateCatalogMatchConfirm(ctx, id).Execute()

Confirm a catalog-match suggestion: links the item to the catalog product (sets its market_sku_id), so sold comps and market pricing apply to it.

### Example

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
    resp, r, err := apiClient.InventoryApi.CreateCatalogMatchConfirm(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateCatalogMatchConfirm``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCatalogMatchConfirm`: CreateCatalogMatchConfirmResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateCatalogMatchConfirm`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCatalogMatchConfirmRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCatalogMatchConfirmResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateCatalogMatchDismiss

> CreateCatalogMatchConfirmResponse CreateCatalogMatchDismiss(ctx, id).Execute()

Dismiss a catalog-match suggestion. That product is never suggested for this item again.

### Example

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
    resp, r, err := apiClient.InventoryApi.CreateCatalogMatchDismiss(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateCatalogMatchDismiss``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateCatalogMatchDismiss`: CreateCatalogMatchConfirmResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateCatalogMatchDismiss`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCatalogMatchDismissRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateCatalogMatchConfirmResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventory

> CreateInventoryResponse CreateInventory(ctx).CreateInventoryRequest(createInventoryRequest).Execute()

Create a new inventory item.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryRequest := *openapiclient.NewCreateInventoryRequest("DefaultTitle_example") // CreateInventoryRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventory(context.Background()).CreateInventoryRequest(createInventoryRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventory`: CreateInventoryResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventory`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryRequest** | **CreateInventoryRequest** |  | 

### Return type

**CreateInventoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryAdjust

> CreateInventoryAdjustResponse CreateInventoryAdjust(ctx, id).CreateInventoryAdjustRequest(createInventoryAdjustRequest).Execute()

Adjust stock with a reason.



### Example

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
    createInventoryAdjustRequest := *openapiclient.NewCreateInventoryAdjustRequest("Reason_example") // CreateInventoryAdjustRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryAdjust(context.Background(), id).CreateInventoryAdjustRequest(createInventoryAdjustRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryAdjust``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryAdjust`: CreateInventoryAdjustResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryAdjust`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryAdjustRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createInventoryAdjustRequest** | **CreateInventoryAdjustRequest** |  | 

### Return type

**CreateInventoryAdjustResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryBulkArchive

> CreateInventoryBulkArchiveResponse CreateInventoryBulkArchive(ctx).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()

Bulk archive inventory items (soft).

### Example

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
    resp, r, err := apiClient.InventoryApi.CreateInventoryBulkArchive(context.Background()).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryBulkArchive``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryBulkArchive`: CreateInventoryBulkArchiveResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryBulkArchive`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryBulkArchiveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest** |  | 

### Return type

**CreateInventoryBulkArchiveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryBulkDelete

> CreateInventoryBulkDeleteResponse CreateInventoryBulkDelete(ctx).CreateInventoryBulkDeleteRequest(createInventoryBulkDeleteRequest).Execute()

Bulk delete inventory items (delinks listings).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryBulkDeleteRequest := *openapiclient.NewCreateInventoryBulkDeleteRequest([]string{"Ids_example"}) // CreateInventoryBulkDeleteRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryBulkDelete(context.Background()).CreateInventoryBulkDeleteRequest(createInventoryBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryBulkDelete``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryBulkDelete`: CreateInventoryBulkDeleteResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryBulkDelete`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryBulkDeleteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryBulkDeleteRequest** | **CreateInventoryBulkDeleteRequest** |  | 

### Return type

**CreateInventoryBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryBulkLabel

> CreateInventoryBulkLabelResponse CreateInventoryBulkLabel(ctx).CreateInventoryBulkLabelRequest(createInventoryBulkLabelRequest).Execute()

Bulk add/remove labels on inventory items.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryBulkLabelRequest := *openapiclient.NewCreateInventoryBulkLabelRequest([]string{"Ids_example"}) // CreateInventoryBulkLabelRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryBulkLabel(context.Background()).CreateInventoryBulkLabelRequest(createInventoryBulkLabelRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryBulkLabel``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryBulkLabel`: CreateInventoryBulkLabelResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryBulkLabel`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryBulkLabelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryBulkLabelRequest** | **CreateInventoryBulkLabelRequest** |  | 

### Return type

**CreateInventoryBulkLabelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryBulkQuantity

> CreateInventoryBulkQuantityResponse CreateInventoryBulkQuantity(ctx).Execute()

Set / add / subtract stock across many items, or set a stock per item; syncs live listings.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateInventoryBulkQuantity(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryBulkQuantity``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryBulkQuantity`: CreateInventoryBulkQuantityResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryBulkQuantity`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryBulkQuantityRequest struct via the builder pattern


### Return type

**CreateInventoryBulkQuantityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryBulkRestore

> CreateInventoryBulkRestoreResponse CreateInventoryBulkRestore(ctx).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()

Restore archived inventory items (status returns to active, or sold_out when no stock).

### Example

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
    resp, r, err := apiClient.InventoryApi.CreateInventoryBulkRestore(context.Background()).CreateSaleBulkDeleteRequest(createSaleBulkDeleteRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryBulkRestore``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryBulkRestore`: CreateInventoryBulkRestoreResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryBulkRestore`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryBulkRestoreRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest** |  | 

### Return type

**CreateInventoryBulkRestoreResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryCatalogMatchRefresh

> CreateInventoryCatalogMatchRefreshResponse CreateInventoryCatalogMatchRefresh(ctx, id).Execute()

Run catalog matching for one item now. An identifier (UPC, style code, catalogue number) that resolves to exactly one product links it; otherwise likely products are returned as suggestions to confirm.

### Example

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
    resp, r, err := apiClient.InventoryApi.CreateInventoryCatalogMatchRefresh(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryCatalogMatchRefresh``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryCatalogMatchRefresh`: CreateInventoryCatalogMatchRefreshResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryCatalogMatchRefresh`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryCatalogMatchRefreshRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateInventoryCatalogMatchRefreshResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryCsvExport

> string CreateInventoryCsvExport(ctx).CreateInventoryCsvExportRequest(createInventoryCsvExportRequest).Execute()

Export inventory as CSV. Round-trips back through csv/import.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryCsvExportRequest := *openapiclient.NewCreateInventoryCsvExportRequest() // CreateInventoryCsvExportRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryCsvExport(context.Background()).CreateInventoryCsvExportRequest(createInventoryCsvExportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryCsvExport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryCsvExport`: string
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryCsvExport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryCsvExportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryCsvExportRequest** | **CreateInventoryCsvExportRequest** |  | 

### Return type

**string**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: text/csv, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryCsvImport

> CreateInventoryCsvImportResponse CreateInventoryCsvImport(ctx).CreateInventoryCsvImportRequest(createInventoryCsvImportRequest).Execute()

Import a CSV. Rows whose sku matches an existing item update it; others are added. Pass dryRun to preview.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryCsvImportRequest := *openapiclient.NewCreateInventoryCsvImportRequest("Csv_example") // CreateInventoryCsvImportRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryCsvImport(context.Background()).CreateInventoryCsvImportRequest(createInventoryCsvImportRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryCsvImport``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryCsvImport`: CreateInventoryCsvImportResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryCsvImport`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryCsvImportRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryCsvImportRequest** | **CreateInventoryCsvImportRequest** |  | 

### Return type

**CreateInventoryCsvImportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryHoldRelease

> CreateInventoryHoldReleaseResponse CreateInventoryHoldRelease(ctx, holdId).CreateInventoryHoldReleaseRequest(createInventoryHoldReleaseRequest).Execute()

Release an inventory hold.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    holdId := "holdId_example" // string | 
    createInventoryHoldReleaseRequest := *openapiclient.NewCreateInventoryHoldReleaseRequest() // CreateInventoryHoldReleaseRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryHoldRelease(context.Background(), holdId).CreateInventoryHoldReleaseRequest(createInventoryHoldReleaseRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryHoldRelease``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryHoldRelease`: CreateInventoryHoldReleaseResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryHoldRelease`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**holdId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryHoldReleaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createInventoryHoldReleaseRequest** | **CreateInventoryHoldReleaseRequest** |  | 

### Return type

**CreateInventoryHoldReleaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryLabelPrint

> CreateInventoryLabelPrintResponse CreateInventoryLabelPrint(ctx).CreateInventoryLabelPrintRequest(createInventoryLabelPrintRequest).Execute()

Print inventory labels: SKU / QR labels for items, or bin labels for locations.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryLabelPrintRequest := *openapiclient.NewCreateInventoryLabelPrintRequest() // CreateInventoryLabelPrintRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryLabelPrint(context.Background()).CreateInventoryLabelPrintRequest(createInventoryLabelPrintRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryLabelPrint``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryLabelPrint`: CreateInventoryLabelPrintResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryLabelPrint`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryLabelPrintRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryLabelPrintRequest** | **CreateInventoryLabelPrintRequest** |  | 

### Return type

**CreateInventoryLabelPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryLabelRename

> UpdatedResponse CreateInventoryLabelRename(ctx).CreateListingTagRenameRequest(createListingTagRenameRequest).Execute()

Rename a label across every inventory item.

### Example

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
    resp, r, err := apiClient.InventoryApi.CreateInventoryLabelRename(context.Background()).CreateListingTagRenameRequest(createListingTagRenameRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryLabelRename``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryLabelRename`: UpdatedResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryLabelRename`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryLabelRenameRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingTagRenameRequest** | **CreateListingTagRenameRequest** |  | 

### Return type

**UpdatedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryMerge

> CreateInventoryMergeResponse CreateInventoryMerge(ctx).CreateInventoryMergeRequest(createInventoryMergeRequest).Execute()

Merge inventory items that are the same physical item into one (stock is not summed).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryMergeRequest := *openapiclient.NewCreateInventoryMergeRequest("KeepItemId_example", []string{"MergeItemIds_example"}) // CreateInventoryMergeRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryMerge(context.Background()).CreateInventoryMergeRequest(createInventoryMergeRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryMerge``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryMerge`: CreateInventoryMergeResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryMerge`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryMergeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryMergeRequest** | **CreateInventoryMergeRequest** |  | 

### Return type

**CreateInventoryMergeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryMove

> CreateInventoryMoveResponse CreateInventoryMove(ctx).CreateInventoryMoveRequest(createInventoryMoveRequest).Execute()

Move inventory items to a location.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryMoveRequest := *openapiclient.NewCreateInventoryMoveRequest("LocationId_example") // CreateInventoryMoveRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryMove(context.Background()).CreateInventoryMoveRequest(createInventoryMoveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryMove``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryMove`: CreateInventoryMoveResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryMove`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryMoveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryMoveRequest** | **CreateInventoryMoveRequest** |  | 

### Return type

**CreateInventoryMoveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryStockCountApply

> CreateInventoryStockCountApplyResponse CreateInventoryStockCountApply(ctx, id).CreateInventoryStockCountApplyRequest(createInventoryStockCountApplyRequest).Execute()

Apply a stock count as a recount.



### Example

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
    createInventoryStockCountApplyRequest := *openapiclient.NewCreateInventoryStockCountApplyRequest() // CreateInventoryStockCountApplyRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryStockCountApply(context.Background(), id).CreateInventoryStockCountApplyRequest(createInventoryStockCountApplyRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryStockCountApply``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryStockCountApply`: CreateInventoryStockCountApplyResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryStockCountApply`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryStockCountApplyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createInventoryStockCountApplyRequest** | **CreateInventoryStockCountApplyRequest** |  | 

### Return type

**CreateInventoryStockCountApplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryUnitIdentifier

> CreateInventoryUnitIdentifierResponse CreateInventoryUnitIdentifier(ctx, id).CreateInventoryUnitIdentifierRequest(createInventoryUnitIdentifierRequest).Execute()

Record a serial, IMEI, or licence key against an inventory item.



### Example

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
    createInventoryUnitIdentifierRequest := *openapiclient.NewCreateInventoryUnitIdentifierRequest("Value_example") // CreateInventoryUnitIdentifierRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryUnitIdentifier(context.Background(), id).CreateInventoryUnitIdentifierRequest(createInventoryUnitIdentifierRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryUnitIdentifier``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryUnitIdentifier`: CreateInventoryUnitIdentifierResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryUnitIdentifier`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryUnitIdentifierRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createInventoryUnitIdentifierRequest** | **CreateInventoryUnitIdentifierRequest** |  | 

### Return type

**CreateInventoryUnitIdentifierResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateInventoryUnitLookup

> CreateInventoryUnitLookupResponse CreateInventoryUnitLookup(ctx).CreateInventoryUnitLookupRequest(createInventoryUnitLookupRequest).Execute()

Find a unit by identifier, or by any scanned code.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createInventoryUnitLookupRequest := *openapiclient.NewCreateInventoryUnitLookupRequest() // CreateInventoryUnitLookupRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateInventoryUnitLookup(context.Background()).CreateInventoryUnitLookupRequest(createInventoryUnitLookupRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateInventoryUnitLookup``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateInventoryUnitLookup`: CreateInventoryUnitLookupResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateInventoryUnitLookup`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateInventoryUnitLookupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createInventoryUnitLookupRequest** | **CreateInventoryUnitLookupRequest** |  | 

### Return type

**CreateInventoryUnitLookupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateLocation

> LocationResponse CreateLocation(ctx).CreateLocationRequest(createLocationRequest).Execute()

Create an inventory location.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createLocationRequest := *openapiclient.NewCreateLocationRequest("Code_example") // CreateLocationRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateLocation(context.Background()).CreateLocationRequest(createLocationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateLocation``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateLocation`: LocationResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateLocation`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateLocationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLocationRequest** | **CreateLocationRequest** |  | 

### Return type

**LocationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateRestockOrder

> CreateRestockOrderResponse CreateRestockOrder(ctx).CreateRestockOrderRequest(createRestockOrderRequest).Execute()

Create a restock purchase order.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    createRestockOrderRequest := *openapiclient.NewCreateRestockOrderRequest([]openapiclient.CreateRestockOrderRequestLines{*openapiclient.NewCreateRestockOrderRequestLines(float32(123), float32(123))}, "SupplierName_example") // CreateRestockOrderRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateRestockOrder(context.Background()).CreateRestockOrderRequest(createRestockOrderRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateRestockOrder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateRestockOrder`: CreateRestockOrderResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateRestockOrder`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateRestockOrderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createRestockOrderRequest** | **CreateRestockOrderRequest** |  | 

### Return type

**CreateRestockOrderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateRestockOrderPayWithFunding

> CreateRestockOrderPayWithFundingResponse CreateRestockOrderPayWithFunding(ctx, id).CreateRestockOrderPayWithFundingRequest(createRestockOrderPayWithFundingRequest).Execute()

Pay a restock purchase order with Crossly Funding.



### Example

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
    createRestockOrderPayWithFundingRequest := *openapiclient.NewCreateRestockOrderPayWithFundingRequest(float32(123)) // CreateRestockOrderPayWithFundingRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateRestockOrderPayWithFunding(context.Background(), id).CreateRestockOrderPayWithFundingRequest(createRestockOrderPayWithFundingRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateRestockOrderPayWithFunding``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateRestockOrderPayWithFunding`: CreateRestockOrderPayWithFundingResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateRestockOrderPayWithFunding`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateRestockOrderPayWithFundingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createRestockOrderPayWithFundingRequest** | **CreateRestockOrderPayWithFundingRequest** |  | 

### Return type

**CreateRestockOrderPayWithFundingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateRestockOrderReceive

> CreateRestockOrderReceiveResponse CreateRestockOrderReceive(ctx, id).CreateRestockOrderReceiveRequest(createRestockOrderReceiveRequest).Execute()

Receive units of a restock purchase order into stock.



### Example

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
    createRestockOrderReceiveRequest := *openapiclient.NewCreateRestockOrderReceiveRequest([]openapiclient.CreateRestockOrderReceiveRequestLines{*openapiclient.NewCreateRestockOrderReceiveRequestLines("LineId_example", float32(123))}) // CreateRestockOrderReceiveRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateRestockOrderReceive(context.Background(), id).CreateRestockOrderReceiveRequest(createRestockOrderReceiveRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateRestockOrderReceive``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateRestockOrderReceive`: CreateRestockOrderReceiveResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateRestockOrderReceive`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateRestockOrderReceiveRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createRestockOrderReceiveRequest** | **CreateRestockOrderReceiveRequest** |  | 

### Return type

**CreateRestockOrderReceiveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialPropertyDeedLease

> CreateSpatialPropertyDeedLeaseResponse CreateSpatialPropertyDeedLease(ctx, id).Execute()

Offer your plot for lease.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialPropertyDeedLease(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialPropertyDeedLease``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialPropertyDeedLease`: CreateSpatialPropertyDeedLeaseResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialPropertyDeedLease`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialPropertyDeedLeaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialPropertyDeedLeaseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialPropertyDeedList

> CreateSpatialPropertyDeedListResponse CreateSpatialPropertyDeedList(ctx, id).Execute()

List your plot for resale.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialPropertyDeedList(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialPropertyDeedList``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialPropertyDeedList`: CreateSpatialPropertyDeedListResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialPropertyDeedList`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialPropertyDeedListRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialPropertyDeedListResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialPropertyDeedMaintenance

> CreateSpatialPropertyDeedMaintenanceResponse CreateSpatialPropertyDeedMaintenance(ctx, id).Execute()

Pay a plot's maintenance forward.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialPropertyDeedMaintenance(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialPropertyDeedMaintenance``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialPropertyDeedMaintenance`: CreateSpatialPropertyDeedMaintenanceResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialPropertyDeedMaintenance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialPropertyDeedMaintenanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialPropertyDeedMaintenanceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialPropertyLeaseAccept

> CreateWorldMarketPlotRentResponse CreateSpatialPropertyLeaseAccept(ctx, id).Execute()

Take a plot on lease.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialPropertyLeaseAccept(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialPropertyLeaseAccept``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialPropertyLeaseAccept`: CreateWorldMarketPlotRentResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialPropertyLeaseAccept`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialPropertyLeaseAcceptRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateWorldMarketPlotRentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialPropertyLeaseEnd

> CreateSpatialPropertyLeaseEndResponse CreateSpatialPropertyLeaseEnd(ctx, id).Execute()

End a lease (owner or tenant).



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialPropertyLeaseEnd(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialPropertyLeaseEnd``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialPropertyLeaseEnd`: CreateSpatialPropertyLeaseEndResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialPropertyLeaseEnd`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialPropertyLeaseEndRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialPropertyLeaseEndResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialPropertyLeaseRent

> CreateSpatialPropertyLeaseRentResponse CreateSpatialPropertyLeaseRent(ctx, id).Execute()

Pay rent forward.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialPropertyLeaseRent(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialPropertyLeaseRent``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialPropertyLeaseRent`: CreateSpatialPropertyLeaseRentResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialPropertyLeaseRent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialPropertyLeaseRentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialPropertyLeaseRentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialPropertyListingBuy

> CreateSpatialPropertyListingBuyResponse CreateSpatialPropertyListingBuy(ctx, id).Execute()

Buy a plot on the resale market, in CBX.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialPropertyListingBuy(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialPropertyListingBuy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialPropertyListingBuy`: CreateSpatialPropertyListingBuyResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialPropertyListingBuy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialPropertyListingBuyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialPropertyListingBuyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialPropertyListingCancel

> DeleteWorldJobShiftResponse CreateSpatialPropertyListingCancel(ctx, id).Execute()

Take your plot off the market.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialPropertyListingCancel(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialPropertyListingCancel``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialPropertyListingCancel`: DeleteWorldJobShiftResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialPropertyListingCancel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialPropertyListingCancelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteWorldJobShiftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialShopStaffPay

> CreateSpatialShopStaffPayResponse CreateSpatialShopStaffPay(ctx, grantId).Execute()

Pay a staff member's wage forward.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    grantId := "grantId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateSpatialShopStaffPay(context.Background(), grantId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialShopStaffPay``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialShopStaffPay`: CreateSpatialShopStaffPayResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialShopStaffPay`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**grantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialShopStaffPayRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialShopStaffPayResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialStreetClaim

> CreateSpatialStreetClaimResponse CreateSpatialStreetClaim(ctx, slug).Execute()

Put your shop on a street.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateSpatialStreetClaim(context.Background(), slug).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialStreetClaim``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialStreetClaim`: CreateSpatialStreetClaimResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialStreetClaim`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialStreetClaimRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialStreetClaimResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialStreetOwnedUpkeep

> CreateSpatialStreetOwnedUpkeepResponse CreateSpatialStreetOwnedUpkeep(ctx, id).Execute()

Pay a street's upkeep forward.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialStreetOwnedUpkeep(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialStreetOwnedUpkeep``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialStreetOwnedUpkeep`: CreateSpatialStreetOwnedUpkeepResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialStreetOwnedUpkeep`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialStreetOwnedUpkeepRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateSpatialStreetOwnedUpkeepResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialStreetPlotBuy

> CreateSpatialStreetPlotBuyResponse CreateSpatialStreetPlotBuy(ctx, slug, number).Execute()

Buy a vacant plot from Crossly, in CBX.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 
    number := "number_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.CreateSpatialStreetPlotBuy(context.Background(), slug, number).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialStreetPlotBuy``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialStreetPlotBuy`: CreateSpatialStreetPlotBuyResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialStreetPlotBuy`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 
**number** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialStreetPlotBuyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**CreateSpatialStreetPlotBuyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialStreetRequest

> SpatialStreetResponse CreateSpatialStreetRequest(ctx).Execute()

Ask to found a street.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialStreetRequest(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialStreetRequest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialStreetRequest`: SpatialStreetResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialStreetRequest`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialStreetRequestRequest struct via the builder pattern


### Return type

**SpatialStreetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## CreateSpatialStreetRequestFound

> SpatialStreetResponse CreateSpatialStreetRequestFound(ctx, id).Execute()

Found an approved street, in CBX.



### Example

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
    resp, r, err := apiClient.InventoryApi.CreateSpatialStreetRequestFound(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.CreateSpatialStreetRequestFound``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `CreateSpatialStreetRequestFound`: SpatialStreetResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.CreateSpatialStreetRequestFound`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateSpatialStreetRequestFoundRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**SpatialStreetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteInventory

> OkResponse DeleteInventory(ctx, id).Execute()

Soft-archive an inventory item.

### Example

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
    resp, r, err := apiClient.InventoryApi.DeleteInventory(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.DeleteInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteInventory`: OkResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.DeleteInventory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteInventoryRequest struct via the builder pattern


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


## DeleteLocation

> LocationResponse DeleteLocation(ctx, id).Execute()

Archive an inventory location.



### Example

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
    resp, r, err := apiClient.InventoryApi.DeleteLocation(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.DeleteLocation``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteLocation`: LocationResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.DeleteLocation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteLocationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**LocationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteRestockOrder

> DeleteWorldOutfitResponse DeleteRestockOrder(ctx, id).Execute()

Delete a draft restock purchase order.



### Example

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
    resp, r, err := apiClient.InventoryApi.DeleteRestockOrder(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.DeleteRestockOrder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteRestockOrder`: DeleteWorldOutfitResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.DeleteRestockOrder`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteRestockOrderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**DeleteWorldOutfitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## DeleteSpatialStreetPlot

> CreateWorldCrewLeaveResponse DeleteSpatialStreetPlot(ctx, slug).Execute()

Take your shop off a street.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.DeleteSpatialStreetPlot(context.Background(), slug).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.DeleteSpatialStreetPlot``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `DeleteSpatialStreetPlot`: CreateWorldCrewLeaveResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.DeleteSpatialStreetPlot`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteSpatialStreetPlotRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**CreateWorldCrewLeaveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetGameEventSummary

> GetGameEventSummaryResponse GetGameEventSummary(ctx, eventId).Execute()

The results of one of your metaverse events (a Branding event of type scavenger_hunt or pack_break): for a hunt -- status, place, coins and clues, players, finishers, winners (place, masked name, when) and the rewards paid or failed per kind; for a pack break -- status, whether it is live on the stage, spots, spots sold and hits revealed. 404 for an event that is not a World event of yours.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    eventId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetGameEventSummary(context.Background(), eventId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetGameEventSummary``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetGameEventSummary`: GetGameEventSummaryResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetGameEventSummary`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**eventId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetGameEventSummaryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetGameEventSummaryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetGameHuntBuild

> GetGameHuntBuildResponse GetGameHuntBuild(ctx, id).Execute()

One of your scavenger hunts as the in-world builder sees it: place, rules (days, time limit, hints, winners, ordered), rewards, the build document (coins and clue signs with positions), what still blocks publishing, and buildLink -- the Worlds app link that opens the builder. Read-only: coins are placed in the World.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetGameHuntBuild(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetGameHuntBuild``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetGameHuntBuild`: GetGameHuntBuildResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetGameHuntBuild`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetGameHuntBuildRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetGameHuntBuildResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetGameLeaderboard

> GetGameLeaderboardResponse GetGameLeaderboard(ctx).Execute()

Game leaderboards: for each of Price Guess (wins, then points), scavenger hunts (finished) and speed trades (won), the top ten this week (Monday 00:00 UTC on) under week and of all time under all -- rank, name, named, value and, for Price Guess, score. A name appears only for somebody who chose to be seen by name in Crossly World; everyone else is \"A player\" in their place.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetGameLeaderboard(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetGameLeaderboard``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetGameLeaderboard`: GetGameLeaderboardResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetGameLeaderboard`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetGameLeaderboardRequest struct via the builder pattern


### Return type

**GetGameLeaderboardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetHome

> GetHomeResponse GetHome(ctx, slug).Execute()

A home by its address, as you may see it: open homes to anybody, friends-only homes to mutual follows, locked homes to their owner. 404 when you may not enter.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetHome(context.Background(), slug).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetHome``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetHome`: GetHomeResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetHome`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetHomeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetHomeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetHomeMine

> GetHomeResponse GetHomeMine(ctx).Execute()

Your Crossly World home: its address, privacy (open / friends / locked), theme, the room, the layout (each piece with what it shows -- things you no longer own are left out at read time) and the guestbook. Made on first read.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetHomeMine(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetHomeMine``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetHomeMine`: GetHomeResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetHomeMine`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetHomeMineRequest struct via the builder pattern


### Return type

**GetHomeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventory

> GetInventoryResponse GetInventory(ctx, id).Execute()

Get one inventory item with platform listings.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventory(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventory`: GetInventoryResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetInventoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryAging

> GetInventoryAgingResponse GetInventoryAging(ctx).Execute()

Unsold stock by days since first listed (unlisted, 0-7, 7-30, 30-90, 90+), each bucket with items, units, known cost (items without a cost counted separately) and listed value.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryAging(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryAging``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryAging`: GetInventoryAgingResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryAging`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryAgingRequest struct via the builder pattern


### Return type

**GetInventoryAgingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryCatalogMatch

> GetInventoryCatalogMatchResponse GetInventoryCatalogMatch(ctx, id).Execute()

One inventory item's catalog binding (if confirmed) and its pending match suggestions.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryCatalogMatch(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryCatalogMatch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryCatalogMatch`: GetInventoryCatalogMatchResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryCatalogMatch`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryCatalogMatchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetInventoryCatalogMatchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryFacet

> GetListingFacetResponse GetInventoryFacet(ctx).Execute()

Distinct brands + categories across this user's inventory.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryFacet(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryFacet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryFacet`: GetListingFacetResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryFacet`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryFacetRequest struct via the builder pattern


### Return type

**GetListingFacetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryKit

> GetInventoryKitResponse GetInventoryKit(ctx, id).Execute()

Get an inventory kit's contents.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryKit(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryKit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryKit`: GetInventoryKitResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryKit`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryKitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetInventoryKitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryLabel

> GetInventoryLabelResponse GetInventoryLabel(ctx).Execute()

List every distinct label across this user's inventory.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryLabel(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryLabel``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryLabel`: GetInventoryLabelResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryLabel`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryLabelRequest struct via the builder pattern


### Return type

**GetInventoryLabelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryLabelPrintSetting

> GetInventoryLabelPrintSettingResponse GetInventoryLabelPrintSetting(ctx).Execute()

The store's default label template and fields, and every template.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryLabelPrintSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryLabelPrintSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryLabelPrintSetting`: GetInventoryLabelPrintSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryLabelPrintSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryLabelPrintSettingRequest struct via the builder pattern


### Return type

**GetInventoryLabelPrintSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryLabelStat

> GetInventoryLabelStatResponse GetInventoryLabelStat(ctx).Execute()

List distinct labels with usage counts + colors.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryLabelStat(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryLabelStat``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryLabelStat`: GetInventoryLabelStatResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryLabelStat`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryLabelStatRequest struct via the builder pattern


### Return type

**GetInventoryLabelStatResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventorySellThrough

> GetInventorySellThroughResponse GetInventorySellThrough(ctx).Start(start).End(end).Execute()

Cohort sell-through: of the items first listed in the window (default 30-60 days ago), the share sold within 30 days of listing, with n, immature items left out, and the change vs the previous window in percentage points (pp).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    start := "start_example" // string |  (optional)
    end := "end_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetInventorySellThrough(context.Background()).Start(start).End(end).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventorySellThrough``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventorySellThrough`: GetInventorySellThroughResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventorySellThrough`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetInventorySellThroughRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start** | **string** |  | 
 **end** | **string** |  | 

### Return type

**GetInventorySellThroughResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventorySkuExist

> GetListingSkuExistResponse GetInventorySkuExist(ctx).Sku(sku).Execute()

Check whether a SKU is already in use on this user's inventory.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventorySkuExist(context.Background()).Sku(sku).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventorySkuExist``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventorySkuExist`: GetListingSkuExistResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventorySkuExist`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetInventorySkuExistRequest struct via the builder pattern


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


## GetInventoryStale

> GetInventoryStaleResponse GetInventoryStale(ctx).Days(days).Page(page).PageSize(pageSize).Execute()

Stale listings: active listings live at least `days` (60, 90 default, or 180) since they first went live, oldest first, each with days listed, likes and known shelf cost in cents (null when unknown); the page carries the cost tied up in the whole set and how many have no known cost.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    days := float32(8.14) // float32 |  (optional)
    page := float32(8.14) // float32 |  (optional)
    pageSize := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetInventoryStale(context.Background()).Days(days).Page(page).PageSize(pageSize).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryStale``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryStale`: GetInventoryStaleResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryStale`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryStaleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **days** | **float32** |  | 
 **page** | **float32** |  | 
 **pageSize** | **float32** |  | 

### Return type

**GetInventoryStaleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryStockCount

> GetInventoryStockCountResponse GetInventoryStockCount(ctx, id).Execute()

Get a stock count with its lines.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryStockCount(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryStockCount``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryStockCount`: GetInventoryStockCountResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryStockCount`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryStockCountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetInventoryStockCountResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryStockCountVariance

> GetInventoryStockCountVarianceResponse GetInventoryStockCountVariance(ctx, id).Execute()

Get what a stock count found against the books.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetInventoryStockCountVariance(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryStockCountVariance``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryStockCountVariance`: GetInventoryStockCountVarianceResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryStockCountVariance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryStockCountVarianceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetInventoryStockCountVarianceResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetInventoryValueHistory

> GetInventoryValueHistoryResponse GetInventoryValueHistory(ctx).Days(days).Execute()

Cost and listed value of unsold stock over time, oldest first (one point per nightly snapshot).

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    days := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetInventoryValueHistory(context.Background()).Days(days).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetInventoryValueHistory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetInventoryValueHistory`: GetInventoryValueHistoryResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetInventoryValueHistory`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetInventoryValueHistoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **days** | **float32** |  | 

### Return type

**GetInventoryValueHistoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetLocationContent

> GetLocationContentResponse GetLocationContent(ctx, id).Execute()

Get what is stored in one inventory location.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetLocationContent(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetLocationContent``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetLocationContent`: GetLocationContentResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetLocationContent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLocationContentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetLocationContentResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetMainStage

> GetMainStageResponse GetMainStage(ctx).Execute()

The Crossly World Main Stage right now: the live show (title, kind, host lineup), the stream on its big screen while a lineup host is on air, how many people are there (it holds 64 per copy and opens copies as it fills) and what is on next.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetMainStage(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetMainStage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetMainStage`: GetMainStageResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetMainStage`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetMainStageRequest struct via the builder pattern


### Return type

**GetMainStageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetPetMine

> GetPetMineResponse GetPetMine(ctx).Execute()

Your Crossly World pets: every kind (cat, dog, slab bot) with whether you own it, when it was earned and the ways to earn it (a quest or a reputation level -- pets are never sold), plus the pet walking beside you and the one greeting visitors at your shop door.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetPetMine(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetPetMine``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetPetMine`: GetPetMineResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetPetMine`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetPetMineRequest struct via the builder pattern


### Return type

**GetPetMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetReputation

> GetReputationResponse GetReputation(ctx, profile).Execute()

Somebody's public reputation levels by their storefront handle: the level on each track and their nameplate badge. 404 for an unknown handle.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    profile := "profile_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetReputation(context.Background(), profile).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetReputation``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetReputation`: GetReputationResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetReputation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**profile** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetReputationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetReputationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetReputationMine

> GetReputationMineResponse GetReputationMine(ctx).Execute()

Your Crossly World reputation: four tracks (trader, collector, seller, host) with points, level, what each level has unlocked and the next unlock, and how the points were earned (recency-weighted; a lost dispute or a failed authentication costs points). Earned from real activity only; nothing buys a level.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetReputationMine(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetReputationMine``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetReputationMine`: GetReputationMineResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetReputationMine`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetReputationMineRequest struct via the builder pattern


### Return type

**GetReputationMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetRestockOrder

> GetRestockOrderResponse GetRestockOrder(ctx, id).Execute()

Get a restock purchase order with its lines and receipts.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetRestockOrder(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetRestockOrder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetRestockOrder`: GetRestockOrderResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetRestockOrder`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetRestockOrderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetRestockOrderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialAddress

> GetSpatialAddressResponse GetSpatialAddress(ctx, street, number).Execute()

The shop at an address.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    street := "street_example" // string | 
    number := "number_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetSpatialAddress(context.Background(), street, number).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialAddress``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialAddress`: GetSpatialAddressResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialAddress`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**street** | **string** |  | 
**number** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialAddressRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**GetSpatialAddressResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialAuctionPublic

> GetSpatialAuctionPublicResponse GetSpatialAuctionPublic(ctx, slug).Execute()

A shared saleroom, opened by its public share handle.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetSpatialAuctionPublic(context.Background(), slug).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialAuctionPublic``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialAuctionPublic`: GetSpatialAuctionPublicResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialAuctionPublic`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialAuctionPublicRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetSpatialAuctionPublicResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialAuctionRoom

> GetSpatialAuctionRoomResponse GetSpatialAuctionRoom(ctx, sceneId).Execute()

What the rostrum says in this room, right now.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    sceneId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetSpatialAuctionRoom(context.Background(), sceneId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialAuctionRoom``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialAuctionRoom`: GetSpatialAuctionRoomResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialAuctionRoom`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**sceneId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialAuctionRoomRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetSpatialAuctionRoomResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialEmote

> GetSpatialEmoteResponse GetSpatialEmote(ctx).Execute()

Your Crossly World emotes: every emote pack (unlocked or not, with the quest that unlocks it), your 8-slot emote wheel as stored and as it shows (labels, locks, ready dots), and the moments earned and not yet played.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetSpatialEmote(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialEmote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialEmote`: GetSpatialEmoteResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialEmote`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialEmoteRequest struct via the builder pattern


### Return type

**GetSpatialEmoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialEmployeeConfig

> GetSpatialEmployeeConfigResponse GetSpatialEmployeeConfig(ctx).SceneId(sceneId).Execute()

How the shop employee in one of your rooms is configured.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    sceneId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetSpatialEmployeeConfig(context.Background()).SceneId(sceneId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialEmployeeConfig``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialEmployeeConfig`: GetSpatialEmployeeConfigResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialEmployeeConfig`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialEmployeeConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sceneId** | **string** |  | 

### Return type

**GetSpatialEmployeeConfigResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialParty

> GetSpatialPartyResponse GetSpatialParty(ctx).Execute()

Your Crossly World party: party is null when you are in none, else its id, leader and up to 8 members (each with the place and copy they are in right now, or null), plus the invites it has out. invites lists the invites waiting for you.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetSpatialParty(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialParty``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialParty`: GetSpatialPartyResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialParty`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialPartyRequest struct via the builder pattern


### Return type

**GetSpatialPartyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialProperty

> GetSpatialPropertyResponse GetSpatialProperty(ctx).Execute()

Your plots and tenancies.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetSpatialProperty(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialProperty``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialProperty`: GetSpatialPropertyResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialProperty`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialPropertyRequest struct via the builder pattern


### Return type

**GetSpatialPropertyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialPublic

> GetSpatialPublicResponse GetSpatialPublic(ctx, slug).Execute()

A shared room, as a visitor sees it.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetSpatialPublic(context.Background(), slug).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialPublic``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialPublic`: GetSpatialPublicResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialPublic`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialPublicRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetSpatialPublicResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialScene

> GetSpatialSceneResponse GetSpatialScene(ctx, id).Execute()

A solved room: every item, where it sits, and why.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetSpatialScene(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialScene``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialScene`: GetSpatialSceneResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialScene`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialSceneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetSpatialSceneResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialSceneWarehouse

> GetSpatialSceneWarehouseResponse GetSpatialSceneWarehouse(ctx, id).Execute()

A warehouse room: your racks, where they stand, and what is on each.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetSpatialSceneWarehouse(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialSceneWarehouse``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialSceneWarehouse`: GetSpatialSceneWarehouseResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialSceneWarehouse`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialSceneWarehouseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetSpatialSceneWarehouseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialShopStaff

> GetSpatialShopStaffResponse GetSpatialShopStaff(ctx).Execute()

Your shop's staff and their wages.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetSpatialShopStaff(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialShopStaff``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialShopStaff`: GetSpatialShopStaffResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialShopStaff`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialShopStaffRequest struct via the builder pattern


### Return type

**GetSpatialShopStaffResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialStreet

> GetSpatialStreetResponse GetSpatialStreet(ctx, slug).Execute()

A street: every plot and the shop open on each.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetSpatialStreet(context.Background(), slug).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialStreet``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialStreet`: GetSpatialStreetResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialStreet`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialStreetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetSpatialStreetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialStreetFounding

> GetSpatialStreetFoundingResponse GetSpatialStreetFounding(ctx).Execute()

What founding a street costs.



### Example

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
    resp, r, err := apiClient.InventoryApi.GetSpatialStreetFounding(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialStreetFounding``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialStreetFounding`: GetSpatialStreetFoundingResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialStreetFounding`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialStreetFoundingRequest struct via the builder pattern


### Return type

**GetSpatialStreetFoundingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetSpatialStreetPlotQuote

> GetSpatialStreetPlotQuoteResponse GetSpatialStreetPlotQuote(ctx, slug, number).Execute()

What a plot costs.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 
    number := "number_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetSpatialStreetPlotQuote(context.Background(), slug, number).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetSpatialStreetPlotQuote``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetSpatialStreetPlotQuote`: GetSpatialStreetPlotQuoteResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetSpatialStreetPlotQuote`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 
**number** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSpatialStreetPlotQuoteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

**GetSpatialStreetPlotQuoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetWorldPulse

> GetWorldPulseResponse GetWorldPulse(ctx).Execute()

Crossly World's pulse, aggregated with no people in it: the public world shops that made a sale today (slugs only -- never counts, amounts or buyers), the times the world's shops passed each sales milestone today (each fires a fireworks show), and what Crossly Cares took in this month against the Commons fountain's mark.

### Example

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
    resp, r, err := apiClient.InventoryApi.GetWorldPulse(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetWorldPulse``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetWorldPulse`: GetWorldPulseResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetWorldPulse`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorldPulseRequest struct via the builder pattern


### Return type

**GetWorldPulseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetWorldRoomFunnel

> GetWorldRoomFunnelResponse GetWorldRoomFunnel(ctx, sceneId).Days(days).Execute()

Your room's funnel over the last `days` (1-35, default 30): visitors (people, once a day), looks, items opened, checkouts started from the room, paid sales and revenueCents. Sales count only lines the room itself put in a cart.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    sceneId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
    days := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetWorldRoomFunnel(context.Background(), sceneId).Days(days).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetWorldRoomFunnel``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetWorldRoomFunnel`: GetWorldRoomFunnelResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetWorldRoomFunnel`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**sceneId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorldRoomFunnelRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **days** | **int32** |  | 

### Return type

**GetWorldRoomFunnelResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetWorldShelf

> GetWorldShelfResponse GetWorldShelf(ctx, listingSlug).Execute()

Where a Crossly listing sits on a shelf in a public room right now (roomSlug, roomName, itemId), or data:null when it is in no room.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    listingSlug := "listingSlug_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetWorldShelf(context.Background(), listingSlug).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetWorldShelf``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetWorldShelf`: GetWorldShelfResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetWorldShelf`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**listingSlug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorldShelfRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetWorldShelfResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## GetWorldSkusCheapest

> GetWorldSkusCheapestResponse GetWorldSkusCheapest(ctx, skuId).Execute()

The cheapest copy of a catalogue piece for sale on Crossly now, matched by the catalogue id (listingSlug, priceCents, and the room and item when it stands on a shelf), or data:null.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    skuId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.GetWorldSkusCheapest(context.Background(), skuId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.GetWorldSkusCheapest``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `GetWorldSkusCheapest`: GetWorldSkusCheapestResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.GetWorldSkusCheapest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**skuId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorldSkusCheapestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**GetWorldSkusCheapestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListCatalogMatches

> ListCatalogMatchesResponse ListCatalogMatches(ctx).Limit(limit).Before(before).Execute()

Pending catalog-match suggestions: inventory items that look like a catalog product, awaiting your confirm.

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
    limit := int32(56) // int32 |  (optional)
    before := time.Now() // time.Time | Keyset cursor: createdAt of the last row seen. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListCatalogMatches(context.Background()).Limit(limit).Before(before).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListCatalogMatches``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListCatalogMatches`: ListCatalogMatchesResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListCatalogMatches`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListCatalogMatchesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int32** |  | 
 **before** | **time.Time** | Keyset cursor: createdAt of the last row seen. | 

### Return type

**ListCatalogMatchesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListFestivals

> ListFestivalsResponse ListFestivals(ctx).Execute()

Live and upcoming Crossly World festivals, soonest first: a weekend when every street wears one decor and the festival quest line (limited pins) counts. meta.live is the festival on now, if any.

### Example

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
    resp, r, err := apiClient.InventoryApi.ListFestivals(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListFestivals``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListFestivals`: ListFestivalsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListFestivals`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListFestivalsRequest struct via the builder pattern


### Return type

**ListFestivalsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListGameBreakUpcoming

> ListGameBreakUpcomingResponse ListGameBreakUpcoming(ctx).Execute()

Pack breaks staged on shop stages in Crossly World, live first then soonest: the break, its shop, start time, spots (taken or not, buyer masked), hits revealed so far, and buyUrl -- the break's page on crossly.net, the only place a spot is bought (null once every spot has sold).

### Example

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
    resp, r, err := apiClient.InventoryApi.ListGameBreakUpcoming(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListGameBreakUpcoming``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListGameBreakUpcoming`: ListGameBreakUpcomingResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListGameBreakUpcoming`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListGameBreakUpcomingRequest struct via the builder pattern


### Return type

**ListGameBreakUpcomingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListGameHuntMine

> ListGameHuntMineResponse ListGameHuntMine(ctx).Execute()

Your scavenger hunts (spec WD6: made from Branding events, built in Crossly World), newest first: title, place slug, the event it belongs to (eventId), your discount code if it rewards one, whether it is a draft (not yet built and published), live or ended, its coins, and how many people finished.

### Example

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
    resp, r, err := apiClient.InventoryApi.ListGameHuntMine(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListGameHuntMine``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListGameHuntMine`: ListGameHuntMineResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListGameHuntMine`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListGameHuntMineRequest struct via the builder pattern


### Return type

**ListGameHuntMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListGameHunts

> ListGameHuntsResponse ListGameHunts(ctx).Place(place).Execute()

Scavenger hunts running now in Crossly World shops and pop-up stalls, ending soonest first: title, shop (name and slug -- for a hunt at a stall, the street slug, with stall.bookingId set), how many tokens, what finishing unlocks (\"10% off\" -- never the code), when it ends and how many people have finished. Optional place filters to one shop or street slug.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    place := "place_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListGameHunts(context.Background()).Place(place).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListGameHunts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListGameHunts`: ListGameHuntsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListGameHunts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListGameHuntsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **place** | **string** |  | 

### Return type

**ListGameHuntsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListGameResultMine

> ListGameResultMineResponse ListGameResultMine(ctx).Execute()

Your market-game results, newest first: game (price_guess, price_guess_solo, hunt, speed_trade, break_host), the round/hunt/trade/break id, score, whether you won, Bucks prize in cents (0 while prizes are pins only) and detail. meta.unlocks lists the hunt coupons you earned (with their codes); meta.hits the break hits pulled for spots you bought, with the order each ships with.

### Example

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
    resp, r, err := apiClient.InventoryApi.ListGameResultMine(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListGameResultMine``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListGameResultMine`: ListGameResultMineResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListGameResultMine`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListGameResultMineRequest struct via the builder pattern


### Return type

**ListGameResultMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListHomeMineBuilders

> ListHomeMineBuildersResponse ListHomeMineBuilders(ctx).Execute()

Your co-builders: friends you let rearrange your home in the world (move, turn, take out your things, add free furniture; never your bought pieces). Each: userId, name, friends (false once the friendship ended: listed but powerless).

### Example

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
    resp, r, err := apiClient.InventoryApi.ListHomeMineBuilders(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListHomeMineBuilders``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListHomeMineBuilders`: ListHomeMineBuildersResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListHomeMineBuilders`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListHomeMineBuildersRequest struct via the builder pattern


### Return type

**ListHomeMineBuildersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListHomeOfTheWeek

> ListHomeOfTheWeekResponse ListHomeOfTheWeek(ctx).Execute()

Home of the week: open homes by how many different people signed their guestbook in the last 7 days, most first.

### Example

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
    resp, r, err := apiClient.InventoryApi.ListHomeOfTheWeek(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListHomeOfTheWeek``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListHomeOfTheWeek`: ListHomeOfTheWeekResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListHomeOfTheWeek`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListHomeOfTheWeekRequest struct via the builder pattern


### Return type

**ListHomeOfTheWeekResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventory

> ListInventoryResponse ListInventory(ctx).Page(page).Limit(limit).Search(search).Status(status).Kind(kind).Platforms(platforms).PlatformMode(platformMode).Kits(kits).Assignee(assignee).Sku(sku).UpdatedSince(updatedSince).Execute()

List inventory items.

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
    search := "search_example" // string |  (optional)
    status := "status_example" // string |  (optional)
    kind := "kind_example" // string | Physical goods or Web3 assets (NFTs). Omit for both. (optional)
    platforms := "platforms_example" // string | Comma-separated marketplaces, e.g. \"ebay,vinted\". Items live (an active listing) on any of them. (optional)
    platformMode := "platformMode_example" // string | \"not_listed\" inverts `platforms`: items live on none of them. Default \"listed\". (optional)
    kits := "kits_example" // string | \"true\" = only kits (items made of other items), \"false\" = only plain items. Omit for both. (optional)
    assignee := "assignee_example" // string | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id. (optional)
    sku := "sku_example" // string | Exact SKU match: look up the row a supplier product maps to. (optional)
    updatedSince := time.Now() // time.Time | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListInventory(context.Background()).Page(page).Limit(limit).Search(search).Status(status).Kind(kind).Platforms(platforms).PlatformMode(platformMode).Kits(kits).Assignee(assignee).Sku(sku).UpdatedSince(updatedSince).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventory`: ListInventoryResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventory`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int32** |  | [default to 1]
 **limit** | **int32** |  | [default to 25]
 **search** | **string** |  | 
 **status** | **string** |  | 
 **kind** | **string** | Physical goods or Web3 assets (NFTs). Omit for both. | 
 **platforms** | **string** | Comma-separated marketplaces, e.g. \&quot;ebay,vinted\&quot;. Items live (an active listing) on any of them. | 
 **platformMode** | **string** | \&quot;not_listed\&quot; inverts &#x60;platforms&#x60;: items live on none of them. Default \&quot;listed\&quot;. | 
 **kits** | **string** | \&quot;true\&quot; &#x3D; only kits (items made of other items), \&quot;false\&quot; &#x3D; only plain items. Omit for both. | 
 **assignee** | **string** | Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | 
 **sku** | **string** | Exact SKU match: look up the row a supplier product maps to. | 
 **updatedSince** | **time.Time** | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. | 

### Return type

**ListInventoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventoryActivity

> ListInventoryActivityResponse ListInventoryActivity(ctx, id).Limit(limit).Execute()

Activity log for an inventory item (created/sold/edited/etc.).

### Example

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
    limit := int32(56) // int32 |  (optional) (default to 50)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListInventoryActivity(context.Background(), id).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventoryActivity``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventoryActivity`: ListInventoryActivityResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventoryActivity`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryActivityRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int32** |  | [default to 50]

### Return type

**ListInventoryActivityResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventoryAdjustments

> ListInventoryAdjustmentsResponse ListInventoryAdjustments(ctx).Reason(reason).From(from).To(to).ItemId(itemId).Limit(limit).Before(before).Execute()

List stock adjustments (the adjustments ledger).



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    reason := "reason_example" // string |  (optional)
    from := "from_example" // string |  (optional)
    to := "to_example" // string |  (optional)
    itemId := "itemId_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)
    before := "before_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListInventoryAdjustments(context.Background()).Reason(reason).From(from).To(to).ItemId(itemId).Limit(limit).Before(before).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventoryAdjustments``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventoryAdjustments`: ListInventoryAdjustmentsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventoryAdjustments`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryAdjustmentsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **reason** | **string** |  | 
 **from** | **string** |  | 
 **to** | **string** |  | 
 **itemId** | **string** |  | 
 **limit** | **float32** |  | 
 **before** | **string** |  | 

### Return type

**ListInventoryAdjustmentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventoryHoldIssues

> ListInventoryHoldIssuesResponse ListInventoryHoldIssues(ctx).Execute()

List the stock problems the holds ledger finds.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListInventoryHoldIssues(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventoryHoldIssues``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventoryHoldIssues`: ListInventoryHoldIssuesResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventoryHoldIssues`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryHoldIssuesRequest struct via the builder pattern


### Return type

**ListInventoryHoldIssuesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventoryHolds

> ListInventoryHoldsResponse ListInventoryHolds(ctx, id).History(history).Execute()

List the holds on an inventory item.



### Example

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
    history := true // bool |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListInventoryHolds(context.Background(), id).History(history).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventoryHolds``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventoryHolds`: ListInventoryHoldsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventoryHolds`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryHoldsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **history** | **bool** |  | 

### Return type

**ListInventoryHoldsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventoryIds

> ListListingIdsResponse ListInventoryIds(ctx).Status(status).Search(search).Category(category).Platform(platform).Labels(labels).Kind(kind).Assignee(assignee).Execute()

Filter inventory → return matching id list.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    status := "status_example" // string | Exact inventory status (e.g. active, archived). (optional)
    search := "search_example" // string | Matches the title or brand (case-insensitive substring). (optional)
    category := "category_example" // string | Top-level category of a listing the item is on (category.main). (optional)
    platform := "platform_example" // string | Only items with a platform listing on this platform. (optional)
    labels := "labels_example" // string | Comma-separated labels; an item needs at least one of them. (optional)
    kind := "kind_example" // string | 'physical' or 'web3' (NFTs). Omit, or any other value, for both. (optional)
    assignee := "assignee_example" // string | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListInventoryIds(context.Background()).Status(status).Search(search).Category(category).Platform(platform).Labels(labels).Kind(kind).Assignee(assignee).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventoryIds``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventoryIds`: ListListingIdsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventoryIds`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryIdsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** | Exact inventory status (e.g. active, archived). | 
 **search** | **string** | Matches the title or brand (case-insensitive substring). | 
 **category** | **string** | Top-level category of a listing the item is on (category.main). | 
 **platform** | **string** | Only items with a platform listing on this platform. | 
 **labels** | **string** | Comma-separated labels; an item needs at least one of them. | 
 **kind** | **string** | &#39;physical&#39; or &#39;web3&#39; (NFTs). Omit, or any other value, for both. | 
 **assignee** | **string** | Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | 

### Return type

**ListListingIdsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventoryReorder

> ListInventoryReorderResponse ListInventoryReorder(ctx).Limit(limit).Execute()

List items due a restock (at or below their reorder point).



### Example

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
    resp, r, err := apiClient.InventoryApi.ListInventoryReorder(context.Background()).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventoryReorder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventoryReorder`: ListInventoryReorderResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventoryReorder`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryReorderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **float32** |  | 

### Return type

**ListInventoryReorderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventoryStockCounts

> ListInventoryStockCountsResponse ListInventoryStockCounts(ctx).Status(status).Limit(limit).Execute()

List stock counts.



### Example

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

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListInventoryStockCounts(context.Background()).Status(status).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventoryStockCounts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventoryStockCounts`: ListInventoryStockCountsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventoryStockCounts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryStockCountsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** |  | 
 **limit** | **float32** |  | 

### Return type

**ListInventoryStockCountsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListInventoryUnits

> ListInventoryUnitsResponse ListInventoryUnits(ctx, id).Execute()

List the individually identified units of an inventory item.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListInventoryUnits(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListInventoryUnits``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListInventoryUnits`: ListInventoryUnitsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListInventoryUnits`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListInventoryUnitsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListInventoryUnitsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListJobAppraisals

> ListJobAppraisalsResponse ListJobAppraisals(ctx).Category(category).Limit(limit).Execute()

Open price checks appraisers can answer (Collector level 3+ holding 3+ pieces in the category), newest first, optionally one market category. Each has its bounty; meta.payOn says whether bounties are paid yet.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    category := "category_example" // string |  (optional)
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListJobAppraisals(context.Background()).Category(category).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListJobAppraisals``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListJobAppraisals`: ListJobAppraisalsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListJobAppraisals`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListJobAppraisalsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category** | **string** |  | 
 **limit** | **int32** |  | 

### Return type

**ListJobAppraisalsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListJobShifts

> ListJobShiftsResponse ListJobShifts(ctx).Limit(limit).Execute()

Open shifts on the Crossly World Jobs board, soonest first: shop staff shifts in boutiques and grading-desk helper shifts, each with its window, place and pay. meta.payOn says whether Crossly is paying jobs yet.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    limit := int32(56) // int32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListJobShifts(context.Background()).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListJobShifts``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListJobShifts`: ListJobShiftsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListJobShifts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListJobShiftsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int32** |  | 

### Return type

**ListJobShiftsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListLocations

> ListLocationsResponse ListLocations(ctx).Archived(archived).Execute()

List the store's inventory locations (warehouses, zones, shelves, bins).



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    archived := true // bool | true = archived locations too. (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListLocations(context.Background()).Archived(archived).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListLocations``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListLocations`: ListLocationsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListLocations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListLocationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **archived** | **bool** | true &#x3D; archived locations too. | 

### Return type

**ListLocationsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListMainStageEvents

> ListMainStageEventsResponse ListMainStageEvents(ctx).Execute()

Live and upcoming Main Stage events, soonest first: brand launches, creator meetups, talks, live sales and festival shows, each with its window and host lineup.

### Example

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
    resp, r, err := apiClient.InventoryApi.ListMainStageEvents(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListMainStageEvents``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListMainStageEvents`: ListMainStageEventsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListMainStageEvents`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListMainStageEventsRequest struct via the builder pattern


### Return type

**ListMainStageEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListRestockOrders

> ListRestockOrdersResponse ListRestockOrders(ctx).Status(status).Limit(limit).Execute()

List restock purchase orders.



### Example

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

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListRestockOrders(context.Background()).Status(status).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListRestockOrders``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListRestockOrders`: ListRestockOrdersResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListRestockOrders`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListRestockOrdersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string** |  | 
 **limit** | **float32** |  | 

### Return type

**ListRestockOrdersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialAuctionRoomLots

> ListSpatialAuctionRoomLotsResponse ListSpatialAuctionRoomLots(ctx, sceneId).Execute()

The catalogue: every lot in the session this room is hosting.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    sceneId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListSpatialAuctionRoomLots(context.Background(), sceneId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialAuctionRoomLots``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialAuctionRoomLots`: ListSpatialAuctionRoomLotsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialAuctionRoomLots`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**sceneId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialAuctionRoomLotsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListSpatialAuctionRoomLotsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialAuctionRooms

> ListSpatialAuctionRoomsResponse ListSpatialAuctionRooms(ctx).Execute()

Rooms of yours that are hosting an auction.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialAuctionRooms(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialAuctionRooms``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialAuctionRooms`: ListSpatialAuctionRoomsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialAuctionRooms`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialAuctionRoomsRequest struct via the builder pattern


### Return type

**ListSpatialAuctionRoomsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialDeedListings

> ListSpatialDeedListingsResponse ListSpatialDeedListings(ctx).Execute()

Plots for resale.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialDeedListings(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialDeedListings``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialDeedListings`: ListSpatialDeedListingsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialDeedListings`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialDeedListingsRequest struct via the builder pattern


### Return type

**ListSpatialDeedListingsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialEmployeeSessions

> ListSpatialEmployeeSessionsResponse ListSpatialEmployeeSessions(ctx).Since(since).Until(until).SceneId(sceneId).UnpaidOnly(unpaidOnly).Page(page).Limit(limit).Execute()

The itemised bill: one row per customer-conversation.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    since := "since_example" // string |  (optional)
    until := "until_example" // string |  (optional)
    sceneId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
    unpaidOnly := true // bool |  (optional) (default to false)
    page := int32(56) // int32 |  (optional) (default to 1)
    limit := int32(56) // int32 |  (optional) (default to 25)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListSpatialEmployeeSessions(context.Background()).Since(since).Until(until).SceneId(sceneId).UnpaidOnly(unpaidOnly).Page(page).Limit(limit).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialEmployeeSessions``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialEmployeeSessions`: ListSpatialEmployeeSessionsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialEmployeeSessions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialEmployeeSessionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **string** |  | 
 **until** | **string** |  | 
 **sceneId** | **string** |  | 
 **unpaidOnly** | **bool** |  | [default to false]
 **page** | **int32** |  | [default to 1]
 **limit** | **int32** |  | [default to 25]

### Return type

**ListSpatialEmployeeSessionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialEmployeeUsage

> ListSpatialEmployeeUsageResponse ListSpatialEmployeeUsage(ctx).Since(since).Until(until).SceneId(sceneId).Execute()

What your shop employees cost over a period, per room.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    since := "since_example" // string |  (optional)
    until := "until_example" // string |  (optional)
    sceneId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListSpatialEmployeeUsage(context.Background()).Since(since).Until(until).SceneId(sceneId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialEmployeeUsage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialEmployeeUsage`: ListSpatialEmployeeUsageResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialEmployeeUsage`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialEmployeeUsageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **string** |  | 
 **until** | **string** |  | 
 **sceneId** | **string** |  | 

### Return type

**ListSpatialEmployeeUsageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialMoments

> ListSpatialMomentsResponse ListSpatialMoments(ctx).Limit(limit).Ready(ready).Execute()

Your moment emotes, newest first: unbox (a Crossly purchase delivered), slab_flip (a card graded through Crossly Grading), handshake (a trade-table shake settled). Each plays once in a room; playedAt is null until then. ready=true lists only the unplayed ones.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    limit := int32(56) // int32 |  (optional)
    ready := "ready_example" // string |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListSpatialMoments(context.Background()).Limit(limit).Ready(ready).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialMoments``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialMoments`: ListSpatialMomentsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialMoments`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialMomentsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int32** |  | 
 **ready** | **string** |  | 

### Return type

**ListSpatialMomentsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialPartyWishlist

> CreateWorldPartyWishlistResponse ListSpatialPartyWishlist(ctx).Execute()

Your party's shared wishlist, newest first: each listing (title, price in cents, image, shop slug while it is live), who added it, and every member's thumb up or down with the totals. Empty when you are in no party.

### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialPartyWishlist(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialPartyWishlist``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialPartyWishlist`: CreateWorldPartyWishlistResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialPartyWishlist`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialPartyWishlistRequest struct via the builder pattern


### Return type

**CreateWorldPartyWishlistResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialPublic

> ListSpatialPublicResponse ListSpatialPublic(ctx).Execute()

Public rooms anyone can walk into.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialPublic(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialPublic``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialPublic`: ListSpatialPublicResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialPublic`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialPublicRequest struct via the builder pattern


### Return type

**ListSpatialPublicResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialPublicOffers

> ListSpatialPublicOffersResponse ListSpatialPublicOffers(ctx, slug).Execute()

What is for sale in a shared room.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    slug := "slug_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListSpatialPublicOffers(context.Background(), slug).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialPublicOffers``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialPublicOffers`: ListSpatialPublicOffersResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialPublicOffers`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**slug** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialPublicOffersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListSpatialPublicOffersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialSceneMovements

> ListSpatialSceneMovementsResponse ListSpatialSceneMovements(ctx, id).Execute()

Stock movements in a room over a time window.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialSceneMovements(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialSceneMovements``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialSceneMovements`: ListSpatialSceneMovementsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialSceneMovements`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialSceneMovementsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListSpatialSceneMovementsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialScenes

> ListSpatialScenesResponse ListSpatialScenes(ctx).Execute()

The rooms this account has.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialScenes(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialScenes``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialScenes`: ListSpatialScenesResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialScenes`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialScenesRequest struct via the builder pattern


### Return type

**ListSpatialScenesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialShopAddresses

> ListSpatialShopAddressesResponse ListSpatialShopAddresses(ctx).Execute()

Your shop's addresses.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialShopAddresses(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialShopAddresses``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialShopAddresses`: ListSpatialShopAddressesResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialShopAddresses`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialShopAddressesRequest struct via the builder pattern


### Return type

**ListSpatialShopAddressesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialStaffing

> ListSpatialStaffingResponse ListSpatialStaffing(ctx).Execute()

Shops you work in.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialStaffing(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialStaffing``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialStaffing`: ListSpatialStaffingResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialStaffing`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialStaffingRequest struct via the builder pattern


### Return type

**ListSpatialStaffingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialStreetMine

> ListSpatialStreetMineResponse ListSpatialStreetMine(ctx).Execute()

Streets your store holds.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialStreetMine(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialStreetMine``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialStreetMine`: ListSpatialStreetMineResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialStreetMine`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialStreetMineRequest struct via the builder pattern


### Return type

**ListSpatialStreetMineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListSpatialStreets

> ListSpatialStreetsResponse ListSpatialStreets(ctx).Execute()

Every street in the world.



### Example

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
    resp, r, err := apiClient.InventoryApi.ListSpatialStreets(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListSpatialStreets``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListSpatialStreets`: ListSpatialStreetsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListSpatialStreets`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListSpatialStreetsRequest struct via the builder pattern


### Return type

**ListSpatialStreetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListWorldBlocks

> ListWorldBlocksResponse ListWorldBlocks(ctx).Execute()

The people you blocked in Crossly World, as you saw them (label, never the account behind a pseudonym), oldest first. Blocks are made in a room, on the person.

### Example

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
    resp, r, err := apiClient.InventoryApi.ListWorldBlocks(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListWorldBlocks``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListWorldBlocks`: ListWorldBlocksResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListWorldBlocks`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiListWorldBlocksRequest struct via the builder pattern


### Return type

**ListWorldBlocksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListWorldItemSearch

> ListWorldItemSearchResponse ListWorldItemSearch(ctx).Q(q).Execute()

Find an item on a shelf anywhere in Crossly World: what public rooms have for sale now, by title or catalogue name (q, 2+ characters). Each hit names the room (roomSlug) and the item (itemId); /c/<roomSlug>?item=<itemId> opens it there.

### Example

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

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListWorldItemSearch(context.Background()).Q(q).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListWorldItemSearch``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListWorldItemSearch`: ListWorldItemSearchResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListWorldItemSearch`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListWorldItemSearchRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 

### Return type

**ListWorldItemSearchResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## ListWorldRoomWants

> ListWorldRoomWantsResponse ListWorldRoomWants(ctx, sceneId).Execute()

Items your room shows but does not sell that visitors said they would buy (\"I'd buy this\"), most wanted first: itemId and how many people.

### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    sceneId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.ListWorldRoomWants(context.Background(), sceneId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.ListWorldRoomWants``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `ListWorldRoomWants`: ListWorldRoomWantsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.ListWorldRoomWants`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**sceneId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListWorldRoomWantsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**ListWorldRoomWantsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## SearchInventoryUnits

> SearchInventoryUnitsResponse SearchInventoryUnits(ctx).Q(q).Status(status).LocationId(locationId).ItemId(itemId).Limit(limit).Offset(offset).Execute()

Search the identified units of your store (serials, IMEIs) across every item.



### Example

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
    locationId := "locationId_example" // string |  (optional)
    itemId := "itemId_example" // string |  (optional)
    limit := float32(8.14) // float32 |  (optional)
    offset := float32(8.14) // float32 |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.SearchInventoryUnits(context.Background()).Q(q).Status(status).LocationId(locationId).ItemId(itemId).Limit(limit).Offset(offset).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.SearchInventoryUnits``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `SearchInventoryUnits`: SearchInventoryUnitsResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.SearchInventoryUnits`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchInventoryUnitsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string** |  | 
 **status** | **string** |  | 
 **locationId** | **string** |  | 
 **itemId** | **string** |  | 
 **limit** | **float32** |  | 
 **offset** | **float32** |  | 

### Return type

**SearchInventoryUnitsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateInventory

> CreateInventoryResponse UpdateInventory(ctx, id).UpdateInventoryRequest(updateInventoryRequest).Execute()

Update an inventory item (partial).

### Example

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
    updateInventoryRequest := *openapiclient.NewUpdateInventoryRequest() // UpdateInventoryRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.UpdateInventory(context.Background(), id).UpdateInventoryRequest(updateInventoryRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateInventory``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateInventory`: CreateInventoryResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateInventory`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateInventoryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateInventoryRequest** | **UpdateInventoryRequest** |  | 

### Return type

**CreateInventoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateInventoryAssignee

> UpdateOrderAssigneeResponse UpdateInventoryAssignee(ctx).Execute()

Assign many inventory items to a teammate, round robin across several, or unassign them (null).

### Example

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
    resp, r, err := apiClient.InventoryApi.UpdateInventoryAssignee(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateInventoryAssignee``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateInventoryAssignee`: UpdateOrderAssigneeResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateInventoryAssignee`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateInventoryAssigneeRequest struct via the builder pattern


### Return type

**UpdateOrderAssigneeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateInventoryAssigneeById

> UpdateOrderAssigneeByIdResponse UpdateInventoryAssigneeById(ctx, id).Execute()

Assign one inventory item to a teammate, or unassign it (null).

### Example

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
    resp, r, err := apiClient.InventoryApi.UpdateInventoryAssigneeById(context.Background(), id).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateInventoryAssigneeById``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateInventoryAssigneeById`: UpdateOrderAssigneeByIdResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateInventoryAssigneeById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateInventoryAssigneeByIdRequest struct via the builder pattern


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


## UpdateInventoryKit

> UpdateInventoryKitResponse UpdateInventoryKit(ctx, id).UpdateInventoryKitRequest(updateInventoryKitRequest).Execute()

Set an inventory kit's contents.



### Example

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
    updateInventoryKitRequest := *openapiclient.NewUpdateInventoryKitRequest([]openapiclient.UpdateInventoryKitRequestComponents{*openapiclient.NewUpdateInventoryKitRequestComponents("ComponentItemId_example", float32(123))}) // UpdateInventoryKitRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.UpdateInventoryKit(context.Background(), id).UpdateInventoryKitRequest(updateInventoryKitRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateInventoryKit``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateInventoryKit`: UpdateInventoryKitResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateInventoryKit`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateInventoryKitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateInventoryKitRequest** | **UpdateInventoryKitRequest** |  | 

### Return type

**UpdateInventoryKitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateInventoryLabelPrintSetting

> GetInventoryLabelPrintSettingResponse UpdateInventoryLabelPrintSetting(ctx).Execute()

Set the store's default label template and fields.



### Example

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
    resp, r, err := apiClient.InventoryApi.UpdateInventoryLabelPrintSetting(context.Background()).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateInventoryLabelPrintSetting``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateInventoryLabelPrintSetting`: GetInventoryLabelPrintSettingResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateInventoryLabelPrintSetting`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateInventoryLabelPrintSettingRequest struct via the builder pattern


### Return type

**GetInventoryLabelPrintSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateLocation

> LocationResponse UpdateLocation(ctx, id).UpdateLocationRequest(updateLocationRequest).Execute()

Change an inventory location.



### Example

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
    updateLocationRequest := *openapiclient.NewUpdateLocationRequest() // UpdateLocationRequest | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.UpdateLocation(context.Background(), id).UpdateLocationRequest(updateLocationRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateLocation``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateLocation`: LocationResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateLocation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateLocationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateLocationRequest** | **UpdateLocationRequest** |  | 

### Return type

**LocationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateRestockOrder

> CreateRestockOrderResponse UpdateRestockOrder(ctx, id).UpdateRestockOrderRequest(updateRestockOrderRequest).Execute()

Update a restock purchase order, send it or close it.



### Example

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
    updateRestockOrderRequest := *openapiclient.NewUpdateRestockOrderRequest() // UpdateRestockOrderRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.UpdateRestockOrder(context.Background(), id).UpdateRestockOrderRequest(updateRestockOrderRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateRestockOrder``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateRestockOrder`: CreateRestockOrderResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateRestockOrder`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateRestockOrderRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateRestockOrderRequest** | **UpdateRestockOrderRequest** |  | 

### Return type

**CreateRestockOrderResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSpatialEmployeeConfig

> UpdateSpatialEmployeeConfigResponse UpdateSpatialEmployeeConfig(ctx).UpdateSpatialEmployeeConfigRequest(updateSpatialEmployeeConfigRequest).Execute()

Create or replace the shop employee in one of your rooms.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    updateSpatialEmployeeConfigRequest := *openapiclient.NewUpdateSpatialEmployeeConfigRequest("SceneId_example", false, "DisplayName_example", "BrainKind_example") // UpdateSpatialEmployeeConfigRequest |  (optional)

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.UpdateSpatialEmployeeConfig(context.Background()).UpdateSpatialEmployeeConfigRequest(updateSpatialEmployeeConfigRequest).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateSpatialEmployeeConfig``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSpatialEmployeeConfig`: UpdateSpatialEmployeeConfigResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateSpatialEmployeeConfig`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSpatialEmployeeConfigRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateSpatialEmployeeConfigRequest** | **UpdateSpatialEmployeeConfigRequest** |  | 

### Return type

**UpdateSpatialEmployeeConfigResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)


## UpdateSpatialShopStaffWage

> UpdateSpatialShopStaffWageResponse UpdateSpatialShopStaffWage(ctx, grantId).Execute()

Set a staff member's weekly wage.



### Example

```go
package main

import (
    "context"
    "fmt"
    "os"
    openapiclient "./openapi"
)

func main() {
    grantId := "grantId_example" // string | 

    configuration := openapiclient.NewConfiguration()
    apiClient := openapiclient.NewAPIClient(configuration)
    resp, r, err := apiClient.InventoryApi.UpdateSpatialShopStaffWage(context.Background(), grantId).Execute()
    if err != nil {
        fmt.Fprintf(os.Stderr, "Error when calling `InventoryApi.UpdateSpatialShopStaffWage``: %v\n", err)
        fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
    }
    // response from `UpdateSpatialShopStaffWage`: UpdateSpatialShopStaffWageResponse
    fmt.Fprintf(os.Stdout, "Response from `InventoryApi.UpdateSpatialShopStaffWage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**grantId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateSpatialShopStaffWageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**UpdateSpatialShopStaffWageResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to README]](../README.md)

