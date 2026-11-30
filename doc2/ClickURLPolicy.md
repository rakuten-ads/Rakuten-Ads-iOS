# Click URL Policy

From SDK 2.2.0, the SDK checks the destination URL of an ad before it opens that URL in another app. This stops an ad from launching things such as a phone call, an SMS or the App Store without the consent of your app.

> **Behavior change in 2.2.0.** Ads whose click-through URL uses a blocked scheme (for example `tel:`) no longer open. If you rely on one of these schemes, add it to the allow list as described in [Configuring the allow list](#configuring-the-allow-list).

## What is checked

The policy applies to the **default click action** of these ad types. The default click action is the SDK opening the URL itself, with `UIApplication.shared.open`.

| Ad type |
|---|
| `BannerView` (including `BannerGroup`, `CarouselView` and `InterstitialAd`) |
| `VideoAdView` |
| AdMob mediation through `RUNAMediationAdapter` |

A URL that fails the check is **not opened**. Everything else about a click is unchanged: your event handler still receives `.clicked(url:)` before the check.

If you set `shouldPreventDefaultClickAction = true`, the SDK does not open any URL, so the policy has nothing to check. In that case your own code must validate the URL it opens. See [Checking URLs in your own click handling](#checking-urls-in-your-own-click-handling).

## Rules

The SDK evaluates the rules in this order and stops at the first match.

| # | Rule | Result |
|---|---|---|
| 1 | The URL has no scheme | Rejected |
| 2 | The scheme is in your allow list | **Allowed** |
| 3 | The scheme is a denied scheme | Rejected |
| 4 | The scheme is `http` or `https` | Allowed only if the URL has a host |
| 5 | Any other scheme, such as a custom app scheme | Allowed |

Scheme comparison is case-insensitive.

### Denied schemes

| Group | Schemes |
|---|---|
| Calls and messages | `tel`, `sms`, `mailto`, `facetime`, `facetime-audio` |
| App Store and installs | `itms`, `itms-apps`, `itms-appss`, `itms-services` |
| Local or script content | `file`, `javascript`, `data`, `blob` |

### Examples

| URL | Allowed | Reason |
|---|---|---|
| `https://www.example.com/item/1` | Yes | rule 4 |
| `https:///path` | No | no host (rule 4) |
| `tel:0312345678` | No | denied scheme (rule 3) |
| `itms-apps://apps.apple.com/app/id1` | No | denied scheme (rule 3) |
| `myapp://open?x=1` | Yes | custom scheme (rule 5) |
| `tel:0312345678`, with `tel` in the allow list | Yes | the allow list wins (rule 2) |
| `/relative/path` | No | no scheme (rule 1) |

## Configuring the allow list

Your app can exempt schemes from the policy. A scheme in the allow list is allowed even if it is on the denied list.

Add the key `RUNA_INFO_KEY_URL_SCHEME_ALLOW_LIST` to your app's **`runa.plist`**, the same file that holds the other RUNA settings. The SDK reads it from the main bundle.

```xml
<key>RUNA_INFO_KEY_URL_SCHEME_ALLOW_LIST</key>
<array>
    <string>tel</string>
    <string>myapp</string>
</array>
```

- Each entry is a scheme only, such as `tel`, not `tel:` or `tel://`.
- Matching is case-insensitive. Leading and trailing spaces are ignored.
- If the key is missing, or its value is not an array of strings, the allow list is empty and only the default rules apply. Other `runa.plist` settings are not affected.
- The allow list is read once, when `runa.plist` is first loaded. Changing it needs an app restart.

Allow-list only the schemes that your campaigns need. Every scheme you add lets any ad open that scheme. For example, `tel` lets any ad start a call. Prefer a specific custom scheme over a broad one.

## Checking URLs in your own click handling

If you handle clicks yourself with `shouldPreventDefaultClickAction = true`, you can apply the same policy with `URLPolicy` from `RUNACore`. It uses the allow list in `runa.plist`.

```swift
import RUNACore

videoAdView.shouldPreventDefaultClickAction = true
videoAdView.load(adContent: adContent) { _, event in
    guard case .clicked(let urlString) = event,
          let url = URL(string: urlString) else { return }

    if URLPolicy.isAllowedToOpen(url) {
        UIApplication.shared.open(url)
    } else {
        // Don't log the full URL, it can contain user or campaign data.
        print("blocked: \(URLPolicy.loggableDescription(for: url))")
    }
}
```

`URLPolicy.loggableDescription(for:)` returns only the scheme and host, such as `scheme=tel host=(none)`.

## Troubleshooting

**A click does nothing.**
Look in the console for `blocked opening AD URL by URL policy: scheme=<scheme> host=<host>`. The SDK logs only the scheme and host, never the path, query or fragment.
- If the scheme is a denied one and the ad is legitimate, add it to the allow list.
- If the host is `(none)` for an `http` or `https` URL, the ad's landing URL is malformed. Contact support.

**A scheme I added to the allow list has no effect.**
Check that the key is in the `runa.plist` that is copied into your app's main bundle, that the value is an array of strings, and that you restarted the app.

---

For further assistance, rise a Github issue or contact support.
