# Core SDK integration guide

This guide walks through a complete integration of Paymentwall Android SDK 2.2. Everything below
is in the public API package, `com.paymentwall.sdk.api`.

- [Step 1: Add the SDK](#step-1-add-the-sdk)
- [Step 2: Register a result callback](#step-2-register-a-result-callback)
- [Step 3: Build a request](#step-3-build-a-request)
- [Step 4: Choose payment methods](#step-4-choose-payment-methods)
- [Step 5: Card payments](#step-5-card-payments)
- [Step 6: Handle the result](#step-6-handle-the-result)
- [Optional: the widget code](#optional-the-widget-code)
- [Optional: two projects in one app](#optional-two-projects-in-one-app)
- [Optional: your own success screen](#optional-your-own-success-screen)
- [Optional: item image](#optional-item-image)
- [Optional: custom pingback parameters](#optional-custom-pingback-parameters)
- [Optional: UI style and theming](#optional-ui-style-and-theming)
- [Diagnostics](#diagnostics)

## Step 1: Add the SDK

From Maven Central:

```groovy
repositories {
    google()
    mavenCentral()
}

dependencies {
    implementation 'com.paymentwall:paymentwall-android:2.2.0'
}
```

That's the only dependency you need. The SDK declares its own `androidx` and Kotlin dependencies in
its POM, so you don't have to add them or keep their versions in sync.

Every artifact is signed. If you want to verify one:

```bash
gpg --keyserver keyserver.ubuntu.com --recv-keys B730099F96D5462757DFE6B9EE2C59E996E73082
gpg --verify paymentwall-android-2.2.0.aar.asc paymentwall-android-2.2.0.aar
```

### No manifest changes

The artifact declares its own permissions (`INTERNET`, `ACCESS_NETWORK_STATE`) and activities, and
the manifest merger picks them up. 1.x made you copy activity declarations into your manifest; 2.0
doesn't, so leave them out.

### Minification

You don't need to add anything. The SDK's `proguard.txt` ships inside the `.aar`, so a
`minifyEnabled true` build keeps what the SDK needs. [`Demo`](../Demo) builds this way, if you want
an example.

### Edge-to-edge on your own screens

If your app targets SDK 35, Android 15 draws it edge-to-edge and ignores the opt-out. Content at the
top of your own checkout screen will sit behind the status bar until you add padding for it. You
can't hard-code that padding, because it depends on the device, the display cutout and the
rotation. Ask the window instead:

```kotlin
ViewCompat.setOnApplyWindowInsetsListener(rootView) { view, insets ->
    val bars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
    view.setPadding(bars.left, bars.top, bars.right, bars.bottom)
    insets
}
```

The SDK's own screens already handle this. For an example in context, see [`Demo`](../Demo).

## Step 2: Register a result callback

You launch the SDK through an `ActivityResultContract`, so the result arrives in a callback you
register once. `onActivityResult` isn't involved.

```kotlin
import com.paymentwall.sdk.api.*

class CheckoutActivity : AppCompatActivity() {

    private val payment = registerForActivityResult(PaymentwallContract()) { result ->
        when (result) {
            is PaymentResult.Success    -> onPaid(result.transactionId)
            is PaymentResult.Processing -> reconcileServerSide(result.transactionId)
            is PaymentResult.Cancelled  -> Unit
            is PaymentResult.Failed     -> showError(result.reason, result.message)
        }
    }
}
```

`PaymentResult` is a sealed type, so `when` over it is exhaustive and the compiler will tell you
about any outcome you don't handle.

If you offer a method that ships as a separate adapter, call this once first:

```kotlin
PaymentwallSDK.initialize()
```

## Step 3: Build a request

```kotlin
val request = PaymentRequest.Builder(PROJECT_KEY)
    .amount(BigDecimal("9.99"), "USD")
    .item("sku_001", "500 Gold Coins")
    .user("your_internal_user_id")
    .offer(PaymentMethodId.PW_LOCAL, PaymentMethodId.BRICK)
    .build()

payment.launch(request)
```

| Builder method | Notes |
|---|---|
| `Builder(projectKey)` | Required. Your project key, which is also your public key |
| `.amount(BigDecimal, currency)` | Required. A `Double` overload exists; prefer `BigDecimal` for money |
| `.item(itemId, itemName)` | Required. `itemName` is shown to the payer |
| `.user(userId)` | Required. Your own identifier for the payer |
| `.offer(...)` | Which methods to show. See Step 4 |
| `.secretKey(secretKey)` | Optional; only for methods that sign on the device |
| `.timeoutMillis(ms)` | Optional. How long the SDK waits on the network |
| `.signVersion(n)` | Optional. Leave alone unless asked to change it |
| `.testMode(true)` | Optional. It doesn't switch the card endpoint (see Step 5) |
| `.uiStyle(name)` | Optional. See [UI style](#optional-ui-style-and-theming) |
| `.itemImage(...)` | Optional. See [item image](#optional-item-image) |
| `.customParameter(k, v)` | Optional. Reaches your pingback |
| `.skipSelectionFor(method)` | Optional. Go straight into one method and skip the selection screen |
| `.widget(code)` | Optional. Which set of methods the hosted checkout offers. See [the widget code](#optional-the-widget-code) |
| `.projectKey(method, key)` | Optional. Pay for one method against a different project. See [two projects in one app](#optional-two-projects-in-one-app) |
| `.showSuccessScreen(false)` | Optional. Return to your app immediately instead of after the SDK's confirmation. See [your own success screen](#optional-your-own-success-screen) |

The SDK formats amounts for their currency, so a payer sees `$9.99`, `₫10.000` or `¥1,234`, the
way each currency is normally written.

## Step 4: Choose payment methods

```kotlin
.offer(PaymentMethodId.PW_LOCAL, PaymentMethodId.BRICK, PaymentMethodId.MINT)
```

| Id | Method | Needs |
|---|---|---|
| `PW_LOCAL` | Paymentwall's hosted page with local methods, bank transfer, cash and wallets | Core artifact |
| `BRICK` | Card payments in a native form | Core artifact + a `CardChargeHandler` (Step 5) |
| `MINT` | Prepaid vouchers / ePin | Core artifact |
| `MYCARD` | Taiwan prepaid card | [MyCard plugin](../Plugin/MyCard/README.md) |

Offer exactly what you want the payer to see. With one method, the SDK goes straight into it. With
several, it shows a selection screen first.

If you didn't ship a method's adapter, the SDK won't offer that method. When your build variants
ship different adapters, check first:

```kotlin
if (PaymentwallSDK.isAvailable(this, PaymentMethodId.MYCARD)) { /* offer it */ }
```

`isAvailable` always returns `true` for `PW_LOCAL`, `BRICK` and `MINT`, because they're built into
the core. It only tells you whether a method can run, not whether you've finished setting it up:
`BRICK` returns `true` even before you register a `CardChargeHandler`.

## Step 5: Card payments

The SDK never sees your Paymentwall secret and never charges the card itself. It tokenizes the
card, hands you the token, and waits while your server charges it.

```kotlin
PaymentwallSDK.setCardChargeHandler { card, outcome ->
    // Send card.token to YOUR server, which calls Paymentwall's charge API.
    // Hand back what that API answered, exactly as it came.
    yourApi.charge(card.token, card.secure) { responseBody ->
        outcome.chargeResponse(responseBody)
    }
}
```

`CardToken` carries `token` plus the `cardholderName`, `email` and `fingerprint` the payer
supplied. Your server needs `token`.

| `outcome` call | When |
|---|---|
| `chargeResponse(json)` | Use this one if you can. Pass the charge API's response body as is. The SDK reads it and works out by itself whether it's an approval, a refusal or a 3-D Secure challenge |
| `charged()` | The charge succeeded. If your server got a permanent token back and you want the SDK to offer the saved card next time, pass it: `charged(permanentToken)` |
| `requires3ds(formHtml)` | Your server got a 3-D Secure challenge back and you pulled the value out of the response yourself. Despite the parameter name, it takes a URL: send `secure_return_method=url` with your charge and pass `secure.redirect`. If you pass markup, nothing loads and the payment stalls |
| `failed(message)` | The card was declined, or you hit your own error. The payer sees `message`, so write it for them |

Pass the response body exactly as the gateway sent it, without wrapping or editing it. If the SDK
can't make sense of a body, it reports a failure instead of guessing. So if your backend reshapes
the gateway's answer, use the other three calls instead.

The payment screen stays up until you answer on `outcome`. Answer on every path, including your own
errors, or the payer is left watching a spinner. Only the first answer counts; later calls are
ignored. From Java, implement `CardChargeHandler.onCardTokenized(card, outcome)`.

### 3-D Secure

When the issuer supports it, the challenge appears natively in your app instead of in a web page.
A payment may then take two charges:

- Send `card.secure?.referenceId` with your charge, as `reference_id`. Without it, the gateway can't
  offer the in-app challenge and the payer gets the web page.
- Answer with `chargeResponse(...)`. If the response asks for a challenge, the SDK runs it.
- The SDK then calls your handler a second time, with `card.secure?.secureToken` and
  `card.secure?.chargeId` set. Charge again, sending those as `secure_token` and `charge_id`, and
  answer the same way.

`card.secure` is `null` when the payment has no 3-D Secure session. A challenge shown in a web page
never needs a second charge.

If you offer `BRICK` without registering a handler, you get
`PaymentResult.Failed(reason = INVALID_REQUEST)`, so the mistake doesn't go unnoticed.

### Test cards

Card tokenization uses Paymentwall's test endpoint when your project key starts with `t_`, and the
live endpoint otherwise. Only the `t_` prefix decides this; `testMode(true)` has no effect on it. To
test with `4242 4242 4242 4242`, use a `t_` project key from your merchant account.

If tokenization returns *"Public key is missed or invalid"*, card processing isn't enabled for that
project. Turn it on in the merchant portal; your code is fine.

## Step 6: Handle the result

| Result | Meaning | What to do |
|---|---|---|
| `Success` | The payer completed the flow | Wait for your server's pingback before delivering. `transactionId` may be null |
| `Processing` | Accepted, not yet confirmed | Check it on your server. It's neither a success nor a failure |
| `Cancelled` | The payer backed out | Nothing |
| `Failed` | Declined, or a request that could not work | Show your own message. `reason` and `message` say which |

You need to show your own failure message. On failure the SDK closes without showing the payer an
error screen, so if you only handle `Success`, the payment sheet just seems to vanish.

`Failed.reason` values:

| Reason | Meaning |
|---|---|
| `INVALID_REQUEST` | The request could never have worked, for example a missing field, or a method you offered with nothing behind it |
| `DECLINED` | The processor or the payer's bank refused the payment |
| `METHOD_UNAVAILABLE` | The chosen method cannot run on this device or in this build |
| `NETWORK` | The request did not reach us, or the answer did not come back |
| `UNKNOWN` | Anything else. Check `message` for details |

## Optional: the widget code

A widget decides which methods the hosted local-payments checkout offers. You'll find its code
(for example `pw_1`) on your project's Widgets page in the Paymentwall merchant area.

```kotlin
.widget("pw_1")
```

Most integrations should leave it out. Then Paymentwall offers whatever the project is set up to
offer, and you can change the method list in the merchant area without releasing a new app version.
Set it when one app pays through several widgets, for example a different set of methods per
storefront, country or price point.

Each widget code belongs to one project and only works with the project key it was created under.
If you change one, change the other.

> [!WARNING]
> If your project has no default widget and you leave the widget out, the payer sees a page saying
> the payment method isn't available in their country. The cause is the missing widget, not the
> payer's country. Before you leave it out, make sure your project offers at least one method.

## Optional: two projects in one app

One app can take payments through more than one Paymentwall project, for example cards on one and local
payments on another.

```kotlin
PaymentRequest.Builder(LOCAL_PROJECT_KEY)
    .secretKey(LOCAL_SECRET_KEY)
    .projectKey(PaymentMethodId.BRICK, CARD_PROJECT_PUBLIC_KEY)
```

A method without its own key uses the key you passed to the builder. If your app uses a single
project, you can skip this section.

There's no per-method secret key, and you don't need one: only the hosted local-payments checkout
signs on the device, so `.secretKey(...)` only ever applies to that method.

> [!WARNING]
> A card project shows two keys in the merchant area. Only the public one goes in the app. The
> private key creates the charge, which happens on your server (see Step 5). Anyone can read what's
> compiled into an app.

## Optional: your own success screen

```kotlin
.showSuccessScreen(false)
```

Your result callback still fires exactly once with the same `PaymentResult`. It just arrives a few
seconds earlier, when your app is back on screen, so you can show your own confirmation from there.

The progress indicator and the failure screen stay as they are. Someone who has just entered their
card details still needs to see that something is happening, and to hear about it when the payment
fails.

## Optional: item image

The image appears next to the item name on the payment screen.

```kotlin
.itemImage(PaymentRequest.ItemImage.Url("https://example.com/coins.png"))
.itemImage(PaymentRequest.ItemImage.Resource(R.drawable.coins))
.itemImage(PaymentRequest.ItemImage.File(File(cacheDir, "coins.png")))
.itemImage(PaymentRequest.ItemImage.ContentUri("content://media/external/images/media/42"))
```

## Optional: custom pingback parameters

Anything you add here is passed through to your server's pingback:

```kotlin
.customParameter("campaign", "spring_sale")
```

Don't pass the widget code this way. It has its own setter, `.widget(code)`.

## Optional: UI style and theming

The SDK has two visual styles:

| `uiStyle` | |
|---|---|
| `"v2"` | The current design. This is the default |
| `"saas"` | The 1.x design, if you want to keep the old look |

```kotlin
.uiStyle("saas")
```

> [!IMPORTANT]
> Only those two values work. With any other name, the SDK can't draw its screens. The 1.x
> documentation mentioned a `"game"` style; it doesn't exist.

To change colors, declare a style named `PaymentwallSDKTheme` in your own
`res/values/styles.xml`. Android's resource merging gives your app's copy priority, and the SDK's v2
theme inherits from it, so your colors apply to both styles:

```xml
<style name="PaymentwallSDKTheme">
    <item name="colorMain">#6750A4</item>
    <item name="textMain">#1B1B1F</item>
    <item name="mainBackground">#FFFBFE</item>
    <!-- ...and every other attribute you rely on. See below. -->
</style>
```

> [!IMPORTANT]
> Your style replaces the SDK's style instead of extending it. The theme declares 38 attributes,
> and any you leave out lose the SDK's default. Start from a copy of the SDK's own
> `res/values/styles.xml` (the `.aar` is a zip file) and edit what you need.

Both styles support dark mode through `values-night`, so a payer in dark mode gets a dark payment
screen with no setup from you. If you override colors, do it for both modes, or your light colors
will show up on a dark screen.

## Diagnostics

The SDK logs nothing by default. To turn logging on while you integrate:

```kotlin
SmartLog.setDebugEnabled(true)
```

It prints what the SDK sends, what comes back, and why a payment ended the way it did. Turn it off
before you ship.
