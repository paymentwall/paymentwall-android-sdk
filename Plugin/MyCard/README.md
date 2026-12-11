# MyCard integration

MyCard (Taiwan prepaid card) is the only payment method that ships as a separate artifact. You
only need it if you offer MyCard; the core SDK doesn't depend on it.

## Step 1: add the plugin

```groovy
dependencies {
    implementation 'com.paymentwall:paymentwall-android:2.2.0'
    implementation 'com.paymentwall:paymentwall-android-plugin-mycard:2.0.1'
}
```

The plugin depends on the core, so the second line would work on its own. We list the core
anyway so your build file says what you're using.

You don't need a setup call. The plugin registers itself once it's on the classpath.

## Step 2: offer it

```kotlin
val request = PaymentRequest.Builder(PROJECT_KEY)
    .amount(BigDecimal("9.99"), "USD")
    .item("sku_001", "500 Gold Coins")
    .user("your_internal_user_id")
    .offer(PaymentMethodId.PW_LOCAL, PaymentMethodId.MYCARD)
    .build()

payment.launch(request)
```

That's the whole integration. In 1.x you had to build a `PsMyCard` object and add an `ExternalPs`
row to the request by hand. In 2.0 you just name the method and the SDK does the rest.

## Checking it's there

```kotlin
PaymentwallSDK.isAvailable(context, PaymentMethodId.MYCARD)
```

This returns `true` when the plugin is in the build and `false` when it isn't. If it's missing, the
payer doesn't see MyCard at all, so nothing fails in front of them. It's handy when your build
variants differ.

## Notes

- MyCard opens its own screen and returns to your app when the payer finishes. The result reaches
  you through the same `PaymentResult` callback as every other method.
- The adapter contributes nothing to your manifest beyond what the core SDK already declares.
