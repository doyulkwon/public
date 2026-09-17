# Ad Redirect Remover — Edge Android core function test cases

**Extension:** Ad Redirect Remover  
**Version:** 1.1.0  
**Platform:** Microsoft Edge for Android  
**APIs used:** `webNavigation`, `tabs`, `storage`, `unlimitedStorage`, `alarms`, `action`  
**iOS:** out of scope (WebKit; this add-on cannot run)

These cases cover the core function: unwrap a nested `http(s)` destination from an ad/search click-tracker and open it in the same tab, with or without an ad blocker. Search result pages must be left alone.

View this file on GitHub. Use **Raw** or **Download** to save a copy.

Sample destination in every unwrap case is `https://example.com/` so QA does not depend on a live ad campaign.

---

## Setup (all cases)

1. Install **Ad Redirect Remover** 1.1.0 from Microsoft Edge Add-ons on Edge for Android.
2. Confirm the add-on is **Enabled** in the popup (toolbar / extensions menu).
3. Wait until the popup status shows a domain count (bundled list is enough; **Update now** is optional unless noted).
4. Use a current Edge for Android build. Record device model, Android version, and Edge version in the result log.

**Tracking prevention (Edge Android):**

- **Without ad blocker:** Settings → Privacy → Tracking prevention → **Basic** (or Off if available).
- **With ad blocker:** same menu → **Strict**. Optionally also enable a content blocker if the test device has one.

Leave **Actual result** and **Pass/Fail** blank for Microsoft QA.

---

## TC-01 — Install and popup

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Extension installed from Edge Add-ons. |
| Steps | 1. Open Edge for Android. 2. Open the Ad Redirect Remover popup. |
| Expected | Popup opens. **Enabled** is on. Status shows a domain count or “Using bundled list”. No crash. |

---

## TC-02 — Unwrap Bing `/aclick` without an ad blocker

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Tracking prevention **Basic**. Extension enabled. |
| Steps | 1. Paste this URL in the address bar and go: `https://www.bing.com/aclick?u=https%3A%2F%2Fexample.com%2F` |
| Expected | Tab navigates to `https://example.com/` (or `https://example.com`). It does not stay on `bing.com/aclick`. |

---

## TC-03 — Unwrap Bing `/ck/a` without an ad blocker

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Tracking prevention **Basic**. Extension enabled. |
| Steps | 1. Go to: `https://www.bing.com/ck/a?u=https%3A%2F%2Fexample.com%2F` |
| Expected | Tab opens `https://example.com/`. It does not stay on `bing.com/ck/a`. |

---

## TC-04 — Unwrap Google `/url` without an ad blocker

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Tracking prevention **Basic**. Extension enabled. |
| Steps | 1. Go to: `https://www.google.com/url?q=https://example.com/` |
| Expected | Tab opens `https://example.com/`. It does not stay on `google.com/url`. |

---

## TC-05 — Unwrap Google `/aclk` without an ad blocker

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Tracking prevention **Basic**. Extension enabled. |
| Steps | 1. Go to: `https://www.google.com/aclk?adurl=https%3A%2F%2Fexample.com%2F` |
| Expected | Tab opens `https://example.com/`. It does not stay on `google.com/aclk`. |

---

## TC-06 — Unwrap a listed tracker host (`doubleclick`) without an ad blocker

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Tracking prevention **Basic**. Extension enabled. Domain list loaded (popup shows a count). |
| Steps | 1. Go to: `https://adclick.g.doubleclick.net/aclk?adurl=https%3A%2F%2Fexample.com%2F` |
| Expected | Tab opens `https://example.com/` without waiting for an error page. |

---

## TC-07 — Same Bing unwrap **with** an ad blocker / Strict tracking prevention

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Tracking prevention **Strict**. Extension enabled. |
| Steps | 1. Repeat TC-02: `https://www.bing.com/aclick?u=https%3A%2F%2Fexample.com%2F` |
| Expected | Tab still opens `https://example.com/`. Unwrap does not require the tracker page to load. |

---

## TC-08 — Same listed-host unwrap **with** Strict tracking prevention

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Tracking prevention **Strict**. Extension enabled. |
| Steps | 1. Repeat TC-06: `https://adclick.g.doubleclick.net/aclk?adurl=https%3A%2F%2Fexample.com%2F` |
| Expected | Tab opens `https://example.com/`. If the tracker is blocked, unwrap still occurs (immediate or after `ERR_NAME_NOT_RESOLVED` / `ERR_BLOCKED_BY_CLIENT`). |

---

## TC-09 — Do **not** unwrap Google Search

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Extension enabled. |
| Steps | 1. Go to: `https://www.google.com/search?q=https://example.com/` |
| Expected | Tab **stays** on Google Search. It does not navigate to `example.com`. |

---

## TC-10 — Do **not** unwrap Bing Search

| Field | Value |
| --- | --- |
| Priority | P0 |
| Preconditions | Extension enabled. |
| Steps | 1. Go to: `https://www.bing.com/search?q=https://example.com/` |
| Expected | Tab **stays** on Bing Search. It does not navigate to `example.com`. |

---

## TC-11 — Disabled: no unwrap

| Field | Value |
| --- | --- |
| Priority | P1 |
| Preconditions | Extension installed. |
| Steps | 1. Open the popup and turn **Enabled** off. 2. Go to: `https://www.bing.com/aclick?u=https%3A%2F%2Fexample.com%2F` |
| Expected | Tab stays on the Bing tracker URL (or Bing’s own redirect). It is **not** forced to `example.com` by the extension. |

---

## TC-12 — Re-enable: unwrap works again

| Field | Value |
| --- | --- |
| Priority | P1 |
| Preconditions | TC-11 just ran (extension off). |
| Steps | 1. Open the popup and turn **Enabled** on. 2. Repeat TC-02. |
| Expected | Tab opens `https://example.com/` again. |

---

## TC-13 — Popup **Update now**

| Field | Value |
| --- | --- |
| Priority | P1 |
| Preconditions | Device has network access. |
| Steps | 1. Open the popup. 2. Tap **Update now**. |
| Expected | Status updates (timestamp and domain count). No page scripts are injected. The download is the plain-text AdGuard DNS filter only: `https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt`. |

---

## Out of scope

- iOS Edge
- Rewriting links on a page before tap
- Changing DNS or system hosts
- Cosmetic ad hiding (this add-on only unwraps destinations)

## Suggested QA log columns

`Case ID` | `Device` | `Android` | `Edge version` | `Tracking prevention` | `Pass/Fail` | `Actual result` | `Notes`
