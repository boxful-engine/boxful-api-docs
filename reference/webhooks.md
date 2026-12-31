# Webhooks

- [Webhook authenticity verification](#webhook-authenticity-verification)
- [Custom headers](#custom-headers)
- [Events list](#events-list)
- [Webhook structure](#webhook-structure)

You can configure a webhook endpoint via the dashboard.

Your endpoint must return a 2xx HTTP status code to let us know that you received the webhook notification successfully. Return a 2xx status code quickly — your endpoint should return before any complex logic that could cause a timeout.

If we don't receive a 2xx response code, we retry calling your webhook with an increasing delay for the next couple of days. After that we mark the event as failed and stop trying to send it. After multiple days without receiving any 2xx responses, your endpoint may be disabled.

## Webhook authenticity verification

You can opt-in to receive a signature with each webhook request to verify the authenticity and integrity of the information sent to your endpoint.

To receive the signature, an Admin generates the `signature_key` in the console, in **Integraciones › Desarrollador › Editar webhook**, section **Llave de firma**, and copies it from there. **Regenerar llave** replaces it: from then on every webhook is signed with the new key.

The signature is computed using the HMAC algorithm with `SHA256` and the `signature_key` of your account. The signature is sent in the `Boxful-Signature` header. The timestamp of the request is sent in the `Request-Timestamp` header.

To verify the signature:

1. **Extract the HMAC** from the `Boxful-Signature` header.
2. **Extract the timestamp** from the `Request-Timestamp` header.
3. **Get the payload** of the request body as a string.
4. **Generate your own HMAC** using the same `signature_key` and `SHA256`, from the string `timestamp.payload` (e.g., `"1609459200.{\"event\":\"event.type\",\"data\":{\"id\":\"1234567890\",\"status\":\"pending\"}}"`).
5. **Compare the HMACs**. If they match, the request is authentic and has not been tampered with.

## Custom headers

If your endpoint requires its own header, such as an API key or an `Authorization` header, an Admin adds it in **Editar webhook**, section **Headers**. Boxful sends it with every webhook request. Custom headers require an `https://` endpoint, and changing the endpoint to another server deletes them. A webhook has up to 5 custom headers, and the headers Boxful already sends (`Accept`, `Boxful-Signature`, `Content-Length`, `Content-Type`, `Host`, `Request-Timestamp`) cannot be used.

## Events list

Boxful API currently supports and sends the following events:

| Event | Description |
|---|---|
| `base_plan.created` | A base plan was created |
| `base_plan.update` | A base plan was updated |
| `customer.created` | A customer was created |
| `customer.update` | A customer was updated |
| `invoice.dunning` | An invoice entered dunning |
| `invoice.paid` | An invoice was paid |
| `invoice.unpaid` | An invoice was marked unpaid. Sent under the same condition as `invoice.update` |
| `invoice.update` | An invoice was updated. For the invoices of a subscription's own periods, sent only while the subscription is `authorized`; for [payment instruction](payment-instructions.md) invoices, always sent |
| `order.created` | An order was created |
| `order.paid` | An order was paid |
| `order.unpaid` | An order was marked unpaid |
| `order.update` | An order was updated |
| `payment.charged_back` | A payment was charged back |
| `payment.failed` | A payment failed |
| `payment.succeed` | A payment succeeded |
| `plan.created` | A plan was created |
| `plan.update` | A plan was updated |
| `refund.approved` | A refund was approved |
| `refund.created` | A refund was created |
| `refund.failed` | A refund failed |
| `subscription.authorized` | A subscription was authorized |
| `subscription.cancelled` | A subscription was cancelled. `cancellation_type` tells an `immediate` cancellation from an `end_of_period` one, and `cancellation_reason` keeps the reason given when it was scheduled. `next_invoice` is the invoice that was scheduled at cancellation, or `null` when none was: see [`next_invoice`](subscriptions.md#fields) |
| `subscription.completed` | A subscription was completed. `next_invoice` is the invoice that was scheduled when it completed, as in `subscription.cancelled` |
| `subscription.in_trial` | A subscription entered trial |
| `subscription.paused` | A subscription was paused |
| `subscription.reactivated` | A subscription was reactivated |
| `subscription.update` | A subscription was updated, including when its cancellation or reactivation is scheduled or rescheduled (`cancel_on`, `reactivate_on`) |

## Webhook structure

| Field | Notes |
|---|---|
| `api_version` | - |
| `event_type` | One of the events listed above |
| `occurred_at` | Timestamp of when the event occurred |
| `content` | Key-value pair where the key is the object name and the value is the full resource. E.g., a `customer` key holds a Customer resource. Refer to each resource documentation for the complete payload. |

**Subscription items:** `subscription.*` payloads always include `items[]`, one element per plan line, with the same fields as [Get a subscription](subscriptions.md#get-a-subscription) (`id`, `object`, `plan_id`, `plan_quantity`, `delivery_price_item_id`, `external_reference`, `label`). Read plan lines from `items[]`: it has the same shape whether the subscription has one item or several, and each item's `id` is the one [Update a subscription item](subscription-items.md#update-a-subscription-item) takes. On a one-item subscription, top-level `plan_id`, `base_plan_id`, `plan_quantity` and `delivery_price_item_id` are still filled in. On a subscription with two or more items they can be `null`. Payloads omit `items[]` only when the account has `modo_payload` enabled.

When an invoice closes, metered items go back to `plan_quantity: 0` for the next period, and Boxful sends one `subscription.update` with the reset quantities in `items[]`. An item whose quantity changed after the invoice closed, or after its payment was approved while it was still `scheduled`, keeps it. Changing an item (through [Update a subscription item](subscription-items.md#update-a-subscription-item) or the dashboard) also sends one `subscription.update` with the updated `items[]`; a request that changes nothing sends none. See [Multi-Item Subscriptions](../how-to-guides/multi-item-subscriptions.md).

###### Example payload

```json
{
  "api_version": "v1",
  "event_type": "subscription.update",
  "occurred_at": "2022-05-04T10:11:06.000-03:00",
  "content": {
    "subscription": {
      "id": 5,
      "object": "Subscription",
      "plan_id": 12,
      "plan_quantity": 1.0,
      "items": [
        {
          "id": 31,
          "object": "SubscriptionItem",
          "plan_id": 12,
          "plan_quantity": 1.0,
          "delivery_price_item_id": null,
          "external_reference": null,
          "label": null
        }
      ],
      "...": "..."
    }
  }
}
```

**Invoice lines:** every line in `invoice_items` (in `invoice.*` payloads and in invoices embedded in other payloads) carries `subscription_item_id`, the id of the subscription item it bills, or `null` when not applicable. Use it to map lines to items on multi-item subscriptions, including two items on the same plan. Each line also carries `adjustment_amount` and `adjustments`, the adjustment credit notes that lowered it; an adjustment sends `invoice.update`, never a `credit_note.*` event. These fields are omitted when the account has `modo_payload` enabled. See [InvoiceItem](invoices.md#invoiceitem).
