# Ad Mediation Usage Manual

This manual introduces the usage of ad mediation. It covers the integration of RUNABanner with AdMob via the RUNAMediationAdapter, configuration, event handling, and best practices for using mediation in your iOS application.

---

## 1. Overview

Ad mediation allows you to serve ads from multiple networks, optimizing fill rate and revenue. This example demonstrates mediation between RUNABanner and AdMob using the RUNAMediationAdapter.

---

## 2. Requirements

| RUNAMediationAdapter | Google Mobile Ads SDK |
|---|---|
| 2.1.0 and later | 13.x (built with 13.10) |
| 2.0.x | 12.x |

Use the Google Mobile Ads SDK major version that matches your RUNAMediationAdapter version. When you update `RUNAMediationAdapter` to 2.1.0, also update the Google Mobile Ads SDK in your app to 13.x.

Ad clicks are subject to the [Click URL Policy](../ClickURLPolicy.md).

---

## 3. Basic Integration with AdMob

### Step 1: Import Required Modules

```swift
import RUNABanner
import RUNAMediationAdapter
import GoogleMobileAds
```

### Step 2: Create and Configure the AdMob Banner

```swift
let gadBanner = GoogleMobileAds.BannerView(adSize: AdSizeBanner)
gadBanner.adUnitID = "ca-app-pub-3940256099942544/2934735716" // Test Ad Unit ID
gadBanner.rootViewController = self
gadBanner.delegate = self
```

### Step 3: Prepare the AdRequest and Mediation Extras

```swift
let adRequest = AdRequest(adSpot: .init(adSpotId: "ad_spot_id_mediation_admob"))
let extras = AdMobMediationAdapterExtras(adRequest: adRequest)
```

### Step 4: Register Extras and Load the Ad

```swift
let req = Request()
req.register(extras)
gadBanner.load(req)
self.view.addSubview(gadBanner)
```

---

## 4. Event Handling

Implement the `BannerViewDelegate` methods to handle ad events:

```swift
func bannerViewDidReceiveAd(_ bannerView: GoogleMobileAds.BannerView) {
    print("gad bannerView - bannerViewDidReceiveAd")
}

func bannerView(_ bannerView: GoogleMobileAds.BannerView, didFailToReceiveAdWithError error: any Error) {
    print("gad bannerView - didFailToReceiveAdWithError: \(error)")
}

func bannerViewDidRecordClick(_ bannerView: GoogleMobileAds.BannerView) {
    print("gad bannerView - DidRecordClick")
}

func bannerViewDidRecordImpression(_ bannerView: GoogleMobileAds.BannerView) {
    print("gad bannerView - DidRecordImpression")
}
```

---

## 5. Best Practices

- Always use a valid AdMob ad unit ID for production.
- Register mediation extras before loading the ad.
- Implement all delegate methods to handle events and collect analytics.
- Add the banner view to your view hierarchy after loading.

---

## 6. Example: Complete Integration

```swift
class MediationSampleViewController: UIViewController, BannerViewDelegate {
    private func mediationWithAdmob() {
        let gadBanner = GoogleMobileAds.BannerView(adSize: AdSizeBanner)
        gadBanner.adUnitID = "ca-app-pub-3940256099942544/2934735716"
        gadBanner.rootViewController = self
        gadBanner.delegate = self

        let adRequest = AdRequest(adSpot: .init(adSpotId: "ad_spot_id_mediation_admob"))
        let extras = AdMobMediationAdapterExtras(adRequest: adRequest)

        let req = Request()
        req.register(extras)

        gadBanner.load(req)
        self.view.addSubview(gadBanner)
    }

    // ...delegate methods...
}
```

---

## 7. Troubleshooting

- Ensure the ad unit ID and ad spot ID are correct and active.
- Check for network connectivity if the ad fails to load.
- Review console output for error details.

---

## 8. References

- [RUNA SDK API Documentation](https://rakuten-ads.github.io/runasdk.github.io/)
- [GoogleMobileAds Documentation](https://developers.google.com/admob/ios/quick-start)

For further assistance, rise a Github issue or contact support.
