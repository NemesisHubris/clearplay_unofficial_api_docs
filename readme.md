# Clearplay API — Community Reference Documentation

> **Disclaimer:** This is unofficial community documentation produced by paying Clearplay subscribers through legitimate observation of the Clearplay Chrome extension and live API testing against a paid account. It is not affiliated with, endorsed by, or approved by Clearplay Inc. All trademarks belong to their respective owners. Users are responsible for compliance with their own service agreements. This document is published for educational and personal interoperability purposes only. No Clearplay filter data is included or distributed.

---

## Confidence Key

This document uses consistent language to distinguish evidence quality:

| Term | Meaning |
|---|---|
| **Live-confirmed** | Directly tested with real HTTP requests and observed responses |
| **Bundle-observed** | Seen in Clearplay Chrome extension JavaScript source; not fully live-tested |
| **Inferred** | Reasoned from context; lower confidence |

Where a section mixes confidence levels, individual claims are labeled.

---

## Table of Contents

1. [Overview](#overview)
2. [Base URLs](#base-urls)
3. [Authentication](#authentication)
4. [Known Constants](#known-constants)
5. [Platform IDs](#platform-ids)
6. [Data Model](#data-model)
7. [Endpoint Reference](#endpoint-reference)
8. [Failure Message Reference](#failure-message-reference)
9. [Provider Behavior](#provider-behavior)
10. [Extension Storage Behavior](#extension-storage-behavior)
11. [Extension Request Flow](#extension-request-flow)
12. [Practical Capability Summary](#practical-capability-summary)

---

## Overview

Clearplay is a content filtering service delivered via a Chrome browser extension. It intercepts streaming video playback and applies timed skip/mute events based on per-asset filter data stored server-side.

The Clearplay API is a **private, browser-facing, asset-centric JSON API**. It is not a public developer API and has no official documentation. This reference was produced by:

- Static analysis of the Clearplay Chrome extension JavaScript bundle
- Live HTTP request and response testing using a paid subscriber account
- Systematic provider behavior probing against the live API

The API has two primary concerns:

1. **Asset resolution** — mapping a streaming provider asset to Clearplay's internal filterable asset
2. **Filter retrieval** — fetching semantic filter metadata and timed playback events for a resolved asset

The most important practical truth about this API: **the hardest problem is always getting the correct provider-specific `asset_id`. The filter endpoints themselves are straightforward once you have the right ID.**

---

## Base URLs

### Primary API Base

```
https://api.clearplay.com/api
```

**Live-confirmed.** All confirmed working filter retrieval, asset search, and account-related traffic in tested flows uses this base.

### Filter API Base

```
https://filter.clearplay.com/v1
```

**Bundle-observed.** Present in the extension configuration with a built-in Basic auth header. The confirmed working live filter traffic in the tested extension version uses `api.clearplay.com`. The exact active role of `filter.clearplay.com` in current production traffic was not fully exercised in tested flows.

---

## Authentication

### Model Overview

The extension uses a split authentication model:

- **Filter retrieval endpoints** (`/filters/settings`, `/filters/events`) — **live-confirmed** to work without bearer auth once the correct `asset_id` is known
- **Asset search and account endpoints** — **live-confirmed** to require bearer token

This is a significant architectural characteristic: **filter retrieval is asset-ID-gated rather than auth-gated.** The difficulty is obtaining the correct `asset_id`, not authenticating to the filter endpoints.

### Getting Your Auth Token

**Operational guidance.** The bearer token requirement is live-confirmed. The browser steps below are practical instructions for retrieving the token — they are not an API-level guarantee and may vary by browser or session state. To retrieve your `clearplay_token`:

1. Open a browser and go to `https://web.clearplay.com/`
2. Log in with your paid Clearplay account credentials
3. Open browser DevTools (`F12`)
4. Go to **Application** tab → **Cookies** → `https://web.clearplay.com`
5. Find the cookie named `clearplay_token`
6. Copy its value

Use that value as your bearer token on all authenticated requests:

```
Authorization: Bearer <clearplay_token value>
```

**Notes:**
- This token is tied to your active Clearplay session and expires when your session expires — log back in to refresh it
- Required for `POST /assets/search/title` and account-related endpoints
- Not required for `POST /filters/settings` or `POST /filters/events`

### Token Source (Internal Extension Behavior)

**Bundle-observed.** The extension background service worker reads the same `clearplay_token` cookie and populates extension-local auth state in `chrome.storage.local` under a `userData` key.

Observed storage fields:

| Field | Type | Description |
|---|---|---|
| `access_token` | string | OAuth-style access token |
| `id_token` | string | ID token used as bearer value |

The content bundle accesses the bearer value via `userData.idToken`.

### Bearer Token Usage

For endpoints requiring auth, the extension attaches:

```
Authorization: Bearer <idToken>
```

### Which Endpoints Require Bearer Auth

**Live-confirmed required:**
- `POST /api/assets/search/title`

**Bundle-observed as auth-protected:**
- Account and subscription endpoints
- Reporting and feedback endpoints

### Which Endpoints Work Without Bearer Auth

**Live-confirmed:**
- `POST /api/filters/settings`
- `POST /api/filters/events`

---

## Known Constants

These values are **live-confirmed** across all successful filter requests and consistent with bundle-observed extension configuration.

| Constant | Value | Used In |
|---|---|---|
| `provider_id` | `3` | all filter and search requests |
| `format_id` | `1` | all filter and search requests |
| `filter_settings_ui_type` | `"t1"` | `/filters/settings` request body |
| `filter_settings` | `3` | `/filters/events` request body |
| `dev_mode` | `false` | all requests in production |

---

## Platform IDs

The following `platform_id` values are **live-confirmed** as real and meaningful through direct API probing and successful filter retrieval:

| Provider | `platform_id` | Confidence |
|---|---:|---|
| Amazon Prime Video | `7` | Live-confirmed |
| Netflix | `9` | Live-confirmed (title search error response) |
| Disney+ | `10` | Live-confirmed (title search error response) |
| Max (HBO Max) | `11` | Live-confirmed (successful filter retrieval) |
| Apple TV+ | `13` | Live-confirmed (successful filter retrieval) |

In the 1–20 title-search probe, only platform IDs 7, 9, 10, 11, and 13 were accepted as meaningful provider IDs. All other tested values in that range returned `"Invalid value ('X') for: platform_id"`. Note that 7 was accepted as a valid platform but did not return a successful resolution — it did not return an invalid-value error. This applies specifically to the title-search probe and is not a global claim about every endpoint.

---

## Data Model

Clearplay's filter model is **normalized across two linked payloads** per asset. This is **live-confirmed** through successful filter retrieval on multiple providers and titles.

### Settings Payload

Returned by `/filters/settings`. Contains:

- Asset metadata envelope
- Filter UI taxonomy: categories → subcategories → incidents

Each **incident** represents a specific type of objectionable content with a semantic description and intensity rating.

### Events Payload

Returned by `/filters/events`. Contains:

- A list of timed playback events (`eventList[]`)
- Each event has start and end timestamps and an action class

### The Join

**Live-confirmed.** The two payloads link via a shared integer ID:

```
incident.id == event.id
```

The settings payload describes **what** the content is. The events payload describes **when** it occurs. Together they form a complete semantic and timing filter record.

### Complete Filter Record

| Field | Source Payload | Meaning |
|---|---|---|
| `category.desc` | settings | Top-level content category |
| `subcategory.desc` | settings | Sub-category |
| `incident.desc` | settings | Specific incident label |
| `incident.context` | settings | Additional context |
| `incident.intensity` | settings | Severity indicator |
| `event.interrupt` | events | Start time in seconds |
| `event.resume` | events | End time in seconds |
| `event.type` | events | Playback action class |
| `event.duration` | events | Duration (`resume - interrupt`) |

### Timing Fields

**Live-confirmed.** Clearplay uses a timestamp range model.

| Field | Meaning |
|---|---|
| `interrupt` | Timestamp in seconds where the event triggers |
| `resume` | Timestamp in seconds where normal playback resumes |
| `duration` | `resume - interrupt` |

### Event Types

**Bundle-observed.** The extension maps events to two playback behaviors:

- **Skip** — seek from `interrupt` to `resume`
- **Mute** — mute audio between `interrupt` and `resume`

Language-related incidents typically correspond to short mute windows. Non-language incidents typically correspond to skip ranges. The complete type vocabulary from the raw API is not fully documented here — this reflects observed extension behavior rather than a confirmed exhaustive API type list.

### Asset Object Fields

The following fields have been **observed in live filter responses** and extension asset objects. Not all fields appear in every response — presence depends on asset type and provider.

Frequently observed in live filter responses:

| Field | Type | Description |
|---|---|---|
| `name` | string | Canonical asset name |
| `display_name` | string | UI display title |
| `type` | string | `MOVIE` or `EPISODE` confirmed live; `SHOW` and `SEASON` observed in failure contexts |
| `imdb_id` | string | IMDb identifier |
| `filter_id` | integer | Clearplay internal filter ID |
| `duration` | string `HH:MM:SS.mmm` | Primary filter duration |
| `display_duration` | string `HH:MM:SS.mmm` | Display duration (present in some responses; may be null) |
| `video_duration` | string | Video duration (present in some responses; may be null) |
| `requires_membership` | boolean | Whether active membership is required |
| `is_released` | boolean | Whether the filter is published |
| `season_number` | integer or null | Season number for TV assets |
| `number` | integer or null | Episode number for TV assets |
| `show_name` | string | Parent show name |
| `show_display_name` | string | Parent show display title |
| `show_imdb_id` | string | Parent show IMDb ID |

Additionally observed in some payloads (lower confidence):

| Field | Type | Description |
|---|---|---|
| `credit_start_time` | string | Credits start timestamp |
| `total_duration` | string or null | Alternate total duration |
| `classification_version_id` | integer | Taxonomy version |
| `channel_id` | integer or null | Channel identifier |
| `show_video_id` | string | Parent show video identifier |
| `variants` | string | Provider/channel variant info |

### Filter Taxonomy Structure

**Live-confirmed** structure from successful responses:

```
filterSettingsUI
  └── category[]
        ├── id
        ├── desc
        └── subcategory[]
              ├── id
              ├── desc
              └── incident[]
                    ├── id          ← joins to event.id
                    ├── desc
                    ├── context
                    └── intensity
```

---

## Endpoint Reference

---

### POST /filters/settings

**Full URL:**
```
https://api.clearplay.com/api/filters/settings
```

**Confidence:** Live-confirmed working on Apple TV+ and Max. Tested on Amazon with confirmed failure responses.

**Purpose:** Fetch semantic filter metadata and UI taxonomy for a resolved provider asset.

**Authentication:** Live-confirmed to work without bearer auth. Correct `asset_id` is the effective gate.

#### Request Body

| Field | Type | Required | Notes |
|---|---|---|---|
| `asset_id` | string | yes | Provider-specific asset identifier |
| `platform_id` | integer | yes | Provider platform ID |
| `provider_id` | integer | yes | Always `3` |
| `format_id` | integer | yes | Always `1` |
| `filter_settings_ui_type` | string | yes | Always `"t1"` |
| `dev_mode` | boolean | yes | Always `false` in production |

#### Example Request (Apple TV+ episode)

```json
{
  "asset_id": "umc.cmc.zb0yksqtym68hasbq8mj4jwp",
  "platform_id": 13,
  "provider_id": 3,
  "format_id": 1,
  "filter_settings_ui_type": "t1",
  "dev_mode": false
}
```

#### Example Request (Max episode)

```json
{
  "asset_id": "1cd2c9fd-9733-463c-af9a-475f89df8ecc",
  "platform_id": 11,
  "provider_id": 3,
  "format_id": 1,
  "filter_settings_ui_type": "t1",
  "dev_mode": false
}
```

#### Success Response Fields

| Field | Type | Meaning |
|---|---|---|
| `responseCode` | integer | `1` on success |
| `responseMsg` | string | `"success"` |
| `messageDetails` | string or null | Null on success |
| `asset` | object | Asset metadata |
| `filterSettingsUI` | object | Category/incident taxonomy |

#### Live-Confirmed Success Example

From a successful Max episode request:

```json
{
  "responseCode": 1,
  "responseMsg": "success",
  "messageDetails": null,
  "asset": {
    "filter_id": 35846,
    "name": "The Hidden Hand",
    "display_name": "The Hidden Hand",
    "type": "EPISODE",
    "imdb_id": "tt10467954",
    "duration": "01:14:17.536",
    "is_released": true,
    "season_number": 1,
    "show_display_name": "Dune: Prophecy",
    "show_imdb_id": "tt10466872"
  },
  "filterSettingsUI": {
    "category": [...]
  }
}
```

#### Failure Responses

| `responseCode` | `messageDetails` | Meaning |
|---:|---|---|
| `0` | `No filter matching those parameters could be retrieved.` | Wrong, incomplete, or shell-level asset ID |
| `0` | `This filter has not been released.` | Asset recognized but filter not published |
| `0` | `Multiple filters were found based on the input parameters submitted.` | Asset ID too broad or ambiguous |

---

### POST /filters/events

**Full URL:**
```
https://api.clearplay.com/api/filters/events
```

**Confidence:** Live-confirmed working on Apple TV+ and Max.

**Purpose:** Fetch timed playback event ranges for a resolved asset.

**Authentication:** Live-confirmed to work without bearer auth.

**Important:** Successful filter event retrieval is only confirmed for assets where `/filters/settings` returned `asset.type` of `MOVIE` or `EPISODE`. Bundle-observed extension code confirms the extension skips the events call for other asset types.

#### Request Body

| Field | Type | Required | Notes |
|---|---|---|---|
| `asset_id` | string | yes | Same ID used for settings |
| `platform_id` | integer | yes | Provider platform ID |
| `provider_id` | integer | yes | Always `3` |
| `format_id` | integer | yes | Always `1` |
| `filter_settings` | integer | yes | Always `3` |
| `dev_mode` | boolean | yes | Always `false` in production |

#### Example Request

```json
{
  "asset_id": "umc.cmc.zb0yksqtym68hasbq8mj4jwp",
  "platform_id": 13,
  "provider_id": 3,
  "format_id": 1,
  "filter_settings": 3,
  "dev_mode": false
}
```

#### Success Response Fields

| Field | Type | Meaning |
|---|---|---|
| `responseCode` | integer | `1` on success |
| `responseMsg` | string | `"success"` |
| `messageDetails` | string or null | Null on success |
| `timeOffset` | number or null | Optional global time offset |
| `eventList` | array | Timed event records |

#### Event Object Fields

| Field | Type | Meaning |
|---|---|---|
| `id` | integer | Joins to `incident.id` in settings payload |
| `interrupt` | number | Start time in seconds |
| `resume` | number | End time in seconds |
| `type` | string or number | Playback action class |
| `duration` | number | `resume - interrupt` |

#### Live-Confirmed Success Example

```json
{
  "responseCode": 1,
  "responseMsg": "success",
  "timeOffset": 0,
  "eventList": [
    {
      "id": 1,
      "interrupt": 441.09,
      "resume": 442.76,
      "type": "mute",
      "duration": 1.67
    },
    {
      "id": 47,
      "interrupt": 1823.00,
      "resume": 1836.50,
      "type": "skip",
      "duration": 13.50
    }
  ]
}
```

#### Failure Responses

Mirror `/filters/settings` failure classes:

- `No filter matching those parameters could be retrieved.`
- `This filter has not been released.`

---

### POST /assets/search/title

**Full URL:**
```
https://api.clearplay.com/api/assets/search/title
```

**Confidence:** Live-confirmed endpoint. Provider support varies significantly — see below.

**Purpose:** Resolve provider and title metadata into a `partner_identifier` used as `asset_id` for filter requests.

**Authentication:** Live-confirmed to require bearer token.

#### Request Body

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | string | yes | Show or movie title |
| `type` | string | yes | `"MOVIE"` or `"EPISODE"` |
| `episode_title` | string | TV only | Episode name |
| `season` | integer | TV only | Season number |
| `episode` | integer | TV only | Episode number |
| `channel_name` | string | Amazon only | Channel label e.g. `"PRIME"` |
| `platform_id` | integer | yes | Provider platform ID |
| `provider_id` | integer | observed | `3` in tested flows |
| `format_id` | integer | observed | `1` in tested flows |
| `dev_mode` | boolean | yes | `false` in production |

#### Example: Apple TV+ TV Episode

The strongest confirmed Apple TV+ search pattern uses title, type, and episode title. Season and episode number are not always required:

```json
{
  "title": "Ted Lasso",
  "type": "EPISODE",
  "episode_title": "Pilot",
  "platform_id": 13,
  "provider_id": 3,
  "format_id": 1,
  "dev_mode": false
}
```

#### Example: Amazon TV Episode (bundle-observed pattern)

```json
{
  "title": "Reacher",
  "type": "EPISODE",
  "episode_title": "Welcome to Margrave",
  "season": 1,
  "episode": 1,
  "channel_name": "PRIME",
  "platform_id": 7,
  "provider_id": 3,
  "format_id": 1,
  "dev_mode": false
}
```

**Note:** This request shape is observed in the extension bundle. In tested public-surface flows against Reacher, this returned `404 / No partner_identifier found` for all tested episodes. It is documented as the extension's intended path, not as a confirmed working path from public contexts.

#### Success Response

Returns an array containing at minimum:

| Field | Type | Meaning |
|---|---|---|
| `partner_identifier` | string | Resolved asset ID for use as `asset_id` |

```json
[
  {
    "partner_identifier": "umc.cmc.zb0yksqtym68hasbq8mj4jwp"
  }
]
```

#### Provider Title Search Support

| Provider | `platform_id` | Support | Evidence |
|---|---:|---|---|
| Apple TV+ | `13` | Partial | Live-confirmed working for some episodes |
| Amazon | `7` | Unresolved in tested flows | Live-confirmed 404 for all tested Reacher episodes |
| Netflix | `9` | Not supported | Live-confirmed error response |
| Disney+ | `10` | Not supported | Live-confirmed error response |
| Max | `11` | Not supported | Live-confirmed error response |

#### Failure Responses

| HTTP | Message | Meaning |
|---:|---|---|
| `404` | `No partner_identifier found` | Platform accepted, metadata did not resolve |
| `500` | `Title search not supported for platform_id: 9` | Netflix not supported |
| `500` | `Title search not supported for platform_id: 10` | Disney+ not supported |
| `500` | `Title search not supported for platform_id: 11` | Max not supported |
| `400` | `Invalid value ('X') for: platform_id` | Platform ID not recognized |

---

### Other Endpoints

#### GET /accounts/subscriptions/status

**Full URL:**
```
https://api.clearplay.com/api/accounts/subscriptions/status
```

**Confidence:** Live-confirmed. Returns `200` with active subscription state including fields such as `active`, `statuses`, `trialAvailable`, and `card_present`.

**Authentication:** Bearer token required. **Live-confirmed:** returns `200` with bearer token; returns `401 Unauthorized` without bearer token.

**Purpose:** Verify active membership and subscription status. Used by the extension to determine whether filtering should be enabled.

---

#### GET /assets/released-video-ids

**Full URL:**
```
https://api.clearplay.com/api/assets/released-video-ids
```

**Confidence:** Live-confirmed to exist. Correct request encoding not yet fully determined.

**Observed behavior in live testing:**
- `GET` with no parameters → `500 Missing required key: platform_id`
- `GET ?platform_id=13` as string → `500 Invalid type 'string' for: platform_id, expected: number`
- `POST` with JSON body → `404 Cannot POST /api/assets/released-video-ids`

The endpoint is real. The correct request format is **unresolved** — no working request shape has been confirmed in tested flows. Do not document or rely on a specific request encoding until a working call is confirmed. Bundle-observed extension usage suggests it is used for release state caching.

---

#### Telemetry and Feedback Endpoints (Bundle-Observed)

The following endpoints are observed in the extension JavaScript bundle and listed for completeness. Request field schemas have not been fully live-validated.

| Endpoint | Method | Purpose |
|---|---|---|
| `/usages/playbacks` | POST | Report playback session start |
| `/usages/skips` | POST | Report skip event telemetry |
| `/reports/skip-resume-accuracies` | POST | Report skip precision issues |
| `/reports/sneeze-tests` | POST | Report skip accuracy test results |
| `/reports/duration-mismatches` | POST | Report duration mismatch |
| `/feedbacks/filterings` | POST | Submit filter feedback |
| `/feedbacks/filterings` | PATCH | Update filter feedback |

All of the above appear to require bearer auth based on bundle-observed extension behavior.

---

## Failure Message Reference

These exact message strings are **live-confirmed** from direct API testing. Each represents a distinct failure class with different root causes.

| Message | Root Cause | Notes |
|---|---|---|
| `No filter matching those parameters could be retrieved.` | Wrong, incomplete, or shell-level asset ID | Most common failure; usually means show/season/catalog ID used instead of episode-level ID |
| `This filter has not been released.` | Asset recognized by Clearplay; filter not yet published | Closer to correct ID than above; filter may appear later |
| `Multiple filters were found based on the input parameters submitted.` | Asset ID is too broad or ambiguous | Observed on some Apple TV+ show-level IDs |
| `No partner_identifier found` | Title search accepted platform but could not resolve asset | Confirmed on Amazon TV in tested public flows |
| `Title search not supported for platform_id: X` | Provider does not support title search path | Confirmed for Netflix (9), Disney+ (10), Max (11) |
| `Invalid value ('X') for: platform_id` | Platform ID not recognized by API | Confirmed for out-of-range or unused platform IDs |

---

## Provider Behavior

### Apple TV+ (`platform_id: 13`)

**Status:** Live-confirmed working for TV episode filter retrieval.

**Working asset ID format:** Episode IDs from Apple TV+ pages in the format `umc.cmc.<alphanumeric>`.

**Title search:** Live-confirmed working for some episodes. Not all episodes resolve via title search — the strongest and most reliable method is the episode-level page ID. Live-confirmed that the minimal working request shape requires only `title`, `type`, `episode_title`, and `platform_id` — `season` and `episode` numbers are not always required.

**Recommended approach:** Use the episode-level page ID as primary. Title search as secondary fallback.

---

### Max (`platform_id: 11`)

**Status:** Live-confirmed working for TV episode filter retrieval.

**Working asset ID format:** UUID format, e.g. `1cd2c9fd-9733-463c-af9a-475f89df8ecc`.

**Title search:** Not supported per live-confirmed error response.

**Recommended approach:** Episode UUID from public show page.

---

### Amazon Prime Video (`platform_id: 7`)

**Status:** Live-confirmed working for movies. TV episodes not solved in tested public-surface flows.

#### Why Amazon TV Differs from Amazon Movies

Movies can often be resolved using show or catalog-level IDs. TV episodes require an episode-specific ID. The extension has a TV-specific episode resolution flow that goes beyond what is needed for movies.

#### Bundle-Observed Extension Resolver Chain

The extension resolves the initial Amazon `videoId` in this order (bundle-observed):

1. Hydration JSON from `#dv-web-page-hydration-data`
   - `pageTitleId`
   - `self[pageTitleId].compactGTI`
   - `self[pageTitleId].gti`
   - `self[pageTitleId].asins`
2. Fallback `script[type="text/template"]` JSON — same fields
3. Hidden input `input[name="titleID"]`
4. URL path via `/dp/`, `/gp/aw/d/`, or `/gp/video/detail/` patterns
5. Channel suffix applied to resulting ID
6. If ID starts with `amzn1.dv.gti` and settings fails — retry with titleID or URL ID plus suffix

#### Bundle-Observed TV Episode Resolution

For TV, the extension additionally attempts episode-specific resolution (bundle-observed):

1. Episode map cache from prior resolution
2. Title search via `POST /assets/search/title` with episode metadata
3. DOM episode link extraction from page elements (bundle-observed; the specific old selector path was not present on current tested public pages)
4. Fallback to show asset ID if all episode paths fail

Title search is one of the extension's TV resolution paths for Amazon. However in tested public-surface flows this returned `No partner_identifier found` for all tested episodes. The extension also relies heavily on runtime page state, cached episode IDs, and direct DOM link extraction for Amazon TV resolution.

#### Channel Suffix Variants (Bundle-Observed)

The extension appends channel suffixes to Amazon asset IDs:

```
&PRIME
&FREE
&FREEVEE
&HBO
&STARZ
&SHOWTIME
&CINEMAX
&MGM+
&CBS
&AMC
&PARAMOUNT+
&APPLE
&WONDER
```

These are observed in extension bundle logic. Not all variants are confirmed as producing successful filter retrieval.

#### Channel Name Detection (Bundle-Observed)

`channel_name` in search requests is detected dynamically from Amazon page DOM text, not from static config. The extension scans page elements for channel label text and normalizes it — for example `"Watch for Free"` normalizes to `"FREE"`.

#### Duration-Qualified Retry (Bundle-Observed)

The extension has a `@duration` retry path appending episode duration in seconds:

```
<videoId>@<durationInSeconds>
<videoId>&PRIME@<durationInSeconds>
```

In tested public Amazon TV flows, `@duration` did not recover working filters. In some tested cases it degraded `"unreleased"` responses into `"no match"` responses.

#### Public ID Source Testing Results (Live-Confirmed)

Testing of Amazon page hydration JSON sources across 59 Amazon TV show pages:

| Source | `unreleased` response rows | `no match` response rows | Total rows |
|---|---:|---:|---:|
| Episode-level `compactGTI` | 33 | 43 | 76 |
| Episode-level `self.key` | 12 | 64 | 76 |
| Episode-level `asin0` | 12 | 64 | 76 |
| Season/container IDs | ~0 | most | — |

*Note: counts are tested response rows from amazon_hydration_source_tests.json across 76 tested rows per source type. self.key and asin0 produced identical result distributions.*

Episode-level `compactGTI` is the strongest public-surface ID type tested. Show and season level IDs almost always return `"no match"`.

#### Current Amazon TV Status

Amazon TV filter retrieval is not solved from public no-subscription surfaces in tested flows. Two distinct failure patterns were observed: episode-level `compactGTI` IDs can return `"This filter has not been released"` (the closest result achieved); search-first title resolution for all tested Reacher episodes returned `"No partner_identifier found"`. Clearplay's public updates page explicitly marked Amazon TV shows with warning/problem status at the time of testing, indicating Amazon TV filtering was known-incomplete on their end. Note: Amazon filtering was reported as down for maintenance during part of the testing period. Results were consistent across multiple test runs.

---

### Netflix (`platform_id: 9`)

**Status:** Title search not supported (live-confirmed). TV episode filter retrieval not solved in tested no-subscription public flows.

**Bundle-observed resolver sources:**
- `watch/<id>` URL pattern
- `jbv=<id>` URL parameter
- Player container `data-videoid` attribute
- Optional `&LOW` suffix

Public title pages were not sufficient for reliable TV episode resolution in tested flows. Playback-context IDs appear to be required.

---

### Disney+ (`platform_id: 10`)

**Status:** Title search not supported (live-confirmed). TV episode filter retrieval not solved in tested no-subscription public flows.

**Bundle-observed behavior:** Extension expects play-context runtime-derived IDs. Public browse and entity pages were not sufficient for reliable TV episode resolution in tested flows.

---

## Extension Storage Behavior

**Bundle-observed.** When the extension successfully loads a filter asset it caches the result in `chrome.storage.local` using a key pattern:

```
STORAGE_ASSET_BASE_<platformId>_<videoId>
```

This is observed in extension source at `content.formatted.js:13592`. Live capture of actual stored keys was not performed in tested flows due to environment constraints.

Other bundle-observed `chrome.storage.local` keys:

| Key | Contents |
|---|---|
| `userData` | Auth state including token fields |
| `userFilters` | User filter preference settings |
| `devMode` | Developer mode toggle |

---

## Extension Request Flow

**Bundle-observed, consistent with live-tested behavior.**

The extension's end-to-end flow for loading filter data:

```
1. Detect provider from current page hostname
2. Resolve provider-specific videoId via provider resolver chain
3. POST /filters/settings
   ├── responseCode == 1 AND asset.type is MOVIE or EPISODE
   │     └── POST /filters/events
   │           └── build merged asset/filter object
   │                 └── apply events during playback
   └── responseCode == 0
         └── (Amazon only) if videoId starts with amzn1.dv.gti
               └── retry with fallbackVideoId()
```

The conditional between settings and events (bundle-observed):

```js
const n = await Jr(e, t)   // settings call
return 1 !== n.apiSettings?.responseCode ||
  n.apiSettings?.asset.type !== a.MOVIE &&
  n.apiSettings?.asset.type !== a.EPISODE
  ? n
  : await Zr(n, t)         // events only if MOVIE or EPISODE
```

Practical implication: if the settings call returns an asset typed as `SHOW` or `SEASON`, the events call is never made and no filter timeline is loaded. Many Amazon TV failures in tested flows resolved to show-level asset types, which is a key reason TV episode filtering does not work from those IDs.

---

## Practical Capability Summary

### Live-Confirmed Working

| Content Type | Provider | Notes |
|---|---|---|
| Movies | Multiple providers | Broad extraction confirmed |
| TV Episodes | Apple TV+ | Working from episode-level page IDs |
| TV Episodes | Max | Working from episode UUID on public show pages |

### Not Solved in Tested Flows

| Content Type | Provider | Primary Blocker |
|---|---|---|
| TV Episodes | Amazon | Public IDs return unreleased or no-match; title search unresolved from tested public context |
| TV Episodes | Netflix | Playback-context IDs not available from public no-subscription pages in tested flows |
| TV Episodes | Disney+ | Play-context IDs not available from public no-subscription pages in tested flows |

### Required for Filter Retrieval

- Correct episode-level `asset_id` for the provider
- Correct `platform_id`
- `provider_id = 3`
- `format_id = 1`
- `filter_settings_ui_type = "t1"` for settings endpoint
- `filter_settings = 3` for events endpoint

### Not Required for Filter Retrieval

- Bearer auth token (live-confirmed for `/filters/settings` and `/filters/events`)

### Required for Title Search

- Valid bearer `idToken` from active Clearplay session

---

*This document reflects confirmed and observed behavior at the time of analysis. Clearplay may change endpoint behavior, platform IDs, provider support, or asset resolution requirements at any time. Last updated based on analysis of the Clearplay Chrome extension bundle and live API testing by paying subscribers. Not affiliated with Clearplay Inc.*
