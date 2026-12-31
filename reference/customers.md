# Customers

A Customer represents an end-user within an account. Depending on your account setup other fields may be required.

- [Embedded Resources](#embedded-resources)
- [Fields](#fields)
- [Endpoints](#endpoints)
  - [List all customers](#list-all-customers)
  - [Get a customer](#get-a-customer)
  - [Create a customer](#create-a-customer)
  - [Update a customer](#update-a-customer)
  - [Create a customer's login token](#create-a-customers-login-token)

## Embedded Resources

### Address

| Field | Type | Notes |
|---|---|---|
| `city` | string | - |
| `additional_info` | string | - |
| `postal_code` | string | - |
| `unit_number` | string | - |
| `street_number` | string | - |
| `state` | string | - |
| `street` | string | - |

### CustomField

Custom fields allow storing additional information for customers.

| Field | Type | Notes |
|---|---|---|
| `name` | string | The field name |
| `field_type` | string | Type of field: `string`, `text`, `date`, or `list` (a dropdown list) |
| `content_string` | string | **DEPRECATED** Value for string and list type fields |
| `content_text` | string | **DEPRECATED** Value for text type fields |
| `content_date` | string | **DEPRECATED** Value for date type fields (format: YYYY-MM-DD) |
| `value` | string/date | Value for string, text, date, or list type fields |

**Note**: When updating custom fields by name, the system will automatically match existing fields or create new ones. The `value` attribute provides a simpler, more consistent API compared to the `content_*` fields and is recommended for new integrations.

#### List fields

A `list` field holds one of the options the merchant set up for it in the console, and its `value` is that option's text.

- When you write a list field, `value` must match one of its **active** options exactly, including case and spaces. Any other value, or an option the merchant archived, is rejected with `422 Unprocessable Entity` and an error naming the field and the value, for example `"Campo personalizado Vendedor: «Juancito» no es una opción activa"`.
- The `name` of a list field is matched ignoring case: a value sent as `vendedor` is saved in the list `Vendedor`, and read back under that name. If one request sends the same list under several casings, the exact name wins; with no exact name, the last one does. If the customer already holds a value under both `Vendedor` and `vendedor`, only `Vendedor` changes: the other one is still returned, and no later request changes it. Fields of any other type match by exact name, and a name that matches a configured field exactly always goes to that field.
- A field that is optional or hidden in the checkout also accepts an empty `value`.
- Omit `field_type`, and it is taken from the field's configuration. If you send it for a new value, it must match: `list` for a list field, also when its `name` comes in another casing, and never `list` for any other field. Otherwise the request is rejected with `422`, for example `"Campo personalizado Vendedor es una lista desplegable: usá el tipo list"`.
- A customer keeps an option the merchant archived after it was chosen. Sending that same value again in an update is accepted, so you can send back the customer as you read it.
- A value a customer had before the field became a list (for example, from a deleted field with the same name, in any casing) becomes a list value when you update it, and the new `value` must be an active option.

## Fields

| Field | Type | Required | Read/Write | Notes |
|---|---|---|---|---|
| `id` | integer | - | Read | - |
| `object` | string | - | Read | Resource type |
| `address` | json | true | Read/Write (only create) | Address resource |
| `area_code` | string | `true` if Phone is a required field during checkout | Read/Write | 1-5 digits. No symbols |
| `birthdate` | date | - | Write | - |
| `custom_fields` | array | true if present | Read/Write | Array of CustomField resources |
| `description` | text | - | Write | - |
| `doc_number` | string | - | Write | - |
| `doc_type` | string | - | Write | - |
| `email` | string | `true` | Write | Must be unique |
| `external_reference` | string | - | Write | Must be unique |
| `fname` | string | `true` | Write | - |
| `legal_name` | string | - | Write | - |
| `lname` | string | `true` | Write | - |
| `metadata` | json | - | Write | - |
| `phone` | string | `true` if Phone is a required field during checkout | Read/Write | 5-10 digits. No symbols |
| `phone_country_code` | string | `true` if Phone is a required field during checkout | Read/Write | 1-7 digits, no symbols. E.g: `54`, `1` |
| `subscription` | json | - | Read | **Deprecated**: The platform now supports multiple subscriptions. Until this key is removed it will return the first activated subscription (`null` until there is one), with a reduced set of [subscription](subscriptions.md) fields that includes `cancel_on` and `onboarding_status`. Both are omitted when the account has `modo_payload` enabled; after that setting changes, a customer's response may keep the previous fields until that customer's record next changes. |
| `tax_id_number` | string | - | Write | - |
| `tax_id_type` | string | - | Write | - |
| `terms_accepted_at` | datetime | - | Read | - |
| `created_at` | datetime | - | Read | - |
| `updated_at` | datetime | - | Read | - |

## Endpoints

### List all customers

- `GET /api/v1/customers/`

#### Filtering options

| Field | Valid operators | Valid filter values |
|---|---|---|
| `email` | `is` | - |
| `external_reference` | `is` | Valid external reference or `null` (as a string) |
| `tax_id_number` | `is` | Valid tax id number or `null` (as a string) |
| `doc_number` | `is` | Valid national identity document number or `null` (as a string) |

###### Example request

```shell
curl -s https://<subdomain>.boxful.io/api/v1/customers?email[is]=user@mail.com \
  -H "Authorization: Bearer $TOKEN"
```

###### Example response

```json
{
  "data": [...],
  "meta": {
    "total": 40,
    "per_page": 25,
    "pages": 2
  },
  "links": {
    "self": "https://<subdomain>.boxful.io/api/v1/customers?page=1",
    "first": "https://<subdomain>.boxful.io/api/v1/customers?page=1",
    "prev": null,
    "next": "https://<subdomain>.boxful.io/api/v1/customers?page=2",
    "last": "https://<subdomain>.boxful.io/api/v1/customers?page=2"
  }
}
```

### Get a customer

- `GET /api/v1/customers/{customer_id}`

**Alternative identification**: Instead of using the `customer_id`, the `external_reference` can be used as a parameter. To do so it must be specified in the query string that the `external_reference` is being used as an identifier.

For a Customer with `id` `14038` and `external_reference` `a1b2c3d4` these options are equivalent:
- `GET /api/v1/customers/14038`
- `GET /api/v1/customers/a1b2c3d4?identifier=external_reference`

###### Example request

```shell
curl -s https://<subdomain>.boxful.io/api/v1/customers/14038 \
  -H "Authorization: Bearer $TOKEN"
```

###### Example response

```json
{
  "id": 14038,
  "object": "Customer",
  "address": {
    "city": "Avellaneda",
    "additional_info": null,
    "postal_code": "Actualizar datos e informar",
    "unit_number": "8C",
    "street_number": "4123",
    "state": "Buenos Aires",
    "street": "Niceto Vega"
  },
  "area_code": "11",
  "birthdate": "1991-05-01",
  "custom_fields": [
    {
      "id": "4",
      "type": "custom_field",
      "attributes": {
        "name": "Empresa donde trabaja",
        "field_type": "string",
        "content_string": "ACME Co.",
        "content_text": null,
        "content_date": null,
        "value": "ACME Co."
      }
    }
  ],
  "description": null,
  "doc_number": null,
  "doc_type": null,
  "email": "juan.perez@mail.com",
  "external_reference": null,
  "fname": "Juan",
  "legal_name": null,
  "lname": "Perez",
  "metadata": "{}",
  "phone": "12345678",
  "phone_country_code": "54",
  "subscription": {
    "id": 100,
    "object": "Subscription",
    "cancel_on": null,
    "last_invoice": { "..." : "..." },
    "next_invoice": { "..." : "..." },
    "onboarding_status": "pending",
    "payment_type": "credit_card",
    "status": "authorized"
  },
  "tax_id_type": null,
  "tax_id_number": null,
  "terms_accepted_at": null
}
```

### Create a customer

- `POST /api/v1/customers`

The successful response contains a `msgver` that can be used to create a magic link that will automatically log in the customer (only valid for 2 hours).

###### Example request

```shell
curl -s https://<subdomain>.boxful.io/api/v1/customers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "area_code": 11,
    "address": {
      "street": "Niceto Vega",
      "street_number": 4123,
      "unit_number": "8C",
      "state": "Buenos Aires",
      "city": "Avellaneda"
    },
    "birthdate": "1991-05-01",
    "custom_fields": [
      {
        "name": "Empresa donde trabaja",
        "field_type": "string",
        "content_string": "ACME Co."
      },
      {
        "name": "Fecha de inicio",
        "field_type": "date",
        "value": "2024-01-15"
      }
    ],
    "doc_number": 12345678,
    "doc_type": "DNI",
    "description": "This is a long text with my comments or description",
    "email": "juan.perez@mail.com",
    "fname": "Juan",
    "lname": "Perez",
    "metadata": {
      "our_id": 123,
      "customer": "Prime Customer"
    },
    "phone": 12345678,
    "phone_country_code": "54"
  }'
```

###### Example response

```json
{
  "id": 178,
  "object": "Customer",
  "address": {
    "city": "Avellaneda",
    "additional_info": "This is a long text with my comments or description",
    "postal_code": "Actualizar datos e informar",
    "unit_number": "8C",
    "street_number": "4123",
    "state": "Buenos Aires",
    "street": "Niceto Vega"
  },
  "area_code": "11",
  "birthdate": "1991-05-01",
  "custom_fields": [
    {
      "id": "17",
      "type": "custom_field",
      "attributes": {
        "name": "Empresa donde trabaja",
        "field_type": "string",
        "content_string": "ACME Co.",
        "content_text": null,
        "content_date": null
      }
    }
  ],
  "description": "This is a long text with my comments or description",
  "doc_number": "12345678",
  "doc_type": "DNI",
  "email": "juan.perez@mail.com",
  "external_reference": null,
  "fname": "Juan",
  "legal_name": null,
  "lname": "Perez",
  "metadata": {},
  "msgver": "BAh7BzoMdXNlcl9pZGkBsjoPZXhwaXJhdGlvbkkiHjIw...",
  "phone": "12345678",
  "phone_country_code": "54",
  "subscription": null,
  "tax_id_number": null,
  "tax_id_type": null,
  "terms_accepted_at": null
}
```

#### Single-plan pending cart (`subscription_cart_attributes`)

Send `subscription_cart_attributes.base_plan_id` (and optionally `coupon_id`) inside `customer` to create the customer with an **`unselected`** subscription and a **pending** cart on that base plan's current price.

| Condition | HTTP | `errors[]` |
|-----------|------|------------|
| `base_plan_id` of an archived base plan | **422** | `Base plan <id> is archived and cannot be used for new subscriptions` |

No customer is created when the request returns this error. An unknown `base_plan_id` is ignored: the customer is created without a cart.

#### Multi-plan checkout bootstrap (`subscription_items`)

When **multi-plan subscriptions** and **multi-item write mode** are both enabled, you can send `subscription_items` inside `customer` to create an **`unselected`** subscription, a **pending** cart, and one or more plan lines in a single request. Omit `subscription_items` to create the customer only, or a [single-plan pending cart](#single-plan-pending-cart-subscription_cart_attributes) with `subscription_cart_attributes.base_plan_id`.

| Condition | HTTP | `errors[]` |
|-----------|------|------------|
| Multi-plan subscriptions not enabled (`subscription_items` non-empty) | **403** | `Multi-plan subscriptions are not enabled for this account` |
| Multi-plan subscriptions enabled, multi-item write mode not enabled (`subscription_items` non-empty) | **403** | `Multi-item write mode is not enabled for this account` |
| `subscription_items: []` | **422** | `subscription_items cannot be empty` |
| Unknown `coupon_id` in `subscription_cart_attributes` | **422** | `Could not find Coupon with id: …` |
| Missing or blank `plan_id` on a line | **422** | `Plan is required` |
| Unknown `plan_id` on a line | **422** | `Could not find Plan with id: …` |
| `plan_id` of an archived base plan on a line | **422** | `Base plan <id> is archived and cannot be used for new subscriptions` |
| Unknown `delivery_price_item_id` on a line | **422** | `Couldn't find DeliveryPriceItem with 'id'=…` |
| `subscription_items` + legacy plan fields (`subscription_cart_attributes.base_plan_id`, root `plan_id`, or `base_plan_id`) | **422** | `subscription_items cannot be combined with legacy plan fields (plan_id, base_plan_id, or subscription_cart_attributes.base_plan_id); define plan lines in subscription_items only` |
| `subscription_items` + `subscription_cart_attributes` with **only** `coupon_id` | **200** on success | — |

Each line takes `plan_id`, `plan_quantity`, `delivery_price_item_id` and `client_external_reference`, with the rules of [Create a subscription item](subscription-items.md#create-a-subscription-item). `external_reference` and `label` are ignored here: once the subscription is active, set them with [Update a subscription item](subscription-items.md#update-a-subscription-item). The create is **transactional**: a failed line rolls back the customer and subscription. Item write failures reuse the same HTTP statuses as nested `/items` (for example **422** when sibling base plans are incompatible).

After success, `subscription` in the response remains **`null`** until activation. Use the customer's [subscription cart](subscription-carts.md) to read checkout totals. For a full walkthrough see [Multi-Item Subscriptions](../how-to-guides/multi-item-subscriptions.md#step-6-bootstrap-checkout-lines-on-customer-create).

###### Example request (two plan lines)

```shell
curl -s -X POST https://<subdomain>.boxful.io/api/v1/customers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer": {
      "fname": "Ada",
      "lname": "Lovelace",
      "email": "ada@example.com",
      "birthdate": "1990-01-01",
      "phone_country_code": "54",
      "area_code": "11",
      "phone": "12345678",
      "doc_type": "DNI",
      "doc_number": "12345678",
      "external_reference": "order_98765",
      "subscription_items": [
        { "plan_id": 101, "plan_quantity": 0 },
        { "plan_id": 202, "client_external_reference": "woo-line-2" }
      ]
    }
  }'
```

### Update a customer

- `PATCH /api/v1/customers/{customer_id}`

**Alternative identification**: Same as Get a customer — `external_reference` can be used with `?identifier=external_reference`.

###### Example request

```shell
curl -s -X PATCH https://<subdomain>.boxful.io/api/v1/customers/14038 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "customer": {
      "lname": "Perez Updated",
      "custom_fields": [
        {
          "name": "Empresa donde trabaja",
          "value": "New Company SA"
        }
      ]
    }
  }'
```

###### Example response

Returns the updated Customer resource.

### Create a customer's login token

- `POST /api/v1/customers/{customer_id}/login_token`

**Alternative identification**: Same as Get a customer — `external_reference` can be used with `?identifier=external_reference`.

The `msgver` can be used to create a magic link that will automatically log in the customer. The token expires.

###### Example request

```shell
curl -s -X POST https://<subdomain>.boxful.io/api/v1/customers/14038/login_token \
  -H "Authorization: Bearer $TOKEN"
```

###### Example response

```json
{
  "msgver": "BAh7BzoMdXNlcl9pZGkGOg9leHBpcmF0aW9uSSIeMjAy...",
  "expiration": "2020-07-22 18:17:15 -0300"
}
```
