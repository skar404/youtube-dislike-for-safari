# Store draft readiness

Updated 2026-11-04. App Store Connect app `6829810650` is named **Zorro: Dislikes for YouTube**. Both existing platform drafts remain in preparation; their version is now `2026.11.1`. English descriptions, keywords, support URLs and copyright were saved and read back through the Apple API. No review submission was created.

Build 4 is VALID for both platforms; the drafts still have build 3 attached. Local Zorro branding changes require a new signed build before final attachment and screenshots. Local checks passed: 44 JavaScript tests, 15 Python tests, 14 native parser/response checks, build identity validation and public-tree audit. Physical Safari checks remain outstanding.

## Privacy declaration draft — unresolved

Apple requires disclosures for the app and its third-party partners; use [App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/) and verify RYD's actual retention, linkage and purposes before filling the form. Do not select “Data Not Collected” based on the absence of a developer backend.

| Data | Observed transmission | Declaration decision still needed |
| --- | --- | --- |
| Video ID | Statistics requests; vote requests | Browsing history / product interaction classification, retention and linkage |
| Random installation ID | Registration and voting | User/device identifier classification, linkage and retention |
| Like/dislike/withdrawal | Voting only | Product interaction classification and purposes |
| IP and connection metadata | Necessarily visible to RYD | Server retention, derived location and linkage |

Vote submission defaults on. Turning it off cancels queued work; it cannot retract data already accepted by RYD. Statistics still contact RYD. The share sheet submits only a video ID for statistics. No analytics/ad SDK or tracking integration was found in the current source; this does not establish RYD's server practices.

Native source inspection found no UserDefaults, file timestamp, disk-space or uptime required-reason API usage. Re-audit the final archive and current Apple's required-reason API list before deciding whether a PrivacyInfo.xcprivacy declaration is needed. WebExtension storage and network use still require the above privacy disclosures. Standard HTTPS/URLSession is used; export-compliance answers have not been submitted.

## Screenshots and manual checks

Capture actual 2026.11.1 (4) interfaces with the new identifiers, in English: iPhone setup/share sheet, iPad setup/share sheet, Mac setup and Safari popup. Verify the relevant current Apple screenshot sizes before upload. No mock screenshots or old-build captures are included as release evidence.

The options page must be reachable in real Safari on both platforms, with opt-out persisting after close/reopen. This remains a store-readiness blocker. No new device installation or minimum-OS qualification is claimed by compilation tests.

Pricing, privacy declarations, review contact details and screenshot uploads still require verification/completion. Existing valid team certificates must not be revoked.

## Submission preparation — 2026-11-04

Both platform drafts now select release build 4. Review contact details were copied from Slowth at the maintainer's request; no contact data is stored here. Review notes, subtitle and privacy policy URL were saved and read back. Category: Utilities. Age questionnaire answers describe the app's numeric statistics UI, not YouTube's video catalogue. Free pricing and availability in 175 territories were configured.

Apple rejected adding both versions to review with missing screenshots, unpublished App Privacy answers and a missing content-rights declaration. Empty review submission containers exist in READY_FOR_REVIEW; neither app version has been submitted. This container state must not be reported as successful submission.

### Privacy evidence for the web form

Source: https://github.com/Anarios/return-youtube-dislike/blob/main/Docs/Privacy%20Policy (updated November 1, 2026; inspected November 4).

For this app, disclose video IDs (Browsing History), votes (Product Interaction), persistent random installation identifier (Device ID), and network IP/request metadata (Other Data, subject to the form's current descriptions). Purposes include app functionality and, for server request metadata, analytics. Treat identifier-associated votes/video IDs as linked to the user/device; absence of a Google account link does not make them unlinked. No advertising tracking integration is present. The RYD policy says data is not sold or used for advertising. RYD account, comment and premium functionality described in that policy is not implemented in this app and must not be declared as an app feature.

These are prepared answers, not a published Apple privacy label. The public App Store Connect OpenAPI specification exposes no App Privacy write endpoint. Publishing requires the authorized App Store Connect web interface, currently unavailable to the computer-use tool.

Screenshot source found: a macOS capture showing build 3. It has not been uploaded for build 4. Current-release iPhone, iPad and Mac captures remain outstanding.

## Final screenshot assets — 2026-11-04

App Privacy responses were published in App Store Connect and the web UI confirmed the publication. The declaration covers Browsing History, Device ID, Product Interaction and Other Data; data is linked, no tracking; Other Data includes functionality and analytics purposes.

English screenshots were captured from the release-4 simulator build and the published signed macOS release. Canvas artwork was visually inspected. The iPhone and iPad screenshots reuse the same Apple Design Resources frames and physical-screen masks as Slowth, at the maintainer's request. Final delivery sizes: iPhone 1320×2868, iPad 2064×2752, Mac 1280×800. All three Apple screenshot records reached COMPLETE. Superseded unframed phone/tablet screenshots were removed.

The local source checkout still includes an unshipped Zorro display-name change; the submitted binary is the existing release 2026.11.1 (4), whose installed display name is YouTube Dislike. Review notes explain this difference and no longer claim the removed macOS link-entry feature.

## Submission result — 2026-11-04

Both iOS/iPadOS and macOS version 2026.11.1 (4) were submitted and read back as WAITING_FOR_REVIEW. Review submission IDs: iOS `ffac85c3-fc11-4d30-b75f-7d6528214438`; macOS `1d3e62eb-e72b-46ce-b307-cf5ec85a95c7`. Earlier preparation/blocker notes above are historical; this is the final submission status. Approval and App Store publication have not yet occurred.

## Duo screenshots and resubmission — 2026-11-04

At the maintainer's request, the iOS review was canceled to add two English Duo screenshots, then resubmitted with the same release build 2026.11.1 (4). Both images use actual release-source simulator captures and the Slowth Apple Duo frames: outer 1398×2034 and inner 2853×2007. Apple processed both images and their placements were verified in IPHONE_DUO_PROFILE; existing screenshots were preserved.

The new iOS review submission `b9fb3d7b-09cf-4e49-9e58-1a27dc1b6310` and iOS version were read back as WAITING_FOR_REVIEW. macOS remains WAITING_FOR_REVIEW on its original submission. Local receipts are under `.private/store-release4-screenshots/duo-submission-result.json` and `duo-placements-verified.json`. All simulators were shut down after capture as requested.
