# Refinery89 Mediation Addon - R89 (All-in-one)

Part of the **Refinery89 Modular Mediation SDK** for Unity - the modular distribution route.
This package is a headless [EDM4U](https://github.com/googlesamples/unity-jar-resolver) dependency
resolver. It contains no C# runtime code; it only maps native Android and iOS libraries into your build.

## What it resolves

| Platform | Native module |
| --- | --- |
| Android | `com.refinery89.androidsdk:mediation-addon-r89:1.0.0` (Google Next-Gen stack) |
| iOS | `R89MediationAddonR89` `1.0.0` (minTargetSdk 13.0) |

On Android the Refinery89 mediation stack runs on the Google Mobile Ads **Next-Gen** SDK. On iOS it
runs on the regular Google Mobile Ads SDK.

### Extra Maven repositories injected

* `https://repo.pubmatic.com/artifactory/public-repos`
* `https://artifact.bytedance.com/repository/pangle`
* `https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea`

## Installation

### OpenUPM CLI

```bash
openupm add com.refinery89.sdk.mediation-addon-r89
```

### Git URL (subfolder)

Open **Window > Package Manager > + > Add package from git URL** and enter:

```text
https://github.com/R89SDK/R89MediationAdapterModularUnity.git?path=Packages/com.refinery89.sdk.mediation-addon-r89
```

## Requirements

* Unity 2021.3 (LTS) or higher
* Google Mobile Ads Unity Plugin v11.1.0+ (required for the Android Next-Gen SDK). Plugin v11.6.0+ itself requires Unity 2022.3 or higher.
* External Dependency Manager for Unity (EDM4U) is installed automatically by the Google Mobile Ads plugin.
* Android: minimum API level 24 (Android 7.0). In the Unity editor, enable
  **Assets > Google Mobile Ads > Settings > Switch Google Mobile Ads Android Architecture** and **GMA Next-Gen SDK**
  (plugin v11.1.0+; see https://developers.google.com/admob/unity/android-next).
* iOS: 13.0+

## License

Apache-2.0. See the repository [LICENSE](https://github.com/R89SDK/R89MediationAdapterModularUnity/blob/main/LICENSE).

## Support

Have doubts about your setup? The Refinery89 team can guide you.

[mobile_development@refinery89.com](mailto:mobile_development@refinery89.com) | [refinery89.com](https://refinery89.com)
