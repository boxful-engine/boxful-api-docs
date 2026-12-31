# Subscriptions

Subscriptions are created during the checkout process. Therefore, editable fields can only be set at Update a Subscription.

- [Fields](#fields)
- [Endpoints](#endpoints)
  - [List all subscriptions](#list-all-subscriptions)
  - [Get a subscription](#get-a-subscription)
  - [Create a subscription](#create-a-subscription)
  - [Create a subscription through PicPay](#create-a-subscription-through-picpay)
  - [Update a subscription](#update-a-subscription)

## Fields

| Field | Type | Required | Read/Write | Notes |
|---|---|---|---|---|
| `id` | integer | `true` | Read | - |
| `object` | string | - | Read | Resource type |
| `amount` | float | `true` | Read | Calculated automatically |
| `authorized_at` | datetime | - | Read | - |
| `cancel_on` | date | - | Read/Write (only update) | Scheduled cancellation date. Must be a future date, and later than `reactivate_on` when both are set. Setting or changing it sends a `subscription.update` webhook. Omitted when the account has `modo_payload` enabled. |
| `cancellation_reason` | string | - | Read/Write (only update) | Valid values: `debt`, `dissatisfaction`, `other`, `price`, `regret`. A scheduled cancellation keeps the reason given when it was scheduled. Older subscriptions may read `programmed_cancellation`, which is deprecated: it is no longer set and cannot be written; read `cancellation_type` instead. |
| `cancellation_type` | string | - | Read | How the subscription was cancelled: `immediate` or `end_of_period` (a scheduled `cancel_on` cancellation). `null` while the subscription is not cancelled, and for subscriptions cancelled before this field existed. |
| `cancelled_at` | datetime | - | Read | - |
| `complete_date` | date | - | Read | The date a finite subscription was completed |
| `coupon_id` | integer | - | Write (only update) | - |
| `created_at` | datetime | - | Read | - |
| `currency` | string | - | Read | - |
| `debit_date_attributes` | json | - | Write (only update) | Nested attributes for debit date configuration. Contains `date_type` (string) and `value` (string) fields |
| `customer_id` | integer | `true` | Read | - |
| `default_payment_method_id` | integer | - | Write (only update) | Id of one of the customer's [credit cards](credit-cards.md) or [bank accounts](bank-accounts.md). See [Change the payment method](#change-the-payment-method) |
| `default_payment_method_type` | string | - | Write (only update) | What `default_payment_method_id` identifies: `CreditCard` or `BankAccount`. Always send both fields |
| `delivery_price_item_id` | integer | `true` | Write (only update) | - |
| `external_service` | string | - | Read | Valid options: `MercadoPago`, `PayULatam`, `PicPay` |
| `last_invoice` | json | - | Read | Last Invoice resource: the most recent non-scheduled invoice of the subscription, across plan changes (latest `due_date`, the higher `id` on a tie). `null` until the first invoice is billed. Webhooks and the nested `subscription` of Customers return the same invoice |
| `next_invoice` | json | - | Read | Next Invoice resource: the scheduled invoice of the subscription, `null` when there is none. When an `authorized` or `paused` subscription is cancelled or completed, the `subscription.cancelled` / `subscription.completed` webhook carries the invoice that was scheduled at that moment, still `scheduled`; it is cancelled right after, without an `invoice.update` webhook, and its `due_date` is the end of the current billing period (for a paused subscription, it can be in the past) |
| `metadata` | json | - | Write (only update) | - |
| `onboarding_status` | string | - | Read/Write (only update) | Valid values: `pending`, `completed`, `rejected`. Defaults to `pending`. Omitted when the account has `modo_payload` enabled. |
| `payment_method` | json | - | Read | The default payment method the subscription is charged with: a Credit Card resource when `payment_type` is `credit_card`, a Bank Account resource when it is `cbu` (tell them apart by `object`). `null` for the other payment types, `wallet` included, or when none is stored |
| `payment_type` | string | `true` | Write (only update) | Valid values: `cbu`, `credit_card`, `individual_payment`. A subscription [created through PicPay](#create-a-subscription-through-picpay) reads `wallet`, which cannot be written |
| `plan_id` | integer | `true` | Write (only update) | - |
| `plan_quantity` | integer | - | Write (only update) | A negative number returns `422` on every plan. A request whose `plan_id` moves the subscription to a flat plan ignores the quantity. |
| `reactivate_on` | date | - | Read/Write (only update) | Scheduled reactivation date of a paused subscription. See [Pause and scheduled reactivation](#pause-and-scheduled-reactivation). Omitted when the account has `modo_payload` enabled. |
| `items` | array | - | Read | Included on `GET` list/show and on successful `PATCH`. Additive: on a one-item subscription, top-level `plan_id` / `plan_quantity` / `delivery_price_item_id` stay; on a subscription with two or more items they are `null`. Omitted from nested customer embeds. `subscription.*` webhook payloads always include it. Each element: `id`, `object` (`SubscriptionItem`), `plan_id`, `plan_quantity`, `delivery_price_item_id`, `external_reference`, `label`. |
| `status` | string | `true` | Write (only update) | Valid values: `authorized`, `in_trial`, `paused`, `cancelled`, `completed` |
| `trial_end` | date | - | Read | Date of free-trial end |
| `trial_start` | date | - | Read | Date of free-trial start |
| `updated_at` | datetime | - | Read | - |
| `customer_doc_number` | string | - | Read | Customer's document number |
| `customer_doc_type` | string | - | Read | Customer's document type |
| `customer_email` | string | - | Read | Customer's email |
| `customer_external_reference` | string | - | Read | Customer's external reference |
| `debit_date` | json | - | Read | Associated DebitDate resource (if configured) |
| `external_reference` | string | - | Read | Can be used as an identifier with `?identifier=external_reference` on Get and Update endpoints |

## Endpoints

### List all subscriptions

- `GET /api/v1/subscriptions`

> [!WARNING]
> This endpoint was not part of the original API documentation. It may change without notice.

> **Restricted**: This endpoint is not available to all accounts. Contact your Boxful representative for access.

#### Filtering options

| Field | Valid operators | Valid filter values |
|---|---|---|
| `status` | `is`, `is_not` | Subscription statuses |
| `customer_id` | `is` | customer.id (integer) |
| `customer_external_reference` | `is` | customer.external_reference (string) |

Both `customer_id` and `customer_external_reference` filter subscriptions by their associated customer.

###### Example request

```shell
curl -s https://<subdomain>.boxful.io/api/v1/subscriptions \
  -H "Authorization: Bearer $TOKEN"
```

### Get a subscription

- `GET /api/v1/subscriptions/{subscription_id}`

**Alternative identification**: Instead of using the `subscription_id`, the `external_reference` can be used as a parameter. To do so it must be specified in the query string that the `external_reference` is being used as an identifier.

For a Subscription with `id` `14039` and `external_reference` `sub-ext-123` these options are equivalent:
- `GET /api/v1/subscriptions/14039`
- `GET /api/v1/subscriptions/sub-ext-123?identifier=external_reference`

###### Example request

```shell
curl -s https://<subdomain>.boxful.io/api/v1/subscriptions/1 \
  -H "Authorization: Bearer $TOKEN"
```

###### Example response

The payload includes additive `items[]` on subscription endpoints. On a one-item subscription, top-level `plan_id` is unchanged for backward compatibility; on a subscription with two or more items, `plan_id`, `base_plan_id` and `plan_quantity` are `null` and the plans are read from `items[]`.

```json
{
  "id": 14039,
  "object": "Subscription",
  "amount": 100.0,
  "authorized_at": "2021-03-29T13:43:32.140-03:00",
  "cancel_on": null,
  "cancellation_reason": null,
  "cancellation_type": null,
  "cancelled_at": null,
  "complete_date": null,
  "coupon_id": null,
  "created_at": "2021-01-23T13:25:13.861-03:00",
  "currency": "ARS",
  "customer_id": 14038,
  "delivery_price_item_id": null,
  "external_service": "MercadoPago",
  "last_invoice": {
    "id": 2123,
    "object": "Invoice",
    "amount": 100.0,
    "base_amount": 100.0,
    "category": "flat_fee",
    "currency": "ARS",
    "discounts": [],
    "due_date": "2021-03-29",
    "invoice_items": [
      {
        "id": 326,
        "object": "InvoiceItem",
        "amount": 100.0,
        "base_amount": 100.0,
        "category": "flat_fee",
        "currency": "ARS",
        "description": "Description",
        "discounted_amount": 0.0,
        "item_type": "Plan",
        "item_id": 12,
        "subscription_item_id": 1
      }
    ],
    "status": "paid",
    "reason_type": "Subscription",
    "reason_id": 100
  },
  "next_invoice": {
    "id": 2124,
    "object": "Invoice",
    "amount": 100.0,
    "base_amount": 100.0,
    "category": "flat_fee",
    "currency": "ARS",
    "discounts": [],
    "due_date": "2021-04-29",
    "invoice_items": [
      {
        "id": 327,
        "object": "InvoiceItem",
        "amount": 100.0,
        "base_amount": 100.0,
        "category": "flat_fee",
        "currency": "ARS",
        "description": "Description",
        "discounted_amount": 0.0,
        "item_type": "Plan",
        "item_id": 12,
        "subscription_item_id": 1
      }
    ],
    "status": "scheduled",
    "reason_type": "Subscription",
    "reason_id": 100
  },
  "metadata": null,
  "onboarding_status": "pending",
  "payment_method": {
    "id": 321,
    "object": "CreditCard",
    "brand": "visa",
    "created_at": "2026-01-15T10:00:00.000-03:00",
    "customer_id": 14038,
    "customer_doc_number": "30123456",
    "customer_doc_type": "DNI",
    "customer_email": "customer@example.com",
    "customer_external_reference": "client-14038",
    "expiration_date": "2028-12-31",
    "external_service": "MercadoPago",
    "first_six_digits": "411111",
    "funding_type": "credit",
    "last_four_digits": "1234",
    "payment_method_id": "visa",
    "status": "active",
    "updated_at": "2026-01-15T10:00:00.000-03:00"
  },
  "payment_type": "credit_card",
  "plan_id": 1,
  "plan_quantity": 0,
  "reactivate_on": null,
  "items": [
    {
      "id": 1,
      "object": "SubscriptionItem",
      "plan_id": 1,
      "plan_quantity": 0.0,
      "delivery_price_item_id": null,
      "external_reference": null,
      "label": null
    }
  ],
  "status": "authorized",
  "trial_end": null,
  "trial_start": null,
  "updated_at": "2021-03-29T13:43:32.158-03:00",
  "external_reference": "sub-ext-123"
}
```

### Create a subscription

- `POST /api/v1/subscriptions`

> [!WARNING]
> This endpoint was not part of the original API documentation. It may change without notice.

> **Restricted**: This endpoint is not available to all accounts. Contact your Boxful representative for access.

The fields depend on the gateway Boxful sets on the account for its API sign-ups. The ones below are for sign-ups already paid with a card. For PicPay, see [Create a subscription through PicPay](#create-a-subscription-through-picpay).

###### Example request

```shell
curl -s -X POST https://<subdomain>.boxful.io/api/v1/subscriptions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 1500,
    "base_plan_id": 1,
    "card_brand": "visa",
    "card_external_id": "card-ext-123",
    "card_funding_type": "credit",
    "doc_number": "12345678",
    "email": "ana@example.com",
    "first_name": "Ana",
    "gender": "female",
    "last_four_digits": "4242",
    "last_name": "García",
    "payment_external_id": "pay-ext-123"
  }'
```

The customer is found by the `external_reference` `<doc_number>-<gender>`, or created with it from the request's customer fields when none exists.

A customer that would not be valid, such as a `doc_number` whose length does not fit its document type in the account's country, returns **422** with the customer's errors in `errors` and creates nothing.

The subscription and a new card are also validated before saving. These return **422** and create nothing:

- `subscription_external_reference` already used by another subscription of the account, ignoring case.
- `card_funding_type` other than `debit`, `credit` or `prepaid`, in any case. It is not checked when `card_external_id` is an active card already saved.

### Create a subscription through PicPay

- `POST /api/v1/subscriptions`, on an account whose API sign-ups arrive through PicPay

The subscription starts in a free trial, on the customer's PicPay wallet. Nothing is charged and no invoice is created at sign-up.

| Field | Type | Required | Notes |
|---|---|---|---|
| `base_plan_id` | integer | `true` | - |
| `customer_external_reference` | string | `true` | PicPay's user ID, up to 22 characters without the surrounding spaces. The customer is found by it, or created with it |
| `subscription_external_reference` | string | `true` | PicPay's sign-up ID. Unique in the account, ignoring case and surrounding spaces |
| `trial_days` | integer | `true` | Length of the free trial: `7` or `30` |
| `wallet_id` | string | `true` | Token of the customer's wallet. It is never returned |
| `doc_number` | string | - | CPF |
| `email` | string | - | Unique in the account. Without it, the customer gets a placeholder address ending in `@nomail.com` |
| `first_name`, `last_name` | string | - | Each one is filled separately when missing: `Cliente` for the first name, `Picpay` for the last |

The optional fields apply only to a new customer: a returning one keeps the data already stored.

###### Example request

```shell
curl -s -X POST https://<subdomain>.boxful.io/api/v1/subscriptions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "base_plan_id": 1,
    "customer_external_reference": "picpay-user-123",
    "subscription_external_reference": "picpay-signup-456",
    "trial_days": 30,
    "wallet_id": "wallet-token"
  }'
```

###### Example response

```json
{
  "id": 14039,
  "object": "Subscription",
  "status": "in_trial",
  "trial_end": "2027-02-07",
  "customer_id": 14038,
  "customer_external_reference": "picpay-user-123"
}
```

`trial_end` is the sign-up date plus `trial_days`. The `subscription.in_trial` webhook carries the same date, with `payment_type: "wallet"` and `payment_method: null`.

###### Errors

Every refused sign-up answers **422** with the reasons in `errors` and creates nothing:

- A required field is missing, `trial_days` is not `7` or `30`, or a value is not valid.
- `subscription_external_reference` was already used. Sending the same sign-up twice, one after the other or at once, creates one subscription. To read the one already created, [get it](#get-a-subscription) with `?identifier=external_reference`.
- The customer already has a subscription that is in trial, authorized or paused, unless the account allows several.
- `wallet_id` or `email` belongs to another customer of the account.

### Update a subscription

- `PATCH /api/v1/subscriptions/{subscription_id}`

**Alternative identification**: Same as Get a subscription — `external_reference` can be used with `?identifier=external_reference`.

###### Example request

```shell
curl -s -X PATCH https://<subdomain>.boxful.io/api/v1/subscriptions/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "subscription": {
      "status": "cancelled",
      "debit_date_attributes": {
        "date_type": "ordinal",
        "value": "-1"
      }
    }
  }'
```

###### Example response

Returns the updated Subscription resource with `cancelled_at` set and `status` changed to `cancelled`.

#### Change the payment method

Send one of the customer's payment methods as `default_payment_method_id` and `default_payment_method_type`. Get the id from their [credit cards](credit-cards.md#list-all-credit-cards-from-a-customer) or [bank accounts](bank-accounts.md#list-all-bank-accounts-from-a-customer).

To move a `credit_card` subscription to another card, leave `payment_type` out:

```shell
curl -s -X PATCH https://<subdomain>.boxful.io/api/v1/subscriptions/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "subscription": {
      "default_payment_method_id": 321,
      "default_payment_method_type": "CreditCard"
    }
  }'
```

To switch a subscription to `cbu`, send `payment_type` too:

```shell
curl -s -X PATCH https://<subdomain>.boxful.io/api/v1/subscriptions/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "subscription": {
      "default_payment_method_id": 512,
      "default_payment_method_type": "BankAccount",
      "payment_type": "cbu"
    }
  }'
```

The response is the updated subscription, with the new method in `payment_method`. The change charges nothing: the scheduled invoice is collected with the new method.

- A payment method of another customer returns **422** and changes nothing.
- Choose an `active` card that has not expired: the request does not validate the card you send.
- Do not change `payment_type` while the subscription has an invoice in `dunning`: the request is accepted, but that invoice does not follow the change. After a switch to `cbu` it can no longer be collected automatically; after a switch to `individual_payment` it is still charged to the card.
- A `cbu` subscription cannot be moved directly to a card.
- To move an `individual_payment` subscription to a card, send the card first, and `"payment_type": "credit_card"` in a second request. `payment_type` is checked against the payment method the subscription already has, so both in one request return **422** with `The customer has no credit card` when that method is not a card.

#### Pause and scheduled reactivation

Pause a subscription with `"status": "paused"`. Send `reactivate_on` in the same request to schedule its reactivation; without it the pause is indefinite.

```shell
curl -s -X PATCH https://<subdomain>.boxful.io/api/v1/subscriptions/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "subscription": {
      "status": "paused",
      "reactivate_on": "2026-12-01"
    }
  }'
```

- Only an `authorized` subscription can be paused; otherwise the response is **422**.
- A subscription with an unresolved charge cannot be paused: an invoice in `dunning`, `pending` or `review`, a charge attempt in progress, or a payment awaiting confirmation. The response is **422**; retry once the charge is resolved. An `unpaid` invoice does not block the pause.
- No charges are attempted while the subscription is paused.
- Reactivate a paused subscription with `"status": "authorized"`. The paused span is never billed:
  - If the last paid period has not ended yet, the next charge is at its end and the billing day does not change.
  - Otherwise the first charge follows the rules of a new subscription: it is collected in the next daily charge run, or, for fixed-day plans whose first payment is deferred, on the next debit date. Fixed-day plans that charge the first payment immediately are collected in the next daily charge run and then return to their debit date. For monthly plans without a fixed day, the reactivation day becomes the new billing day.
- `reactivate_on` must be a future date. It is accepted only on a paused subscription or in the request that pauses it; otherwise the response is **422**.
- While the subscription is paused, send a new `reactivate_on` to move it. Sending `null` does not remove it: reactivate the subscription manually instead.
- `cancel_on` must be later than `reactivate_on`, whichever of the two is set first; otherwise the response is **422**.
- Reactivating (`"status": "authorized"`) or cancelling the subscription discards its `reactivate_on`.
- On the scheduled date, early in the morning (Argentina time) and before that day's charges, the subscription is reactivated with the same rules as a manual reactivation, and the usual `subscription.authorized`, `subscription.reactivated` and `subscription.update` webhooks are sent.
- Setting or changing `reactivate_on` sends a `subscription.update` webhook.

To add a plan line, see [Create a subscription item](subscription-items.md#create-a-subscription-item). To change a plan line by item id, see [Update a subscription item](subscription-items.md#update-a-subscription-item). On a one-item subscription while the account is still in **single-item** write mode, nested `plan_id` / `plan_quantity` / `delivery_price_item_id` use this same cart-version write path. `external_reference` on the item is a row update and does not process a cart.

To remove an item, see [Delete a subscription item](subscription-items.md#delete-a-subscription-item). Deleting the last item returns **422** and does not leave an itemless subscription.

A change that applies a new version (plan, delivery, coupon, payment type or payment method) and would leave a `credit_card` subscription without a credit card, or a `cbu` subscription without a bank account, returns **422** and changes nothing. To send one, see [Change the payment method](#change-the-payment-method). A subscription still in checkout (`unselected`) can take such a change, or be cancelled, without one, since checkout adds its payment method; the same change moving it to another status needs it. Unless the request sends `payment_type: "credit_card"`, which has [its own error](#change-the-payment-method), the error is:

```json
{
  "errors": ["The subscription has no payment method for its payment type"]
}
```

#### Multi-item write mode

When Boxful enables **multi-item write mode** for your account (one-way), legacy parent/cart writes to `plan_id`, `delivery_price_item_id`, or non-metered `plan_quantity` return **409**:

```json
{
  "errors": ["use /api/v1/subscriptions/:id/items"]
}
```

- Default is **single-item** write mode: the fields above keep working on this endpoint for subscriptions with at most one item.
- On a subscription with **more than one item**, the fields above return the same **409** in either write mode, whether or not multi-plan subscriptions is enabled for your account: a parent PATCH has no single plan line to change. Use [Update a subscription item](subscription-items.md#update-a-subscription-item) instead.
- **Metered** `plan_quantity` (consumption reporting) is still accepted on this endpoint. On subscriptions with **more than one item** and multi-plan subscriptions enabled, parent PATCH applies to the sole metered item when there is exactly one (including preset siblings); when **two or more metered items** exist, parent PATCH returns **409**:

```json
{
  "errors": [
    "Plan quantity cannot be updated at the subscription level when multiple metered items exist; use /api/v1/subscriptions/:id/items"
  ]
}
```

Use [Update a subscription item](subscription-items.md#update-a-subscription-item) with the target metered item id instead.
- Metadata, status, coupon, and other non-item fields continue to return **200**.
- After the flip, plan-line changes use nested [Subscription Items](subscription-items.md) on **one-item** and **multi-item** subscriptions alike: parent PATCH with `plan_id` or `delivery_price_item_id` returns **409**, while nested PATCH on `/items/:item_id` returns **200** and processes a new `current_version`. Metered `plan_quantity` and `external_reference` follow the same rules as before the flip on supported routes — see [Compatibility](subscription-items.md#compatibility).
