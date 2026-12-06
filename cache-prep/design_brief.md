# Cache design brief (interview prep)

Code is in `cache_bundle.txt`. Based on the repo as of Dec 2026.

---

## 1. What problem it solves, and where it sits

The app's real database is Airtable. It is slow and rate-limited. Building one menu page used to take many Airtable calls, and a cold ingredient lookup took about 10 seconds. So the backend keeps a copy of the data it needs in memory, and it also saves that copy to JSON files on disk.

Request flow:

- A customer request hits an Express route. The route reads the in-memory copy and does not call Airtable.
- Separately, a background refresh rebuilds the copy from Airtable. It runs at server start, at 3am New York time each night, when someone calls a refresh endpoint, and when staff press "Publish" in the admin menu tool.
- The JSON files are only a head start for the next restart. They are not read per request.

Dish photos get the same treatment. Airtable's image links expire, so the server downloads each photo to disk. nginx serves them from `/dish-images/`.

## 2. What is cached, and the keys

| Cache | Key | Holds |
|---|---|---|
| Available dishes | `MealType-DishId` | Name, ingredients, price, image path, week, add-on categories |
| Dish variants | `MealType-DishId` | Swap options for sauce, veggie, starch, protein and garnish |
| Available variants | `IngredientId`, then `IngredientId-1`, `-2` if one ingredient has several variant records | Prices and types of swaps |
| Ingredients | Airtable record id | Name, component, sub-ingredients, allergens |
| Delivery fees | `zip \| day \| time`, lowercased | Fee |
| Tax rates | zip code | Rate. Reuses the delivery-fee class. |
| Site content | `partners`, `faqs` | Expert profiles and the FAQ page |

There are also a few small in-memory caches: delivery dates, the allergy/diet list and the add-on order. A separate set of 30-second caches holds the account panel, and those do have a TTL.

Every manager has the same shape: `loadCacheFromFile`, `saveCacheToFile`, `get`, `set` and `clear`. Saves write a temp file and then rename it, so a crash mid-write can't leave a half-written file.

## 3. Expiry, invalidation and staleness

**There is no TTL.** Data never expires by age. It is replaced only when:

1. the server starts,
2. the nightly job runs (3am ET, but Tuesdays run at 12:25pm instead, after the weekly menu switchover),
3. someone calls `POST /api/refresh-cache` (needs the internal key), or
4. staff publish from the admin tool (rebuilds the dishes cache only).

When the data shape changes, a schema version in the dishes and dish-variants caches makes an old file get thrown away at boot. The other managers write a version number but never check it.

**If data goes stale:** an edit in Airtable (price, allergen, a new dish) can take up to about a day to show, unless someone refreshes by hand. Delivery fees and tax rates behave the same way. Allergen data is the one where staleness matters most.

## 4. Tradeoffs, and what was likely considered

- **Chosen: in-memory plus JSON files, refreshed on a schedule.**
  - Pro: no new infrastructure, fast reads, survives restarts, easy to reason about.
  - Con: stale between refreshes, and it only works with one server process.
- **Redis or Memcached:** shared across servers and has built-in TTLs. It adds a service to run, and with one box there is no sharing benefit.
- **Short TTL with lazy refresh:** simpler logic, but a customer pays the Airtable wait on every expiry. That hurts when the rate limit is busy.
- **Update on change (Airtable webhooks or automations):** fresher data, but more setup and more failure modes. The data is staff-edited weekly, so nightly is "good enough."
- **A real database (the team built a DynamoDB store for orders):** better for big or queried data. Overkill for lookup tables of this size.

The choice is "fast and predictable for customers" over "always fresh". It suits menu data that changes weekly.

## 5. Weak spots to be ready to defend or admit

1. **The clear-then-rebuild gap.** The nightly job clears the dishes and fee caches, then rebuilds them. The rebuild can take minutes because it downloads images. During that window, a customer request finds an empty cache and starts its own rebuild. That contradicts the "customers never trigger a rebuild" claim in the comments and docs. There is no guard against two rebuilds running at once.
2. **The failure log is misleading.** If Airtable fails during the rebuild, the dishes function returns an empty list. The log says "keeping existing cache", but `clear()` has already wiped memory and the file. The result is an empty menu until the next refresh.
3. **Startup always refetches ingredients and dish variants.** It deletes the file first, so the file seed doesn't help for those two. If Airtable is down at boot, the ingredient cache starts empty. Code that scans that cache to find allergen matches would then find nothing. That fails in the unsafe direction, and you should know the answer if asked.
4. **No version check on the ingredient cache.** Bad placeholder entries ("Unknown (id)") stay until the next refresh.
5. **Silent field loss.** The dishes `set()` copies a fixed list of fields. Anything not on the list is dropped. A comment in the code says this already cost someone a long debugging session. A better design would validate the shape or copy all fields.
6. **Misleading timestamps.** `lastUpdated` is written in a way that labels New York clock time as UTC. `ageHours` counts from when the file was loaded, not from when the data was built.
7. **Dish images can be stale for up to 30 days.** The filename stays the same when a photo is replaced, and nginx caches it for 30 days. Expert photos avoid this with a `?v=` version in the URL, but dish photos don't.
8. **One-process assumption.** Each server keeps its own seed files. With two servers, the refresh endpoint refreshes only the one it reaches.
9. **A small invalidation gap.** `invalidateAccountPanelCache` clears two of the three 30-second account caches and leaves payment history. This is minor, but it's the kind of thing a reviewer would spot.
10. **Naming and structure.** The tax-rate cache reuses `DeliveryFeeCacheManager`, so its log lines say "delivery fee". The six managers are mostly copy-paste. A shared base class would remove the duplication.

**Good things to say about it:** atomic file writes, a schema version where the data shape changed, a single-flight guard on the allergy list, image download fallbacks that keep the previous file on failure, a 202-and-poll refresh endpoint so nginx doesn't time out, and not caching transient errors.
