# Iframe Subscription Checkout

Embed Boxful's payment forms directly into your application using an iframe, providing a seamless checkout experience for your customers.

- [Prerequisites](#prerequisites)
- [Step 1: Create a customer with a subscription cart](#step-1-create-a-customer-with-a-subscription-cart-optional)
- [Step 2: Generate an embed token](#step-2-generate-an-embed-token)
  - [Subscription checkout](#subscription-checkout)
  - [Payment method transition](#payment-method-transition)
- [Step 3: Embed the checkout with the SDK](#step-3-embed-the-checkout-with-the-sdk)
- [Raw postMessage protocol](#raw-postmessage-protocol)
- [Message types](#message-types)
- [Notes](#notes)

## Prerequisites

- A Boxful account with API access
- For **subscription checkout**: a [Customer](../reference/customers.md) with a [Subscription Cart](../reference/subscription-carts.md) ready to checkout (pending cart).
- For **payment method transition**: the same API access; the customer must own the target [Subscription](../reference/subscriptions.md) (embed support is gateway-specific: dLocal, MercadoPago, PayU and Spreedly (CyberSource, Decidir, Ingenico) support card replacement).

## Step 1: Create a customer with a subscription cart (optional)

If the customer doesn't exist yet, create one with a pre-configured subscription cart in a single API call:

```shell
curl -s -X POST https://<subdomain>.boxful.io/api/v1/customers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer": {
      "email": "customer@example.com",
      "fname": "John",
      "lname": "Doe",
      "doc_type": "RUT",
      "doc_number": "12345678",
      "subscription_cart_attributes": {
        "base_plan_id": 123,
        "coupon_id": 45
      }
    }
  }'
```

- `base_plan_id` is required in `subscription_cart_attributes`.
- `coupon_id` is optional.
- An archived `base_plan_id` returns **422** and creates no customer; an unknown one is ignored and the customer is created without a cart. See [Single-plan pending cart](../reference/customers.md#single-plan-pending-cart-subscription_cart_attributes).
- You can also omit `subscription_cart_attributes` entirely and configure the cart later via the [Update a Subscription Cart](../reference/subscription-carts.md#update-a-subscription-cart) endpoint.

## Step 2: Generate an embed token

Use `POST /api/v1/embed/tokens` with a Bearer token from your Boxful account. The response includes a signed token (`token`), an `expires_at` timestamp, and an `iframe_type` echoing the request. **Tokens expire in 30 minutes.** Mint the token as late as possible — the clock starts when you request it, not when the iframe loads, and there is no way to renew it. The [SDK](#step-3-embed-the-checkout-with-the-sdk) asks your backend for a token only when the iframe is ready for it, and asks for a new one once if a token fails while the checkout loads (see [Expired tokens](#expired-tokens)). Without the SDK, an expired token sends `embed:error` and you must reload the iframe with a new token. The token is signed, not encrypted: anyone holding it can read its claims, so keep it out of logs and treat it as a short-lived credential.

Shared fields:

| Field | Type | Required | Notes |
|---|---|---|---|
| `iframe_type` | string | `true` | `subscription_checkout` or `membership_payment_method_transition` (see below). |
| `customer_id` | integer | `true` | A single numeric id (an integer, or a string of digits) that must exist on the account, or the API returns **404**. For checkout, the token is bound to the customer's **pending** subscription cart; **minting creates that cart (and an unselected subscription) when the customer has none**, so the mint is not read-only. For transition, they must **own** `subscription_id`. |
| `origins` | string | Required for `subscription_checkout`; optional for `membership_payment_method_transition` | Comma-separated parent origin(s) allowed to frame the iframe, written to `Content-Security-Policy: frame-ancestors`. See [Origins format](#origins-format). Without `origins`, only Boxful's own pages can frame the iframe, so set it whenever the iframe runs on your site. |

#### Origins format

Each comma-separated entry must be an origin — `scheme://host[:port]`, with no path, query or quotes:

- `https://` for any host. `http://` is accepted only for `localhost` and `127.0.0.1`, for local development.
- The port is optional: a number from 1 to 65535 without leading zeros, or `:*` for any port (e.g. `http://127.0.0.1:*`).
- The host must be a valid DNS name: labels of at most 63 characters, 253 in total.
- A leading `*.` allows any subdomain (e.g. `https://*.your-site.com`). It must be followed by at least two labels: `*.com` is rejected. Never wildcard a shared hosting domain such as `*.github.io`, `*.vercel.app` or `*.herokuapp.com`: anyone can create a subdomain there and frame your checkout.
- At most 20 entries. Entries are lowercased and a trailing `/` is dropped.

A bare `*`, any other scheme, `;`, quotes or whitespace inside an entry are rejected with **422**:

```json
{
  "error": "Invalid origins",
  "code": "invalid_origins",
  "message": "\"*\" is not a valid origin"
}
```

#### Errors

The token is only minted when the iframe can be used, so a request that would fail inside the iframe is rejected here instead, with **422** and a stable `code`. Branch on `code`; `error` and `message` are human-readable and may change. A rejected request has no side effects: no cart or subscription is created.

| `code` | When |
|---|---|
| `unsupported_iframe_type` | `iframe_type` is not one of the values above. |
| `invalid_origins` | `origins` is not a comma-separated string of valid origins (see [Origins format](#origins-format)). |
| `origins_required` | `origins` is missing or empty for `subscription_checkout`. |
| `invalid_customer_id` | `customer_id` is missing, or not a single numeric id: an array, an object, or a string with anything but digits. |
| `invalid_subscription_id` | `subscription_id` is missing for `membership_payment_method_transition`, or not a single numeric id. |
| `default_plan_missing` | Checkout: the customer has no subscription to check out and the account has no default plan (with a current version) to start one. |
| `payment_type_not_accepted` | Checkout: the cart's payment type cannot be collected in the iframe (only credit card and direct debit can), or the account does not accept it. |
| `gateway_not_supported` | Checkout: the account has no configured default gateway, or the cart pays by credit card and the default gateway does not support card payments in the iframe. |
| `payment_method_transition_not_supported` | Transition: the subscription cannot change its payment method (it is not `authorized`, or it pays by something other than a card and has dunning invoices: the same rule that offers the customer area's "change payment method" action), or its gateway does not support card replacement in the iframe (see [Payment method transition](#payment-method-transition)), or the subscription does not pay by credit card or cannot move to one. |

An unknown `customer_id` or `subscription_id` (or a subscription that belongs to another customer) returns **404**; a missing or invalid API token returns **401**.

### Subscription checkout

For a **new** subscription checkout, the token includes `subscription_cart_id` (the customer’s pending cart).

```shell
curl -s -X POST https://<subdomain>.boxful.io/api/v1/embed/tokens \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "iframe_type": "subscription_checkout",
    "customer_id": 12345,
    "origins": "https://your-site.com"
  }'
```

### Payment method transition

For changing or replacing the **payment method** on an **existing** subscription inside the same iframe flow (e.g. credit card replacement; gateway-specific—**dLocal**, **MercadoPago**, **PayU** and **Spreedly** are supported for card flows; on any other gateway the token request returns **422** `payment_method_transition_not_supported`). On MercadoPago and PayU the new card becomes the default for all of the customer's active card subscriptions on that gateway, not only the one in the token. On Spreedly it becomes the default for the subscription in the token and for all of the customer's active Spreedly card subscriptions, whichever processor (CyberSource, Decidir, Ingenico) they use; if the subscription was cancelled or completed after you requested the token, the change fails and the form shows an error. The token includes `subscription_id` and **not** `subscription_cart_id`.

| Field | Type | Required | Notes |
|---|---|---|---|
| `subscription_id` | integer | `true` for this `iframe_type` | Subscription must exist on the account and belong to `customer_id`. Otherwise the API returns **404**. If its card cannot be changed in the iframe, the API returns **422** `payment_method_transition_not_supported` (see [Errors](#errors) for when). |

```shell
curl -s -X POST https://<subdomain>.boxful.io/api/v1/embed/tokens \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "iframe_type": "membership_payment_method_transition",
    "customer_id": 12345,
    "subscription_id": 67890,
    "origins": "https://your-site.com"
  }'
```

After the iframe completes `POST /embed/sessions`, the app redirects to `GET /embed/membership/payment_method_transitions/:id/edit`, where **`:id` must equal** the token’s `subscription_id`. A `subscription_checkout` token **cannot** be used on those URLs—the embed returns an error. Implementers normally only load `https://<subdomain>.boxful.io/embed/sessions/new` and pass the transition token the same way as for checkout; no manual path construction is required.

###### Response

```json
{
  "token": "eyJfcmFpbHMiOnsi...",
  "expires_at": "2025-10-01 20:45:23 -0300",
  "iframe_type": "subscription_checkout"
}
```

For a payment method transition request, `iframe_type` in the response is `membership_payment_method_transition`.

## Step 3: Embed the checkout with the SDK

Load the Boxful embed SDK from your Boxful subdomain and mount the checkout into an element of your page. The SDK creates the iframe, answers its token request, checks every message's origin and sender, and sizes the iframe to its content.

```html
<div id="boxful-checkout"></div>
<script src="https://<your-subdomain>.boxful.io/embed/v1.js"></script>
<script>
  const checkout = BoxfulEmbed.mount("#boxful-checkout", {
    // Called each time the iframe asks for a token: mint it on your backend (Step 2) and return it.
    fetchToken: () => fetch("/my-backend/boxful-token", { method: "POST" })
      .then((response) => response.json())
      .then((json) => json.token),
    onReady: () => console.log("Checkout ready"),
    onSuccess: ({ type, data }) => console.log("Done", type, data),
    onError: ({ code, retryable }) => console.log("Checkout error", code, retryable),
    onPromotionChange: ({ applied, checkoutData }) => console.log("Promotion", applied, checkoutData),
  })
</script>
```

The same call works for both token types: `onSuccess` receives `subscription:success` or `payment_method_transition:success`.

### Options

| Option | Required | Notes |
|---|---|---|
| `fetchToken` | yes | Function returning a token string, or a promise of one. Called only when the iframe asks for a token, so the token is minted as late as possible; a request that arrives while a call is still running doesn't start another. Never call `POST /api/v1/embed/tokens` from the browser: your API token must stay on your backend. |
| `subdomain` | no | Your Boxful subdomain. Defaults to the subdomain the script was loaded from. It is accepted only when the script was loaded from a Boxful domain, and only as a valid subdomain of that domain, so the SDK never talks to another host. Omit it if your account uses its own domain, and load the script from that domain. |
| `onReady()` | no | The checkout accepted the token and rendered its form. Not called for an error page. Called again if the iframe asks for a new token later, for example after `reload()` or when the customer reloads the frame. |
| `onSuccess({ type, data })` | no | `type` is `subscription:success` or `payment_method_transition:success`; `data` as in [Message types](#messages-from-iframe-to-parent). `subscription:success` is delivered at most once per subscription (`data.id`) per `mount`; `payment_method_transition:success` is delivered every time the checkout reports it. |
| `onError({ type, code, message, retryable })` | no | `type` is `embed:error`, `subscription:error`, or `sdk:error` for the SDK's own codes. Branch on `code`. `retryable` is the [Fresh token](#error-codes) column. |
| `onPromotionChange({ applied, checkoutData })` | no | A card number applied or removed a BIN promotion. |
| `autoResize` | no | Default `true`: the iframe height follows its content as the customer moves through the checkout. `false` leaves the height to you. |
| `height` | no | Initial height, before the checkout reports its own. Default `400` (px); any CSS length is accepted. |
| `timeout` | no | Milliseconds to wait for the checkout to load, not counting your `fetchToken`. Default `20000`. |
| `title` | no | The iframe's accessible title. Default `Boxful checkout`. |

`mount` returns `{ iframe, reload(), destroy() }`. `reload()` starts the checkout over and asks `fetchToken` for a new token; `destroy()` removes the iframe and stops listening.

#### Expired tokens

- **While the checkout is loading:** if it reports `token_expired`, `token_missing` or `token_invalid`, the SDK reloads the iframe and calls `fetchToken` again, without calling `onError`. It does this at most once per `mount`, so a token that can never work doesn't reload forever; a second token error goes to `onError`.
- **After the form has loaded:** a token error (for example `token_expired` from the card-number check while the customer types) goes to `onError` with `retryable: true`. The SDK never reloads by itself at this point, so the customer's half-filled form is never wiped silently. Decide when to start over, and call `reload()` to load the checkout again with a new token:

```js
const checkout = BoxfulEmbed.mount("#boxful-checkout", {
  fetchToken,
  onError: ({ code }) => {
    if (code === "token_expired" && confirm("Your checkout session expired. Start again?")) checkout.reload()
  },
})
```

`reload()` loads `/embed/sessions/new` again and calls `fetchToken` when the iframe asks for a token. `onReady` can still follow a `timeout` error if the checkout finishes loading late.

**SDK error codes.** On top of the [error codes](#error-codes) Boxful sends, the SDK reports two of its own, with `type: "sdk:error"`:

| `code` | When | Fresh token |
|---|---|---|
| `token_fetch_failed` | `fetchToken` threw, rejected, or returned something other than a non-empty string. | Yes: call `reload()` |
| `timeout` | The checkout did not load in time. Usually the page is missing from the token's `origins`, so the iframe can't load or can't talk to it, or the network is down. | Yes: call `reload()` |

The SDK cannot see a payment being submitted inside the iframe, so it has no timeout for it. A declined payment is shown inside the iframe and sends no message.

**Content Security Policy.** If your page has a CSP, allow `https://<your-subdomain>.boxful.io` in `script-src` (for `v1.js`) and in `frame-src` (for the iframe).

**Versioning.** `v1.js` receives compatible fixes without notice and is cached for 5 minutes. A breaking change will ship as `v2.js`.

## Raw postMessage protocol

Use this reference if you can't load the SDK and implement the handshake yourself. Add an iframe pointing to your Boxful subdomain's embed session entrypoint (`GET /embed/sessions/new`). The parent listens for `postMessage`, supplies the token when asked, then handles **checkout** (`subscription:success`) or **payment method transition** (`payment_method_transition:success`) outcomes the same way for both token types.

```html
<iframe id="boxful-checkout" src="https://<your-subdomain>.boxful.io/embed/sessions/new"></iframe>
<script>
  const BOXFUL_ORIGIN = "https://<your-subdomain>.boxful.io";
  const iframe = document.getElementById("boxful-checkout");
  const token = "your-token-here";

  window.addEventListener("message", (e) => {
    if (e.origin !== BOXFUL_ORIGIN || e.source !== iframe.contentWindow) return;

    switch (e.data.type) {
      case "embed:token_request":
        iframe.contentWindow.postMessage({ type: "embed:token", token: token }, BOXFUL_ORIGIN);
        break;
      case "embed:token_received":
        break;
      case "embed:resize":
        iframe.style.height = `${e.data.data.height}px`;
        break;
      case "subscription:success":
        console.log("Subscription created", e.data);
        break;
      case "payment_method_transition:success":
        console.log("Payment method updated", e.data);
        break;
      case "subscription:error":
        console.log("Subscription error", e.data);
        break;
      case "embed:subscription_cart:promotion_applied":
        console.log("Promotion applied", e.data);
        break;
      case "embed:subscription_cart:promotion_removed":
        console.log("Promotion removed", e.data);
        break;
      case "embed:error":
        console.log("Embed error", e.data);
        break;
    }
  });
</script>
```

### Message origins

- **Check `e.origin` and `e.source` on every message**, and send the token only to `https://<your-subdomain>.boxful.io`. Never use `"*"` as the target origin: if the iframe navigates elsewhere, the token goes with it.
- **The iframe posts only to an origin listed in the token's `origins`.** It works out which page embeds it and checks that page's origin against `origins`, using the same rules as `frame-ancestors`. If the browser doesn't reveal the embedding page, the iframe posts to each concrete entry of `origins` instead. A `:*` port becomes the default port, and `*.` entries can't be used, so list at least one exact origin. It never broadcasts to `"*"`. The page that hosts the iframe must therefore be listed in `origins`, including for payment method transition tokens: without `origins`, only Boxful's own pages receive messages.
- **Before the token is verified**, the iframe doesn't know your origin yet. It sends only `embed:token_request` and `embed:error` to any parent. Both carry a fixed message and no `data`. `embed:token_received` goes back only to the origin that sent the token. Everything else waits until the token's `origins` are known.
- **The iframe accepts `embed:token` only from its direct parent window, only on `/embed/sessions/new`, and only once per page load.** The parent must be the page that contains the `<iframe>`. Error pages ignore tokens, so to start over with a new token (for example after `Expired token`), reload the iframe at `/embed/sessions/new`.

## Message types

### Messages from iframe to parent

| Type | When | Payload |
|---|---|---|
| `embed:token_request` | Iframe loads and has no token yet | Parent must reply with `embed:token` and the token |
| `embed:token_received` | After parent sends `embed:token` | Confirmation only |
| `embed:error` | Token missing/expired, invalid account, consumed subscription cart, invalid transition context, or an unexpected failure | `code` (string, see [Error codes](#error-codes)), `message` (string) |
| `subscription:success` | After successful subscription creation. Can arrive again for the same subscription, e.g. when the iframe reloads with a token whose checkout already completed: make your handler idempotent (key it on `data.id`). A `cart_consumed` error after a success means the checkout is already done, not that it failed. | `data`: `id`, `base_plan_id`, `customer_id` |
| `payment_method_transition:success` | After a successful payment method transition (e.g. new card applied) | `data`: `subscription_id` (integer) |
| `subscription:error` | Business rule failure (e.g., already has active subscription) | `code` (string, see [Error codes](#error-codes)), `message` (string) |
| `embed:subscription_cart:promotion_applied` | BIN lookup resulted in a promotion being applied | `data.promotion_applied` (true), `data.checkout_data` |
| `embed:subscription_cart:promotion_removed` | BIN changed and promotion was removed | `data.promotion_applied` (false), `data.checkout_data` |
| `embed:resize` | A page loads after the token is verified, or its content changes height | `data.height` (integer, CSS pixels): the page's full height. Set it as the iframe's height to avoid an inner scrollbar. |

### Messages from parent to iframe

| Type | When | Payload |
|---|---|---|
| `embed:token` | In response to `embed:token_request` | `token` (string) |

### Success message example (subscription checkout)

```json
{
  "type": "subscription:success",
  "message": "Subscription created successfully",
  "data": {
    "id": 789,
    "base_plan_id": 25,
    "customer_id": 123
  }
}
```

### Success message example (payment method transition)

```json
{
  "type": "payment_method_transition:success",
  "message": "Success message from Boxful (localized)",
  "data": {
    "subscription_id": 67890
  }
}
```

### Error codes

Every `embed:error` and `subscription:error` carries a stable `code`. Branch on `code`: `message` is human-readable, may be localized, and may change.

```json
{
  "type": "embed:error",
  "code": "token_expired",
  "message": "Expired token",
  "data": {}
}
```

**Fresh token** tells you whether minting a new token and reloading the iframe can succeed. **No** means the same request will fail again: show the customer a message, or fix the integration or the account's configuration.

| `code` | Sent as | When | Fresh token |
|---|---|---|---|
| `token_missing` | `embed:error` | The iframe received no token. | Yes |
| `token_expired` | `embed:error` | The token is older than 30 minutes. | Yes |
| `token_invalid` | `embed:error` | The token is malformed or was not issued by Boxful. | Yes; if it keeps failing, check how the token reaches the iframe |
| `customer_not_found` | `embed:error` | The token's customer no longer exists. | No |
| `account_mismatch` | `embed:error` | The token was minted for another account's subdomain. | No |
| `unsupported_iframe_type` | `embed:error` | The token's `iframe_type` is not one Boxful supports. | No |
| `iframe_type_mismatch` | `embed:error` | The token was minted for a different `iframe_type` than the page it was sent to. | No |
| `cart_consumed` | `embed:error` | The token's subscription cart does not exist or was already processed. The checkout may already have completed: check the customer's subscription before retrying. | No |
| `subscription_not_found` | `embed:error` | Transition: the subscription does not exist on the account, does not belong to the token's customer, or is not the token's subscription. | No |
| `payment_type_not_accepted` | `embed:error` | Checkout: the account no longer accepts the cart's payment type (only credit card and direct debit can be collected in the iframe). | No |
| `gateway_not_supported` | `embed:error` | Checkout: the account's default gateway cannot take card payments in the iframe. | No |
| `checkout_unavailable` | `embed:error` | Checkout: the payment provider couldn't prepare the checkout (a temporary provider failure). | Yes: reload, or retry with a fresh token |
| `payment_method_transition_not_supported` | `embed:error` | Transition: the subscription's gateway cannot change the card in the iframe. | No |
| `already_subscribed` | `subscription:error` | The customer already has an active subscription and the account allows only one. | No |
| `invalid_request` | `embed:error` | The iframe sent a request Boxful could not process: missing or malformed fields, a record outside the token, or an unsupported format. Report it to Boxful. | No |
| `internal_error` | `embed:error` | Unexpected error in Boxful. It is reported to Boxful automatically. | Yes, once |

An `embed:error` can also arrive after the payment form has loaded: the card form checks the card number for promotions in the background, and that request can fail too (for example, `token_expired` while the customer is typing). Act on the `code` rather than tearing the iframe down on any error, so a customer is not sent away from a form they can still submit.

`payment_type_not_accepted`, `gateway_not_supported` and `payment_method_transition_not_supported` are checked when the iframe loads, because the account's configuration can change after the token is minted. New codes may be added, so treat an unknown `code` as terminal.

### Promotion messages

Sent when the user enters or changes the card number and a BIN-based promotion is applied or removed.

```json
{
  "type": "embed:subscription_cart:promotion_applied",
  "message": "",
  "data": {
    "promotion_applied": true,
    "checkout_data": { "..." }
  }
}
```

`checkout_data` contains the serialized subscription cart checkout data (prices). It may be `null` in some responses.

## Notes

- **Payment failures** (e.g., card declined) are handled within the iframe — the form re-renders with the error and does not require parent intervention.
- **CSP**: Embed responses set `Content-Security-Policy: frame-ancestors` using the token's `origins`, so the iframe can only be embedded in allowed parent origins.
- **Payment method transition**: Listen for `payment_method_transition:success` in addition to `subscription:success` and `embed:error`. See [Payment method transition](#payment-method-transition) for the supported gateways.
