# Invoices

An Invoice has many Payments, many InvoiceItems and many Discounts.

- [Embedded Resources](#embedded-resources)
- [Fields](#fields)
- [Endpoints](#endpoints)
  - [List all invoices](#list-all-invoices)
  - [Get an invoice](#get-an-invoice)
  - [Update an invoice](#update-an-invoice)

## Embedded Resources

### InvoiceItem

An InvoiceItem belongs to an Invoice. These are the individual items that make up an Invoice. Invoice items can only be accessed through their invoice — this resource has no endpoints.

| Field | Type | Read/Write | Notes |
|---|---|---|---|
| `id` | integer | Read | - |
| `object` | string | Read | Resource type |
| `amount` | float | Read | - |
| `base_amount` | float | Read | - |
| `base_plan_id` | integer | Read | On plan-backed lines (`item_type` = `Plan`) and on other lines when `subscription_cart_item_id` is set. Omitted when the account has `modo_payload` enabled. |
| `base_plan_code` | string | Read | Same lines as `base_plan_id`. Omitted when the account has `modo_payload` enabled. |
| `category` | integer | Read | Valid values: `article`, `flat_fee`, `delivery_price`, `setup_fee`, `per_unit` |
| `currency` | string | Read | - |
| `description` | string | Read | - |
| `discounted_amount` | float | Read | - |
| `item_type` | string | Read | - |
| `item_id` | integer | Read | - |
| `subscription_item_id` | integer \| null | Read | Id of the [subscription item](subscription-items.md) this line bills. Always present (`null` when not applicable), on single-item and multi-item subscriptions alike: use it to map lines to items, especially when two items share a plan. Every line of one item (`flat_fee`, `per_unit`, `delivery_price`, `setup_fee`) carries the same id. `null` on payment-instruction invoices, on lines not linked to an item, and after the item is deleted (the line keeps its other fields; no `invoice.update` webhook is sent for that change). Omitted when the account has `modo_payload` enabled. |
| `adjustment_amount` | float | Read | What adjustments took off this line: the sum of its standing adjustment credit notes, `0` when none. Every line satisfies `amount = base_amount - discounted_amount - adjustment_amount`. An adjustment is never a coupon discount: `discounted_amount` does not include it. Omitted when the account has `modo_payload` enabled. |
| `adjustments` | array | Read | Each adjustment credit note that lowered this line, applied or voided: `credit_note_id`, `status` (`applied` or `voided`; a voided one no longer counts in `adjustment_amount`), `reason` (`billing_error`, `commercial_agreement`, `other`), `amount` (float), `created_at` and `voided_at` (`null` while applied). The merchant's internal note is never included. Adjustments are made in the back office, not through the API, and send no `credit_note.*` webhook: an `invoice.update` reports the new amounts. Omitted when the account has `modo_payload` enabled. |

### Discount

A Discount belongs to an Invoice. Discounts can only be accessed through their invoice — this resource has no endpoints.

| Field | Type | Read/Write | Notes |
|---|---|---|---|
| `object` | string | Read | Resource type |
| `discount_type` | string | Read | - |
| `discount_id` | integer | Read | - |
| `code` | string | Read | - |
| `promotion_type` | string | Read | Valid values: `percent_off`, `amount_off` |
| `amount` | float | Read | - |

## Fields

| Field | Type | Required | Read/Write | Notes |
|---|---|---|---|---|
| `id` | integer | `true` | Read | - |
| `object` | string | - | Read | Resource type |
| `amount` | float | `true` | Read | Calculated automatically |
| `created_at` | datetime | - | Read | - |
| `currency` | string | - | Read | - |
| `customer_id` | integer | `true` | Read | - |
| `discounts` | array | - | Read | Array of Discount resources representing Plan or Coupon discounts |
| `due_date` | date | `true` | Read | - |
| `invoice_items` | array | - | Read | Array of InvoiceItem resources that compose the Invoice |
| `last_attempt_date` | date | - | Read | - |
| `next_attempt_date` | date | - | Read | - |
| `paid_at` | datetime | - | Read | - |
| `reason_id` | integer | - | Read | The associated resource's id |
| `reason_type` | string | - | Read | Valid values: `Subscription`, `SubscriptionCart`, `PaymentInstruction` |
| `status` | string | `true` | Read and Write (only update) | Valid values: `cancelled`, `charged_back`, `dunning`, `paid`, `pending`, `refunded`, `scheduled`, `unpaid` |
| `updated_at` | datetime | - | Read | - |
| `customer_doc_number` | string | - | Read | Customer's document number |
| `customer_doc_type` | string | - | Read | Customer's document type |
| `customer_email` | string | - | Read | Customer's email |
| `customer_external_reference` | string | - | Read | Customer's external reference |

## Endpoints

### List all invoices

- `GET /api/v1/invoices`

#### Filtering options

| Field | Valid operators | Valid filter values |
|---|---|---|
| `status` | `is`, `is_not` | Invoice statuses |
| `due_date` | `is`, `gt`, `lt` | `YYYY-MM-DD` |
| `customer_id` | `is` | - |
| `paid_at` | `gt`, `lt` | `YYYY-MM-DD` |

###### Example request

```shell
curl -s "https://<subdomain>.boxful.io/api/v1/invoices?status[is]=paid&due_date[gt]=2020-08-01&due_date[lt]=2020-10-01" \
  -H "Authorization: Bearer $TOKEN"
```

###### Example response

```json
{
  "data": [...],
  "meta": {
    "total": 34,
    "per_page": 25,
    "pages": 2
  },
  "links": {
    "self": "https://<subdomain>.boxful.io/api/v1/invoices?page=1",
    "first": "https://<subdomain>.boxful.io/api/v1/invoices?page=1",
    "prev": null,
    "next": "https://<subdomain>.boxful.io/api/v1/invoices?page=2",
    "last": "https://<subdomain>.boxful.io/api/v1/invoices?page=2"
  }
}
```

### Get an invoice

- `GET /api/v1/invoices/{invoice_id}`

###### Example request

```shell
curl -s https://<subdomain>.boxful.io/api/v1/invoices/1 \
  -H "Authorization: Bearer $TOKEN"
```

###### Example response

```json
{
  "id": 1,
  "object": "Invoice",
  "amount": 90.0,
  "created_at": "2020-09-30T17:26:38.698-03:00",
  "currency": "ARS",
  "customer_id": 33,
  "discounts": [
    {
      "object": "Discount",
      "discount_type": "Coupon",
      "discount_id": 1,
      "code": "NEW_COUPON",
      "promotion_type": "percent_off",
      "amount": 10
    }
  ],
  "due_date": "2020-10-22",
  "invoice_items": [
    {
      "id": 3,
      "object": "InvoiceItem",
      "amount": 90.0,
      "base_amount": 100.0,
      "base_plan_id": 1,
      "base_plan_code": "default",
      "category": "flat_fee",
      "currency": "ARS",
      "description": "Default plan description",
      "discounted_amount": 10.0,
      "item_type": "Plan",
      "item_id": 1,
      "subscription_item_id": 7,
      "adjustment_amount": 0.0,
      "adjustments": []
    }
  ],
  "last_attempt_date": null,
  "next_attempt_date": null,
  "paid_at": null,
  "reason_id": 33,
  "reason_type": "Subscription",
  "status": "scheduled",
  "updated_at": "2020-09-30T17:26:38.698-03:00"
}
```

### Update an invoice

- `PATCH /api/v1/invoices/{invoice_id}`

Only `status` changes are supported. Accepted target values are `cancelled` and `unpaid`.

#### Valid transitions

| From | To | Conditions |
|---|---|---|
| `scheduled` | `cancelled` | - |
| `pending` | `cancelled` | - |
| `dunning` | `unpaid` | No pending payment resolution |
| `dunning` | `cancelled` | Only when pending third-party collection, or while a DEBIN waits for the customer's bank (see below) |
| `unpaid` | `cancelled` | - |

While a charge of the invoice is in progress, the request answers `422` and the invoice stays as it was: retry once the charge has a result. The exception is cancelling an invoice whose DEBIN waits for the customer's bank (see below).

###### Example request

```shell
curl -s -X PATCH https://<subdomain>.boxful.io/api/v1/invoices/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "invoice": { "status": "cancelled" } }'
```

###### Example response

Returns the updated Invoice resource.

Cancelling an invoice whose DEBIN is still waiting for the customer's bank answers `202 Accepted` with the invoice still `dunning`: Boxful first cancels the DEBIN at BIND, then cancels the invoice, and an `invoice.update` webhook reports it.

###### Error responses

```json
// 400 Bad Request
{ "error": "Only 'cancelled' and 'unpaid' status changes are supported" }

// 422 Unprocessable Entity
{ "errors": ["Estado cannot transition from paid to unpaid"] }

// 422 Unprocessable Entity, while a charge of the invoice is in progress
{ "errors": ["Estado cannot be changed while a charge is in progress"] }
```
