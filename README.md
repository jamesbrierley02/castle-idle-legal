# Castle Idle legal and support site

Static pages for App Store Connect and the in-game Terms / Privacy / Support buttons.

**This is not legal advice.** Have a qualified solicitor review the pages before you host them or submit the app.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Support page (contact + FAQs) |
| `privacy.html` | Privacy Policy (UK GDPR / Data Protection Act 2018) |
| `terms.html` | Terms of Use (alongside Apple’s standard EULA) |
| `styles.css` | Shared medieval palette (cream, gold, stone) |

The contact email and postal address are on the HTML pages only.

## Live URLs (GitHub Pages, `main` branch, site root)

| Page | URL to use |
| --- | --- |
| Support | `https://jamesbrierley02.github.io/castle-idle-legal/` |
| Privacy Policy | `https://jamesbrierley02.github.io/castle-idle-legal/privacy.html` |
| Terms of Use | `https://jamesbrierley02.github.io/castle-idle-legal/terms.html` |

### App Store Connect (App Information)

- Privacy Policy URL: `https://jamesbrierley02.github.io/castle-idle-legal/privacy.html`
- Support URL: `https://jamesbrierley02.github.io/castle-idle-legal/`
- Licence agreement: leave as **Apple’s standard EULA** (do not paste a custom EULA). Link the Terms of Use in the description or support site if you wish: `https://jamesbrierley02.github.io/castle-idle-legal/terms.html`

### In-game (`Balance.cs`, when next edited in the game repo)

- `TermsUrl` → terms URL above
- `PrivacyUrl` → privacy URL above
- `SupportUrl` → support URL above

The App Store age rating is set in App Store Connect (the pages say the game is not directed at under-13s; chat, competition and in-app purchases often point to **12+**, but you must choose this yourself).

## What the pages were written to match

Checked against the App Store Connect App Privacy answers and the game as of 6 December 2026 (`main` at `a39115c`, after Vivox and Multiplayer were removed):

- Unity Authentication: anonymous guest, plus Sign in with Apple and Game Center. **No email/password collected by us.** Sign in with Apple is used for a token only; the game does not ask Apple for an email.
- Cloud Save of the keep, plus tourney attempt counts and purchase-grant receipts.
- Leaderboards with display names, written only through Cloud Code.
- Friends, on-device filter, block/report, Unity Moderation. Guild chat is polled text through Cloud Code (Vivox, Lobbies and Multiplayer are not used).
- Remote Config (event banners, feature flags, limited price/reward multipliers, optional notification copy).
- Unity Analytics only after consent (`Profile.AnalyticsConsent`). Unity Analytics also collects its own device / identifier (IDFV) / coarse-location-from-IP data when collection is started.
- Unity Cloud Diagnostics crash reports are enabled. Some native crash dumps cannot be gated at runtime.
- Unity IAP catalogue (reference USD prices; live store uses Apple’s localised price):
  - Gem packs (consumable): $0.99 / $4.99 / $9.99 / $19.99 / $49.99 / $99.99
  - Starter $2.99, Welcome $4.99, Royal Progression $9.99 (non-consumable, once only)
  - Weekly Special $4.99 (once a week)
  - **Royal Decree** — auto-renewing monthly subscription `com.castleidle.game.royalpass.monthly` at $9.99 / month (or local equivalent), no free trial. The player-facing name is Royal Decree; the product id is unchanged. Includes **No Ads while the subscription is current** (the videos are removed; rewards stay as a one-tap claim with the same daily caps), +10% gold, a 12-hour vault that pays +50%, ×3 harvests, battle speed up to 3× (the 2× setting is free for everyone after wave 10), and a 30-day reward track (1,650 gems). Do not promise a monthly banner or castle look on the public pages until that perk is actually granted in the game.
  - **No Ads** $4.99, store id `com.castleidle.game.noads`, one-time non-consumable lifetime purchase. Removes the advert videos, not the rewards.
- Rewarded ads are in the build, via Unity LevelPlay (ironSource + Unity Ads only). They start only after a Personalised / Basic / Not now choice. Personalised ads also show Apple’s ATT prompt (IDFA). Lifetime No Ads and an active Royal Decree remove the rewarded videos, not the rewards. A Remote Config flag can turn ads off for everyone, but the SDKs remain in the binary.
- Local notifications only (treasury, daily tribute, tourney ending, 24h/72h comeback). Quiet hours 22:00–08:00, at most one per local day. **No remote push.**
- In-app **Delete account** (two confirmations) deletes the cloud profile and Unity Auth account, then wipes the device save. Purchases are not refunded and subscriptions are not cancelled by deletion.

## Updating the site

Edit the HTML, commit, and push to `main`. GitHub Pages will republish automatically. Update the “Last updated” dates when the wording changes.

## Third-party policy links (verified 1 December 2026)

| Link | Status |
| --- | --- |
| https://unity.com/legal/game-player-and-app-user-privacy-policy | Live (Unity’s player/app-user policy; also what Unity Analytics documents tell developers to link) |
| https://unity.com/legal/privacy-policy | Live (Unity privacy centre, including DPA and sub-processors) |
| https://unity.com/legal/cookie-policy | Live (Cookie & Advertising Policy) |
| https://www.apple.com/legal/privacy/en-ww/ | Live (Apple Privacy Policy, updated 30 July 2025) |
| https://www.apple.com/legal/privacy/data/en/sign-in-with-apple/ | Live |
| https://www.apple.com/legal/privacy/data/en/game-center/ | Live |
| https://www.apple.com/legal/internet-services/itunes/dev/stdeula/ | Live (Apple standard EULA) |
| Former ironSource policy URLs | Redirect to Unity’s legal centre (`https://unity.com/legal`) after the acquisition. The privacy policy therefore points readers to Unity’s Game Player policy and legal centre. |

Re-check at submission time:

- [Unity Analytics Apple privacy manifest](https://docs.unity.com/en-us/analytics/privacy-and-consent/apple-privacy-manifest)
- [LevelPlay Apple privacy questionnaire](https://docs.unity.com/en-us/grow/levelplay/sdk/ios/apple-privacy-questionnaire)
- [Apple: App privacy details](https://developer.apple.com/app-store/app-privacy-details/)
