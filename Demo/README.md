# Demo app

A standalone Android app that uses the Paymentwall SDK the same way your app will. It pulls the
published artifacts from Maven Central, and its build shares nothing with the SDK's own.

Start from `app/build.gradle` and
[`MainActivity.kt`](app/src/main/java/com/example/merchant/MainActivity.kt). Together they're the
whole integration, in about 80 lines.

## Run it

```bash
./gradlew :app:assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```

You need `local.properties` with `sdk.dir` pointing at your Android SDK, or an `ANDROID_HOME`
environment variable.

## What it shows

- Only two dependencies: `paymentwall-android`, plus `paymentwall-android-plugin-mycard` because
  this sample offers MyCard. The SDK declares its own `androidx` and Kotlin dependencies in its POM,
  so you don't have to copy a list of transitive dependencies or keep them in sync. The versions
  live in [`gradle.properties`](gradle.properties), one line each, because the two artifacts are
  versioned separately.
- A `CardChargeHandler`. The SDK tokenizes the card and hands you the token, and your server makes
  the charge. Without a handler, the payer fills in the whole form and then sees
  *"No CardChargeHandler registered"*. This sample has no backend, so it approves the charge locally.
  Don't copy that part.
- `minifyEnabled true`. The SDK's ProGuard rules ship inside the artifact, so a minified build
  doesn't need keep rules of its own.
- Only the `google()` and `mavenCentral()` repositories. The SDK doesn't need a special one.
- Edge-to-edge layout. With `targetSdk 35` the window always draws behind the status and navigation
  bars, so `MainActivity` pads by the real inset values. Without that padding, the first line of
  content hides behind the status bar.

## What to change before you reuse it

- The keys are placeholders. Put your own project key in `MainActivity.kt`. With the placeholders,
  the SDK reaches the server and the server refuses the request, as it should.
- The card charge isn't implemented. A real integration registers a `CardChargeHandler` and charges
  the token from its own server (see the
  [Core SDK guide](../Core%20SDK/README.md#step-5-card-payments)). This app only launches the flow.

> [!WARNING]
> The release build is signed with the debug key so you can install and run the minified APK. Never
> ship an app signed that way.
