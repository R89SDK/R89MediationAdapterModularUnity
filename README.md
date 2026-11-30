# Refinery89 Modular Mediation SDK for Unity

Modular Unity distribution of the **Refinery89** Google Mobile Ads (AdMob/GAM) mediation stack.
Pick only the modules you need instead of pulling one monolithic package.

Each package here is a headless [EDM4U](https://github.com/googlesamples/unity-jar-resolver)
dependency resolver. It contains no C# runtime code; it only maps the native Android (Maven)
and iOS (CocoaPods) libraries into your build. Standard Google Mobile Ads SDK initialization
drives the mediation waterfall.

On **Android**, the stack runs on the Google Mobile Ads **Next-Gen** SDK. On **iOS**, it runs on the
regular Google Mobile Ads SDK. The package names are identical on both platforms.

---

## Two ways to integrate

Refinery89 mediation ships through two independent distribution routes. Choose one.

### 1. Main SDK Route (all-in-one)

The single package that bundles everything. It is published separately from its own repository,
not from this one.

```bash
openupm add com.refinery89.sdk.mediation
```

Use this when you want every adapter with zero decisions. See the
[Main SDK package on OpenUPM](https://openupm.com/packages/com.refinery89.sdk.mediation/).

### 2. Modular SDK Route (this repository)

A monorepo of independently-installable packages. Add only the base, addon, and adapter
modules you actually use. This keeps your app footprint smaller and your dependency tree
explicit. Everything below describes this route.

> You do not need both routes. The modular route replaces the all-in-one package for
> publishers who want fine-grained control.

---

## How the modular route is structured

You compose your integration from three layers:

1. **Base** - the core native libraries. Always required. It handles the AdMob / Google Ad Manager
   (GAM) mediation custom event adapter communication, and calls the ad sources you add.
2. **Addons (ad sources)** - what the base can call: the Google ad source (Google demand), the R89
   ad source, or the R89 Base ad source (which lets you pick individual mediation adapters).
   Every addon is optional, but you need **at least one** of them for mediation to work.
3. **Adapters** - one package per mediation network (for example AppLovin). They plug into the
   R89 Base addon. Add the ones you sell.

Not sure which setup fits your app? The Refinery89 team can guide you through your setup. See
[Support](#support).

### R89 addon variants

If you want R89 demand, there are two R89 addon packages. Add **one** of them. The Google addon is
separate and only adds Google demand. Neither the Google addon nor an R89 addon is required on its
own, as long as you add at least one addon.

| Package | Modular? | Use when |
| --- | --- | --- |
| `com.refinery89.sdk.mediation-addon-r89-base` | Yes | You want to hand-pick individual `gma*` adapter modules. |
| `com.refinery89.sdk.mediation-addon-r89` | No (all-in-one) | You want every adapter bundled without selecting them individually. |

You do not need to add individual adapter packages when using the non-modular
`mediation-addon-r89` - it already contains them all.

---

## Package matrix

### Base and addons

| Unity package | Android artifact (Next-Gen) | iOS pod | Purpose |
| --- | --- | --- | --- |
| `com.refinery89.sdk.mediation-base` | `com.refinery89.androidsdk:mediation-base:1.2.6` | `R89MediationBase` 1.2.6 | Core native libraries. Always required. Handles the AdMob / GAM bridge (custom event adapter communication). |
| `com.refinery89.sdk.mediation-addon-google` | `com.refinery89.androidsdk:mediation-addon-google-nextgen:1.0.0` | `R89MediationAddonGoogle` 1.0.0 | Google ad source (Google demand). Optional; use alone or with an R89 addon. |
| `com.refinery89.sdk.mediation-addon-r89-base` | `com.refinery89.androidsdk:mediation-addon-r89-base:1.0.0` | `R89MediationAddonR89Base` 1.0.0 | Modular R89 ad source (R89 demand). Optional. Supports optional `gma*` adapter modules. |
| `com.refinery89.sdk.mediation-addon-r89` | `com.refinery89.androidsdk:mediation-addon-r89:1.0.0` | `R89MediationAddonR89` 1.0.0 | Non-modular R89 ad source (R89 demand). Optional. Bundles every adapter. |

On Android, the stack runs on the Google Mobile Ads **Next-Gen** SDK. On iOS, it runs on the
regular Google Mobile Ads SDK. The Unity package names are the same on both platforms.

### Adapters

| Unity package | Android artifact (1.0.1) | iOS pod (1.0.1) | Extra Maven repo |
| --- | --- | --- | --- |
| `com.refinery89.sdk.adapters.gmaapplovin` | `com.refinery89.androidsdk.adapters:gmaAppLovin` | `R89GmaAppLovinAdapter` | - |
| `com.refinery89.sdk.adapters.gmadtexchange` | `com.refinery89.androidsdk.adapters:gmaDtExchange` | `R89GmaDtExchangeAdapter` | - |
| `com.refinery89.sdk.adapters.gmainmobi` | `com.refinery89.androidsdk.adapters:gmaInMobi` | `R89GmaInMobiAdapter` | - |
| `com.refinery89.sdk.adapters.gmaironsource` | `com.refinery89.androidsdk.adapters:gmaIronSource` | `R89GmaIronSourceAdapter` | - |
| `com.refinery89.sdk.adapters.gmaliftoff` | `com.refinery89.androidsdk.adapters:gmaLiftoff` | `R89GmaLiftoffAdapter` | - |
| `com.refinery89.sdk.adapters.gmameta` | `com.refinery89.androidsdk.adapters:gmaMeta` | `R89GmaMetaAdapter` | - |
| `com.refinery89.sdk.adapters.gmamoloco` | `com.refinery89.androidsdk.adapters:gmaMoloco` | `R89GmaMolocoAdapter` | - |
| `com.refinery89.sdk.adapters.gmatappx` | `com.refinery89.androidsdk.adapters:gmaTappx` | `R89GmaTappxAdapter` | - |
| `com.refinery89.sdk.adapters.gmaunity` | `com.refinery89.androidsdk.adapters:gmaUnity` | `R89GmaUnityAdapter` | - |
| `com.refinery89.sdk.adapters.gmapangle` | `com.refinery89.androidsdk.adapters:gmaPangle` | `R89GmaPangleAdapter` | Pangle |
| `com.refinery89.sdk.adapters.gmapubmatic` | `com.refinery89.androidsdk.adapters:gmaPubMatic` | `R89GmaPubMaticAdapter` | PubMatic |
| `com.refinery89.sdk.adapters.gmamintegral` | `com.refinery89.androidsdk.adapters:gmaMintegral` | `R89GmaMintegralAdapter` | Mintegral |

The "Extra Maven repo" column lists the third-party Android repository each adapter injects
into your Gradle resolution. Adapters without a listed repo resolve from Maven Central /
Google Maven only. Every adapter is published at version `1.0.1` on both platforms.

---

## Worked examples

### R89 + Unity Ads only (modular)

Add exactly three packages (the base, one R89 addon, and the adapter):

```bash
openupm add com.refinery89.sdk.mediation-base
openupm add com.refinery89.sdk.mediation-addon-r89-base
openupm add com.refinery89.sdk.adapters.gmaunity
```

Want Google demand as an additional ad source? Add the Google addon too:

```bash
openupm add com.refinery89.sdk.mediation-addon-google
```

### R89 + Google + Unity Ads + Meta + AppLovin (modular)

```bash
openupm add com.refinery89.sdk.mediation-base
openupm add com.refinery89.sdk.mediation-addon-r89-base
openupm add com.refinery89.sdk.mediation-addon-google
openupm add com.refinery89.sdk.adapters.gmaunity
openupm add com.refinery89.sdk.adapters.gmameta
openupm add com.refinery89.sdk.adapters.gmaapplovin
```

### Everything, without selecting adapters (non-modular)

```bash
openupm add com.refinery89.sdk.mediation-base
openupm add com.refinery89.sdk.mediation-addon-r89
openupm add com.refinery89.sdk.mediation-addon-google
```

Or, you can just use single package:

```bash
openupm add com.refinery89.sdk.mediation
```

---

## Installation methods

Each package can be installed three ways.

### Option 1: OpenUPM CLI (recommended)

```bash
openupm add <package-name>
```

### Option 2: Unity Package Manager (scoped registry)

1. **Edit > Project Settings > Package Manager**.
2. Under **Scoped Registries**, add:
   * **Name**: `OpenUPM`
   * **URL**: `https://package.openupm.com`
   * **Scope(s)**: `com.refinery89`, `com.google` (this is the scope Google's docs use for the Google Mobile Ads plugin)
3. **Window > Package Manager**, filter to **Packages: My Registries**, then install the modules you want.

### Option 3: Unity Package Manager (Git URL, subfolder)

Because this is a monorepo, target the specific package subfolder with `?path=`:

```text
https://github.com/R89SDK/R89MediationAdapterModularUnity.git?path=Packages/<package-name>
```

For example, the Unity Ads adapter:

```text
https://github.com/R89SDK/R89MediationAdapterModularUnity.git?path=Packages/com.refinery89.sdk.adapters.gmaunity
```

---

## Requirements

* **Unity**: `2021.3` (LTS) or higher
* **Google Mobile Ads Unity Plugin**: `v11.1.0`+ (the first version with the Android Next-Gen toggle). `com.google.ads.mobile` is the same package for the Next-Gen and legacy Android SDKs; Next-Gen is turned on in its settings (see [Android](#android)). Plugin `v11.6.0`+ itself requires Unity 2022.3 or higher.
* **External Dependency Manager for Unity (EDM4U)**: installed automatically by the Google Mobile Ads plugin. You do not need to add it yourself.
* **Android**: minimum API level 24+ (required by the Next-Gen SDK). Google recommends target API level 35+.
* **iOS**: 13.0+ (Google recommends Xcode 16.0+ and CocoaPods)

---

## Native dependency resolution

### Android
The Android modules use the Google Mobile Ads **Next-Gen** SDK. In
the Unity editor, select **Assets > Google Mobile Ads > Settings** and enable both **Switch Google Mobile Ads
Android Architecture** and **GMA Next-Gen SDK**. See Google's [Install GMA Next-Gen SDK](https://developers.google.com/admob/unity/android-next) guide. Then set **Minimum API
Level** to Android 7.0 (API level 24) or higher under
**File > Build Profiles > Player Settings > Android > Other Settings > Identification**.

Dependencies resolve during build, or via **Assets > External Dependency Manager >
Android Resolver > Resolve**. Each package injects only the Maven artifacts and third-party
repositories it needs, so your Gradle files stay lean.

### iOS
When building the iOS Xcode project, EDM4U generates the CocoaPods workspace (`.xcworkspace`)
containing the pods for the packages you installed. Open the `.xcworkspace` (not the
`.xcodeproj`) in Xcode and build.

---

## Unity C# integration

No custom C# ad-handling code is required. Standard Google Mobile Ads initialization brings up
the mediation waterfall:

```csharp
using UnityEngine;
using GoogleMobileAds.Api;

public class AdManager : MonoBehaviour
{
    private void Start()
    {
        MobileAds.Initialize(initStatus =>
        {
            Debug.Log("[AdManager] Google Mobile Ads & Refinery89 mediation waterfall initialized.");
        });
    }
}
```

---

## License

Apache-2.0. See [LICENSE](LICENSE).

## Support

Have doubts about your setup, or not sure which addons and adapters you need? The Refinery89 team
can guide you.

[mobile_development@refinery89.com](mailto:mobile_development@refinery89.com) | [refinery89.com](https://refinery89.com)
