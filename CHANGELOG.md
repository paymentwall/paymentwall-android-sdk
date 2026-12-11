# Changelog

## 2.2.0 - 2026-09-28

Existing integrations keep working. Every change below either needs no code or is opt-in.

```groovy
implementation 'com.paymentwall:paymentwall-android:2.2.0'
implementation 'com.paymentwall:paymentwall-android-plugin-mycard:2.0.1'   // only if you offer MyCard
```

### Card payments
* [ADDED] When the issuer supports it, the 3-D Secure challenge now appears natively in your app
  instead of in a web page. Otherwise the web-page flow is unchanged. A native challenge takes two
  charges: charge the token as usual, and when your handler is called a second time with
  `CardToken.secure.secureToken` set, charge again with `secure_token` and `charge_id`. Send
  `reference_id` from `CardToken.secure.referenceId` whenever it is set; without it, the gateway
  can't offer an in-app challenge for that payment.
* [ADDED] `ChargeOutcome.chargeResponse(json)`. Pass back the charge API's response body unchanged,
  and the SDK works out whether it's an approval, a refusal or a 3-D Secure challenge. We recommend
  it over `charged()`, `requires3ds()` and `failed()`, which can't start a native challenge.
* [ADDED] `CardToken.secure`, with the three values a 3-D Secure charge needs: `referenceId`,
  `secureToken` and `chargeId`. It is null when the payment has no 3-D Secure session.
* [FIXED] The documentation for `ChargeOutcome.requires3ds` said it takes markup. It takes a URL,
  even though the parameter is named `formHtml`; the behavior is unchanged. Send
  `secure_return_method=url` with your charge and pass the response's `secure.redirect`. Passing
  markup loads nothing and the payment stalls without an error. The parameter keeps its name so
  calls that use a named argument don't break.

### PaymentRequest
* [ADDED] `PaymentRequest.Builder.projectKey(method, key)` lets one method use a different
  Paymentwall project, for example cards on one project and local payments on another. Methods
  without their own key use the key passed to the builder.
* [ADDED] `PaymentRequest.Builder.widget(code)`, a dedicated setter for the widget code.
  `.customParameter("widget", …)` still works; if you use both, the setter wins. The widget is still
  optional, and best left out unless one app pays through several widgets.
* [ADDED] `PaymentRequest.Builder.showSuccessScreen(false)` makes your result callback fire as soon
  as the payment succeeds, without the SDK's confirmation countdown. The callback still fires
  exactly once with the same result. The progress and failure screens are unchanged. Defaults to
  `true`.

### Payment UI
* [CHANGED] The checkout is now flat. Methods that were in a nested list are rows on the first
  screen, so payers can reach any of them in one tap.
