# Release Notes

## 0.10.7

- If someone cannot sign up because of their state, the GrowSurf Window shows the message you set for your program.

## 0.10.6

- `GrowSurfCampaignReward` adds optional `groupId`: the reward group the reward belongs to (`grp_…`), or `nil` for Default.

## Correction (2026-11-17)

- This note corrects the 0.10.5 and 0.10.4 entries below. Before sign-in, the GrowSurf Window and `getCampaign` show Default rewards. A referral link (`ref`) or a reward group signup code (`groupCode`, from `grsf_group`) alone does not reveal a group's private rewards or grant membership. Joining requires verified identity matching the group's email or domain rules.

## 0.10.5

- `getCampaign(participantToken:)` and `getCampaignResponse(participantToken:)` take an optional mobile participant token. With it, a participant in a reward group gets that group's rewards. The SDK uses the token for that call only.
- `addParticipant` keeps the pending `grsf_group` code when your app passes its own attribution without `groupCode`, so the new participant still joins the group.

## 0.10.4

- Reads a reward group signup code (`grsf_group`) from a referral link. Before signup, the GrowSurf Window shows that group's rewards, and the new participant joins the group. `GrowSurfAttribution` adds optional `groupCode`.
- Keeps an earlier pending referrer when a later link has only `grsf_group`.
- Shows the GrowSurf logo in the "Powered by" footer in the secondary label color.

## 0.10.3

- Shows each saved earned-reward description once while keeping the full earned count.
- Shows only approved, non-cancelled rewards in the participant window.
- Resolves saved reward metadata in window copy, including metadata for rewards outside the visible list.

## 0.10.2

- Shows an optional bold title above each How It Works step, and an uploaded step image in place of the step number, as the web GrowSurf Window does.
- Fills `{{campaignReward['<id>']['<key>']}}` tokens in Window copy from Campaign Reward metadata, as the web GrowSurf Window does.
- Shows saved referral reward descriptions in Rewards. `GrowSurfReward` adds optional `description` and `rewardValue`.
- Uses typographic apostrophes in referral status tooltips.
- Loads the Window when an affiliate application or terms link is malformed. The malformed link is left out.
- Shows `$` and `\` in Window text values, such as a company name or invited email address, as written. Before, these characters could drop text or stop the message from loading.

## 0.10.1

- Rounds fractional money amounts to the nearest smallest currency unit, such as a cent, in the Affiliate Summary, Leaderboard, Commissions, and Payouts. Before, one fractional amount stopped that section from loading.
- Loads each native GrowSurf Window section only from its own Mobile API endpoint, and reads a reward's ID only from `rewardId`, as the Mobile API sends it.

## 0.10.0

- Adds referral status badges, status tooltips, and a sort and filter menu to the native GrowSurf Window.
- Adds an optional referral status filter to referral list requests. Use the returned `nextOffset` to load the next filtered page.
- Displays starter reward icons and the default gift on an accent-colored plate while uploaded reward images keep their full image area.
- Uses the program's button colors for numbered How It Works steps.

## 0.9.0

- Keeps participant language changes in place when the native Window refreshes.
- Adds response methods that return the Mobile API JSON from the same request, alongside the existing typed methods.
- Identifies React Native requests and saved activity while preserving the iOS or Android platform and the referral relationship.
- Preserves participant resource data when forwarding Window responses to React Native.
- Delivers the Window close callback once and applies the requested light or dark appearance when the host app uses another appearance.

## 0.8.0

- Adds program language configuration and participant language selection in the native GrowSurf Window.
- Sends device language preferences and displays dates, numbers, and country names in the program language.

## 0.7.0

The native GrowSurf Window adds invitation follow-up and invited email visibility.

- Participants can confirm a Follow up action to send an invitation again when the program uses Company as the Invite Email sender and the three-day waiting period has passed. Contacts who have signed up do not show the action.
- When the program allows invited email visibility after sign-in, participants can see the full email addresses of people they invited. Other referral email addresses stay masked, and long addresses wrap onto more lines.
- Participant and referral models add optional `leadCount`, follow-up availability fields, and `displayStatus`. Older server responses still decode.

## 0.6.0

This source-compatible release adds receipt-aware referral-only signup and improves the native GrowSurf Window.

- `addReferredParticipant` can submit signed visit receipts when a later referral code is missing or invalid. Its `referredBy` result reflects the referrer credited by the API.
- `GrowSurfParticipant.referredBy` exposes the server-selected referrer when the API includes it.
- Section changes preserve Window scroll content and pull-to-refresh behavior. Cancelled first-page loads do not report an error to the host app.
- The Window adds coordinated motion for selections, headline counts, and earned rewards, with Reduce Motion support.
- Older campaign payloads receive a fallback Venmo availability notice. Configured campaign copy still takes priority.
- Built with Xcode 26.5.

## 0.5.0

The native GrowSurf window now shows one section at a time in tabs and adds a participant Traffic report. This is a source-compatible upgrade from 0.4.0; apps do not need new SDK calls.

- Participants can choose a section in the Stats and affiliate Rewards tabs. List layouts keep their separate detail screens.
- When a program enables Traffic, participants can view visits over time, choose a share link and date range, and see where visits came from. The report uses the program's configured labels and messages.
- Traffic breakdown rows show source marks, country flags, or site icons where available. Privacy settings suppress site icon requests.
- Scrolling section and breakdown controls keep the selected item visible on narrow screens.
- Built with Xcode 26.5.

## 0.4.0

Mobile visit attribution, participant sign-in, multi-provider payout destinations, and expanded participant data in the native GrowSurf window. This release contains source-breaking API cleanup from 0.3.3; review the changed and removed fields below.

- Adds versioned mobile visit attribution with UTM context, safe destination data, stable visit IDs, durable retry, and signed first-visit and last-visit receipts. `clearPendingAttribution()` and `shutdown()` clear queued visits and receipts. A transient `PROCESSING` response stays queued for retry.
- Adds `GrowSurfAttributionUTM`, `GrowSurfAttributionURL`, `GrowSurfAttributionTrigger`, `GrowSurfAttributionProvider`, and `GrowSurfVisitAttribution`. `GrowSurfAttributionResponse` now includes visit acceptance, availability, uniqueness, and receipt fields.
- Expands participant metadata from `[String: String]` to `[String: GrowSurfJSONValue]` so custom metadata can contain JSON-compatible values. Typed `[String: String]` variables must be converted at the call site; dictionary literals continue to work.
- Adds affiliate, tax, reward valuation, invite count, and payout reversal fields to the matching public response models.
- Adds participant sign-in to the native window. Its Sign in sheet uses the program's configured form and status copy, then emails a link that opens the hosted web portal. It does not authenticate the native app; native sessions still use participant tokens created by the app's backend.
- Adds a payout destinations view under Settings > Payouts when a campaign offers more than one payout provider: per-provider connection status, the confirmed payout email, and a prompt to choose how to get paid. Campaigns that only use PayPal keep the existing PayPal UI unchanged.
- Adds `requestPayoutDestinationConfirmation(provider:)` to email a participant a confirmation link for a payout provider.
- Aligns the Sign in and signup sheets with the web window: leading-aligned copy, campaign-themed inputs, and a full-width themed button.
- Removes `GrowSurfLeaderboardResponse.offsetKey`. The API never returned it, so it was always `nil`. Use `nextKey` for the leaderboard cursor. The `offsetKey:` argument on `getLeaderboard(...)` is unchanged.
- Removes `GrowSurfTaxInfo.vatCountryCode`. The API never returned it, so it was always `nil`. Read `GrowSurfTaxInfo.residencyCountryCode` for the participant's saved country of tax residence.
- Removes `GrowSurfReward.title`, `GrowSurfReward.description`, and `GrowSurfWindowResponse.beta`. The mobile API does not return these fields.
- Changes `GrowSurfTaxInfo.payoutSettings` from `GrowSurfPayoutSettings?` to `GrowSurfTaxInfoRefreshPayoutSettings?`. The refresh response exposes only `hostedActions` and `requiredActions`.
- Changes `saveTaxVat(number:countryCode:)` to `saveTaxVat(number:)`. The VAT country was always a copy of the saved residence country, so the argument carried no new information. Drop the `countryCode:` argument at your call site.
- Fixes a sheet-presentation hang on iOS 26 when the Sign in sheet appeared.
- Built with Xcode 26.5.

## 0.3.3

Native GrowSurf window payout UI polish. Source-compatible upgrade from 0.3.2; no public API changes.

- Adds a PayPal "Connected" badge and confirmation note in the native window once a participant's PayPal payout email is confirmed, plus a PayPal brand icon.
- Adds info-tooltips explaining each commission status (pending, approved, paid, reversed) and payout status (upcoming, queued, issued, failed).
- Adds a refresh control for payout status.
- Copy from the campaign payload takes precedence over the SDK's English defaults where available.

## 0.3.2

CocoaPods packaging fix for the optional Google Contacts in-app sign-in. Source-compatible upgrade from 0.3.1.

- The optional in-app Google Sign-In sheet (`GrowSurfGoogleContacts`) is now **Swift Package Manager only**. It has been removed from the CocoaPods subspecs: as a source subspec layered on the binary `GrowSurfSDK.xcframework` it shares the core's module name and cannot compile. CocoaPods apps continue to use the core SDK's built-in dependency-free browser-based Google contacts flow — no change for them.
- No changes to the core SDK, the attribution adapters, or the public API.

## 0.3.1

Tax Documentation support in the native GrowSurf window, Google Contacts fixes, and internal cleanup. Source-compatible upgrade from 0.3.0.

- Adds support for the Tax Documentation hosted action: when a campaign requires tax forms, the native window's participant settings expose a **Tax Forms** row that opens the secure hosted W-9 / W-8 flow (tax IDs never touch the app). Call `requestTaxInfoSession()` if you build a custom settings UI instead.
- Adds a native residency / VAT picker and an expanded country list (including Kosovo) for the hosted tax flow.
- Surfaces a clear "try again later" message when a tax-form submission hits a transient backend error.
- Fixes the native window's Google contacts list.
- Internal cleanup, campaign-driven copy, and parity fixes; no breaking public API changes.

## 0.3.0

Public API cleanup. Clean break from 0.2.1 (no shipped consumers, no back-compat shims).

- Participant-scoped methods no longer take a `participantId` argument. The SDK now decodes the participantId from the stored participant JWT and fills the URL path internally, so the participant token and participantId can no longer drift out of sync. Affected: `getParticipant`, `updateParticipant`, `getParticipantReferrals`, `getParticipantRewards`, `sendInvites`, `updateVanityLinks`, `getParticipantCommissions`, `markParticipantCommissionsRead`, `getParticipantPayouts`, `markParticipantPayoutsRead`, `getParticipantAffiliateSummary`, `getParticipantReferralSummary`, `requestPaypalConfirmEmail`, `markParticipantRewardsRead`, `trackShare`, `triggerReferral`.
- Adds `func currentParticipantId() async throws -> String?` returning the participantId from the stored participant JWT, or `nil` if none.
- Removes the public `createParticipant(_:)` method; use `addParticipant(_:)`.
- Removes the `updateParticipant(with: GrowSurfParticipantInput)` convenience overload; use the `GrowSurfParticipantUpdateInput` form.
- Collapses `updateVanityLink` + `updateVanityLinks` into a single `updateVanityLinks(vanityKeys: [String])`.
- `createSession()` and `recordAttribution(_:)` are now `internal`.
- `onParticipantCreated` in `GrowSurfWindowCallbacks` is now `(GrowSurfParticipant, String?) -> Void`, passing the new participant token alongside the participant.
- The four in-memory store classes (`GrowSurfMemoryTokenStore`, `GrowSurfMemoryAttributionStore`, `GrowSurfMemoryMobileInstanceIdStore`, `GrowSurfMemoryWindowCacheStore`) now use `package` access. Protocols and production defaults stay public.
- `presentGrowSurfWindow` now returns a public `GrowSurfWindowController` with a `close()` method for programmatic dismissal of the presented window.
- Server contract is unchanged; URL paths still carry `:participantId`, now filled locally from the JWT.
- `POST /session` now includes the device's `mobileInstanceId` in the request body so the server can scope the session rate limit per device instead of per IP. Multiple devices behind one NAT (office Wi-Fi, dev box + simulator + phone, CGNAT carrier) no longer share a single bucket. The SDK also retries `/session` once after a 1.5 s delay on a 429 response so a single hairline trip is absorbed silently instead of surfacing the raw rate-limit message in the GrowSurf window UI. Older servers that don't read `mobileInstanceId` ignore the field and continue per-IP limiting.
- The core `GrowSurfSDK` no longer depends on GoogleSignIn. The native window's Google contacts import uses a dependency-free external-browser sign-in flow by default; to use the native in-app Google Sign-In sheet instead, add the new optional `GrowSurfGoogleContacts` product (SPM) or `GrowSurfSDK/GoogleContacts` subspec (CocoaPods), which bundles GoogleSignIn. Apps that don't add it never link GoogleSignIn.

## 0.2.1

Security hardening for the native GrowSurf window cache and the in-window image loader.

- Encrypts the participant-scoped window cache via `NSFileProtectionCompleteUntilFirstUserAuthentication`, matching the Keychain accessibility used for tokens. Legacy `UserDefaults` cache entries are cleared on first use.
- Re-validates every redirect hop in the in-window remote image loader against the supported scheme allow-list to block downgrade attempts to non-`http(s)` schemes (e.g. `file:` / `jar:`).
- No public API or installation changes. Source-compatible upgrade from 0.2.0.

## 0.2.0

Adds the native GrowSurf window beta and expands attribution adapter coverage.

- Adds the `GrowSurfSingularAttribution` binary target, Swift package product, and CocoaPods subspec.
- Adds native GrowSurf window support for sharing, invites, referrals, rewards, leaderboard, affiliate summary, commissions, payouts, participant settings, FAQ, how-it-works, and terms sections.
- Keeps participant sharing centered on the canonical `shareUrl`.
- Refreshes Swift Package Manager checksums and CocoaPods binary source archives for every binary artifact.

## 0.1.2

Refreshes the binary release artifacts for the public distribution repo.

- Updates Swift Package Manager checksums.
- Updates the CocoaPods binary source archive.
- Keeps the package products unchanged: `GrowSurfSDK`, `GrowSurfBranchAttribution`, `GrowSurfAdjustAttribution`, and `GrowSurfAppsFlyerAttribution`.

## 0.1.1

Fixes binary Swift Package Manager and manual XCFramework consumers by exposing the public client as `GrowSurf` from the `GrowSurfSDK` module.

- Updates all public binary artifacts and checksums.
- Updates the CocoaPods binary source archive.
- Keeps the package products unchanged: `GrowSurfSDK`, `GrowSurfBranchAttribution`, `GrowSurfAdjustAttribution`, and `GrowSurfAppsFlyerAttribution`.

## 0.1.0

Initial public binary release of the GrowSurf iOS SDK.

- Adds the core `GrowSurfSDK` binary XCFramework.
- Adds optional Branch, Adjust, and AppsFlyer attribution adapter XCFrameworks.
- Adds Swift Package Manager binary targets with checksums.
- Adds CocoaPods binary podspec support with optional adapter subspecs.
- Supports iOS 15 and later.
