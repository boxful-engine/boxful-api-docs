# Subscription Items

> **Restricted**: Nested item routes require the `multi_plan_subscriptions` feature. Contact your Boxful representative for access.

A subscription item is one plan line on a subscription (`plan_id`, quantity, delivery, and optional `external_reference` and `label`). Read `items[]` on [Subscriptions](subscriptions.md#get-a-subscription) list/show.

On a **single-item** subscription, `plan_id`, `plan_quantity`, and `delivery_price_item_id` use the same write path as [Update a subscription](subscriptions.md#update-a-subscription): a new cart version is processed so the invoiceable cart (`current_version`) moves with the item. `external_reference` and `label` are stored on the item row and do not process a cart.

When Boxful enables **multi-item write mode** for your account, legacy parent/cart writes (`plan_id`, non-metered `plan_quantity`, `delivery_price_item_id`) on the subscription and cart endpoints return **409**. Use this nested route for plan-line changes on one-item subscriptions — including after the flip, when parent/cart PATCH with those billing fields still returns **409** but nested PATCH returns **200** and processes `current_version`.

On a **multi-item subscription** (more than one item), `plan_id` and `delivery_price_item_id` update that item and process a new invoiceable cart (`current_version`), same as a single-item plan change. Sibling items are not mutated. Sibling-incompatible plans return **422**. **`plan_quantity`** on a **metered** item is allowed — consumption is stored on that item row and propagated to the live invoiceable cart; preset siblings are unchanged. **`plan_quantity`** on a **preset per-unit** item changes its units: it must be one of the plan's allowed quantities (**422** otherwise, also for `0` unless the plan's list starts at 0) and processes a new `current_version`, like a plan change. **`plan_quantity`** on a **flat** item returns **409**, unless the same request moves the item to another plan with `plan_id`.

On any subscription, a `plan_id` that moves an item to another plan decides its quantity the same way:

- To a **preset** per-unit plan: the item takes the sent quantity, and a quantity off the plan's allowed list returns **422**. When it is omitted or `0`, an item coming from a preset plan keeps its current quantity if the new plan allows it; any other item takes the plan's minimum. On a multi-item subscription, a new version of the item's own plan that no longer allows its quantity returns **422** instead of lowering it.
- To a **metered** plan: usage starts at the sent quantity, or at `0` when it is omitted. An item already on a metered plan keeps its usage when the quantity is omitted. A quantity of units is never billed as usage.
- To a **flat** plan: the quantity is `0`, and a sent `plan_quantity` is ignored.

`external_reference` and `label` can still be updated on any item.

- [Compatibility](#compatibility)
- [Billing](#billing)
- [Fields](#fields)
- [Error responses](#error-responses)
- [Endpoints](#endpoints)
  - [Create a subscription item](#create-a-subscription-item)
  - [Update a subscription item](#update-a-subscription-item)
  - [Delete a subscription item](#delete-a-subscription-item)

## Compatibility

Two account settings work together:

| Setting | Role |
|---|---|
| Multi-plan subscriptions (enabled by Boxful) | Required for all nested `/items` write routes. |
| Multi-item write mode (enabled by Boxful, one-way) | API write contract. Default is **single-item**; Boxful switches your account to **multi-item** when you are ready for 2+ items. |

| Operation | `single_item` write mode | `multi_item` write mode |
|---|---|---|
| `GET` subscription `items[]` | Present on list/show | Same |
| `PATCH /subscriptions/:id` with `plan_id` / `delivery_price_item_id` / non-metered `plan_quantity` | Allowed on N<=1; **409** on N>1 | **409** — use nested `/items` |
| `POST /subscriptions/:id/items` (first item on itemless sub) | **201** — parent legacy columns hydrated from the sole item; `current_version` moves | Same |
| `POST /subscriptions/:id/items` (append 2nd item) | **409** — ask Boxful to enable multi-item write mode first | **201** — the new item is added to the [scheduled invoice](#create-a-subscription-item), if there is one |
| `PATCH /subscriptions/:id/items/:id` `plan_id` / `delivery_price_item_id` on N>1 sub | **200** — processes `current_version` for that line | Same |
| `PATCH /subscriptions/:id/items/:id` `plan_quantity` on N>1 sub | **200** on per-unit items: metered consumption, or the units of a preset plan | Same — **409** on flat items, unless the request also moves the item to another plan |
| `PATCH /subscriptions/:id` metered `plan_quantity` on N>1 sub | **200** when exactly one metered item; **409** when two or more (message directs to nested `/items`) | Same — use nested `/items/:id` to target a specific metered item |
| `PATCH /subscriptions/:id/items/:id` `plan_id` / `delivery_price_item_id` on N=1 sub | **200** — processes `current_version` | **200** — same cart-version path as single-item write mode |
| `PATCH /subscriptions/:id/items/:id` `external_reference` on N=1 sub | **200** | **200** |
| `PATCH` / `POST` `external_reference` on N>1 sub | **200** | **200** |
| `DELETE /subscriptions/:id/items/:id` (last item) | **422** — cancel or change plan instead | Same |
| Duplicate `plan_id` on one subscription | Not reachable (max 1 item) | Allowed |
| `external_reference` uniqueness | Per account when present | Same |

## Billing

A subscription with two or more items gets one invoice and one charge for the total, with at least one [invoice line](invoices.md#invoiceitem) per item.

This requires multi-plan subscriptions to stay enabled for the account. While it is disabled, Boxful does not charge the invoices of active subscriptions with two or more items, `dunning` retries included, and creates no new ones. An invoice that already exists can still be collected by direct debit by bank file, or paid by the customer through its payment link. After multi-plan subscriptions is enabled again, contact Boxful about any of these subscriptions left without a scheduled invoice.

## Fields

| Field | Type | Required | Read/Write | Notes |
|---|---|---|---|---|
| `id` | integer | `true` | Read | Stable item id |
| `object` | string | - | Read | Always `SubscriptionItem` |
| `plan_id` | integer | `true` on create | Read/Write | Must belong to the same account. Required on create. On update, processes a new `current_version` (N=1 and N>1). Sibling-incompatible plans return **422** |
| `plan_quantity` | float | - | Read/Write | A negative number returns **422** on every plan, except in a request that moves the item to a flat plan, which ignores the quantity. A flat item of a subscription with more than one item takes no quantity (see **409** below). On a preset per-unit plan it must be one of the plan's allowed quantities (min to max in steps); omitted or `0` on create stores the plan's minimum, any other value off the list returns **422**. **Metered** consumption: on single-item subscriptions uses the same path as parent PATCH; on multi-item subscriptions it writes the item row and live cart qty, not the parent column. **Preset units** on a multi-item subscription process a new `current_version`; there a sent `0` returns **422** unless the plan's list starts at 0. **409** for flat items when the subscription has more than one item, except together with a `plan_id` that moves the item to another plan, which decides the quantity as described [above](#subscription-items). A value that is not a number returns **422** |
| `delivery_price_item_id` | integer | - | Read/Write | Must belong to the same account. Same presence rules as parent PATCH (required when the plan is deliverable). On create, when omitted for a deliverable plan, the item takes the subscription's delivery price, then another item's; on a subscription past checkout (`status` other than `unselected`) on an account with zero-cost delivery, the zero-cost one. A deliverable item on a subscription past checkout that ends up without one returns **422** (`Precio de entrega no puede estar en blanco`), on create and on an update that sends `null` or moves the item to a deliverable plan. An update that moves an item without one to a deliverable plan on a subscription past checkout resolves it like create first. While the subscription is in checkout (`unselected`) the item may stay without one until the customer picks it. On update, same `current_version` move as `plan_id` |
| `external_reference` | string | - | Read/Write | Unique per account when present. Blank is stored as `null`. Allowed on single-item and multi-item subscriptions. On write, `client_external_reference` is accepted as an alias (same as subscription/cart parent resources). |
| `label` | string | - | Read/Write | Human-facing name for the item, for example to tell apart two items on the same plan. Checkout shows it in place of the plan name. Not unique. At most 255 characters (**422** otherwise). Surrounding whitespace is trimmed; blank is stored as `null`. Omit it to leave the current value unchanged. Does not process a cart. |

## Error responses

Failed writes return a JSON body with an `errors` array of human-readable strings:

```json
{
  "errors": ["Cannot add items to a cancelled subscription"]
}
```

When `multi_plan_subscriptions` is not enabled, write requests return **403** with:

```json
{
  "errors": ["Multi-plan subscriptions are not enabled for this account"]
}
```

The gate runs after the subscription and item ids in the URL are loaded, so an unknown subscription or item on the path may still return **404** before **403**. Body fields such as `plan_id` and `delivery_price_item_id` are not resolved when the feature is disabled — invalid ids in the JSON body also return **403**, not **404**.

When the feature is enabled, **404** applies to subscription, item, plan, or delivery ids that do not belong to the account. **422** and **409** responses use the same `errors` array shape.

## Endpoints

### Create a subscription item

- `POST /api/v1/subscriptions/{subscription_id}/items`

**Alternative identification**: the parent `{subscription_id}` accepts `?identifier=external_reference`, same as [Get a subscription](subscriptions.md#get-a-subscription).

Duplicate `plan_id` is allowed.

Returns **201** and the new item.

Returns **403** when `multi_plan_subscriptions` is not enabled for the account.

Returns **404** when the feature is enabled and the subscription is not in the account, or when `plan_id` does not belong to the account.

Returns **409** when the account is still in **single-item** write mode and the subscription already has an item. Ask Boxful to enable multi-item write mode before appending a second item. A concurrent first-item create that loses the row lock also returns **409**.

The first item on an itemless subscription hydrates parent `plan_id`, `delivery_price_item_id`, and `plan_quantity` from the sole item and moves the invoiceable cart (`current_version`) with that item. In **single-item** write mode that uses the same path as [Update a subscription](subscriptions.md#update-a-subscription). In **multi-item** write mode the nested create path reconciles cart lines in place (not a legacy parent PATCH).

Appending a second item (**multi-item** write mode only) adds its line to the pending and `current_version` carts, without processing a new cart version. Top-level `plan_id`, `plan_quantity` and `delivery_price_item_id` become `null` on the subscription and its carts. If the subscription has a **scheduled** invoice, Boxful rebuilds it in the background to include the new item; on a paused subscription, that happens when it is reactivated. Invoices in any other status do not change.

Returns **422** when `plan_id` is missing or blank, or when the item cannot be saved (cancelled subscription, sibling-incompatible plan, a preset `plan_quantity` outside the plan's allowed list, validation errors).

###### Example request

```shell
curl -s -X POST https://<subdomain>.boxful.io/api/v1/subscriptions/14039/items \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "plan_id": 88,
    "plan_quantity": 2,
    "delivery_price_item_id": 4,
    "external_reference": "kid-a",
    "label": "Kid A"
  }'
```

###### Example response

```json
{
  "id": 13,
  "object": "SubscriptionItem",
  "plan_id": 88,
  "plan_quantity": 2.0,
  "delivery_price_item_id": 4,
  "external_reference": "kid-a",
  "label": "Kid A"
}
```

### Update a subscription item

- `PATCH /api/v1/subscriptions/{subscription_id}/items/{item_id}`

**Alternative identification**: the parent `{subscription_id}` accepts `?identifier=external_reference`, same as [Get a subscription](subscriptions.md#get-a-subscription).

Returns **404** when the subscription is not in the account, or when `item_id` is not an item on that subscription.

Returns **403** when `multi_plan_subscriptions` is not enabled for the account.

Returns **409** when `plan_quantity` is sent on a **flat** item and the subscription has more than one item, unless the same request moves the item to another plan with `plan_id`. A plan change decides the quantity as described [above](#subscription-items): a preset value off the plan's allowed list returns **422**, and a value that is not a number returns **422**.

On a **one-item** subscription after multi-item write mode is enabled, `plan_id` and `delivery_price_item_id` process a new invoiceable cart (`current_version`), same as in single-item write mode. Parent PATCH with those fields still returns **409** — use this nested route instead.

On multi-item subscriptions, `plan_id`, `delivery_price_item_id` and the units of a preset per-unit item write the durable item row and process a new `current_version` cart (item identity stays stable). When the subscription already has a **scheduled** invoice, Boxful re-points that invoice to the new `current_version` (same behavior as [Delete a subscription item](#delete-a-subscription-item) when promotion leaves one item). A change of units is not prorated and leaves issued invoices as they are. Metered `plan_quantity` writes the item row and propagates to the pending cart and `current_version` cart lines for that item without processing a new version. The parent `plan_id` / `plan_quantity` columns stay nil.

Returns **422** when the item cannot be saved (cancelled subscription, sibling-incompatible plan, validation errors).

**Webhooks:** a request that changes the item (`plan_id`, `plan_quantity`, `delivery_price_item_id`, `external_reference` or `label`) sends one `subscription.update` [webhook](webhooks.md) whose `items[]` shows the update, whatever the number of items. A request that changes nothing sends none.

###### Example request (plan change)

```shell
curl -s -X PATCH https://<subdomain>.boxful.io/api/v1/subscriptions/14039/items/12 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "plan_id": 88,
    "plan_quantity": 2,
    "delivery_price_item_id": 4,
    "external_reference": "kid-a",
    "label": "Kid A"
  }'
```

###### Example request (metered consumption on a multi-item subscription)

```shell
curl -s -X PATCH https://<subdomain>.boxful.io/api/v1/subscriptions/14039/items/12 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "plan_quantity": 25 }'
```

###### Example response

```json
{
  "id": 12,
  "object": "SubscriptionItem",
  "plan_id": 88,
  "plan_quantity": 2.0,
  "delivery_price_item_id": 4,
  "external_reference": "kid-a",
  "label": "Kid A"
}
```

### Delete a subscription item

- `DELETE /api/v1/subscriptions/{subscription_id}/items/{item_id}`

**Alternative identification**: the parent `{subscription_id}` accepts `?identifier=external_reference`, same as [Get a subscription](subscriptions.md#get-a-subscription).

Returns **204** with an empty body.

Returns **404** when the subscription is not in the account, or when `item_id` is not an item on that subscription.

Returns **403** when `multi_plan_subscriptions` is not enabled for the account.

Returns **422** when the item is the last one on the subscription (`single_item` and `multi_item`). This endpoint does not leave an itemless subscription. Cancel the subscription, or [update the item](#update-a-subscription-item) to another plan.

Returns **422** when the subscription is cancelled.

When the delete leaves **one** item, a new invoiceable cart (`current_version`) is processed from the remaining item. The subscription's top-level `plan_id`, `delivery_price_item_id` and `plan_quantity` take the remaining item's values.

When **two or more** items remain on a subscription past checkout, a new `current_version` is processed from the remaining items, so the removed item stops being billed from the next invoice; the scheduled invoice is rebuilt from that cart (on a paused subscription, when it is reactivated). The subscription's top-level plan fields stay `null`. An `unselected` subscription keeps composing its pending cart instead. The subscription `amount` is recalculated and one `subscription.update` is sent when it changes.

Invoice lines and processed cart links keep their rows; `subscription_item_id` is nullified. This is not an archive.

###### Example request

```shell
curl -s -X DELETE https://<subdomain>.boxful.io/api/v1/subscriptions/14039/items/12 \
  -H "Authorization: Bearer $TOKEN"
```
