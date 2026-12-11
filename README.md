# paymentwall-android-sdk

The Paymentwall Android SDK lets you accept payments inside your Android app. Paymentwall is a
payment gateway covering more than 200 countries and 100+ alternative payment methods. We provide
native payment screens that run inside your app, so your payers never leave it for a browser. The
screens follow the payer's light or dark mode and format the total the way it is written in the
payer's region.

Get started with our [integration guide](Core%20SDK/README.md) and the [Demo](Demo) app.

> [!NOTE]
> Updating from 1.x? Version 2 is a rewrite, with a new public API, a new payment UI and AndroidX
> throughout. See the [changelog](CHANGELOG.md) before you upgrade.

## Releases

- The [changelog](CHANGELOG.md) summarizes the changes in each release.

## Requirements

- Android 7.0 (API level 24) and above
- `compileSdk` and `targetSdk` 35
- Java 1.8 bytecode, so your app doesn't need a newer toolchain
- Kotlin is optional. The API works from Java; our samples are in Kotlin.

## How it works

1. Add the SDK to your app.
2. Your app builds a `PaymentRequest` and launches it.
3. The SDK shows a payment screen with the methods you listed, takes the payment, and hands back a
   typed result.
4. Your server confirms the payment when Paymentwall's pingback arrives. Treat the pingback as the
   record of truth (more in [Confirming a payment](#confirming-a-payment)).

## Credentials

You need a project key and, for some methods, a secret key. You can find both in the application
settings of your Merchant Account at
[paymentwall.com](https://api.paymentwall.com/developers/applications).

The project key is also your public key, and the card form uses the same value. If card payments
fail with *"Public key is missed or invalid"*, enable card processing for the project in the
merchant portal.

The secret key is optional. Only the payment methods that sign on the device need it.

> [!WARNING]
> Anyone can extract files from an APK. Once a secret key has shipped inside an app, don't use it
> for anything else.

## Add the SDK

Add the SDK to your `build.gradle` dependencies. It's published on Maven Central.

```groovy
dependencies {
    implementation 'com.paymentwall:paymentwall-android:2.2.0'

    // ONLY if you offer MyCard. Omit it and the method reports itself unavailable.
    implementation 'com.paymentwall:paymentwall-android-plugin-mycard:2.0.1'
}
```

Your repositories need `mavenCentral()` and `google()`. The SDK declares its own `androidx` and
Kotlin dependencies, and the MyCard artifact pulls in the core.

You don't need keep rules for minified builds. The SDK's ProGuard rules ship inside the artifact.

The published binary is obfuscated, and its `-sources.jar` contains only a notice. The API
reference is in the `-javadoc.jar`, which your IDE picks up automatically.

### Coming from 2.0.0

In 2.0.0 you copied an `.aar` file into `libs/`. The SDK is now published only to Maven Central,
and we no longer ship `.aar` files. Update your dependencies:

```groovy
// before
implementation files('libs/paymentwall-android-sdk.aar')
implementation 'androidx.core:core:1.13.1'
implementation 'androidx.fragment:fragment:1.8.6'
implementation 'androidx.annotation:annotation:1.9.1'
implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.0.21'

// after
implementation 'com.paymentwall:paymentwall-android:2.2.0'
```

- Remove the four `androidx` and Kotlin lines. The POM now declares them, at the versions we test
  the SDK against.
- Use the new artifact names. `paymentwall-android-sdk` is now `paymentwall-android`, and
  `mycardadapter` is now `paymentwall-android-plugin-mycard`. The code and the API are unchanged.

### Verifying the release

Every artifact is signed. To verify one, fetch the key from `keyserver.ubuntu.com`:

```bash
gpg --keyserver keyserver.ubuntu.com --recv-keys B730099F96D5462757DFE6B9EE2C59E996E73082
gpg --verify paymentwall-android-2.2.0.aar.asc paymentwall-android-2.2.0.aar
```

For payment methods, card charging and 3-D Secure, see the
[integration guide](Core%20SDK/README.md).

## Payment methods

| Method | What it is | How to add it |
|---|---|---|
| Local payments (`PW_LOCAL`) | Paymentwall's hosted page with local methods, bank transfer, cash and wallets, picked for the payer's country | Built in |
| Card (`BRICK`) | Visa, Mastercard and Amex in a native card form | Built in |
| Prepaid (`MINT`) | Vouchers and ePins | Built in |
| MyCard (`MYCARD`) | Taiwan prepaid card | Separate artifact: [add the plugin](Plugin/MyCard/README.md) |

The first three only need the core artifact. You choose the methods for each payment, and the SDK
shows only those. If a build might not include a method's adapter, check
`PaymentwallSDK.isAvailable(context, id)` before offering it.

## Confirming a payment

`PaymentResult.Success` means the payer finished the flow on the device. It doesn't confirm that
the transaction settled, and `Success.transactionId` can be null for methods that don't send an id
to the device. Deliver goods when your server receives the pingback.

`PaymentResult.Processing` means the payment was accepted but isn't confirmed yet. Reconcile it on
your server.

## Diagnostics

The SDK logs nothing by default. To see what it's doing while you integrate:

```kotlin
SmartLog.setDebugEnabled(true)
```

Turn it off before you ship.

## Examples

- The [Demo](Demo) project is a complete integration built only against the published artifact. It
  builds with `minifyEnabled true` and uses only the `google()` and `mavenCentral()` repositories.

## Support

For questions and integration help, contact [support@paymentwall.com](mailto:support@paymentwall.com).

## License

See [LICENSE](LICENSE).
