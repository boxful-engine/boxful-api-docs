# Bank Accounts

Bank accounts are stored payment methods associated with a customer. A subscription with `payment_type` `cbu` is debited from one of them.

- [Fields](#fields)
- [Endpoints](#endpoints)
  - [List all bank accounts from a customer](#list-all-bank-accounts-from-a-customer)

## Fields

The `payment_method` of a `cbu` [subscription](subscriptions.md) carries the same fields.

| Field | Type | Required | Read/Write | Notes |
|---|---|---|---|---|
| `id` | integer | - | Read | Send it as `default_payment_method_id` to [change a subscription's payment method](subscriptions.md#change-the-payment-method) |
| `object` | string | - | Read | Always `BankAccount` |
| `account_holder_type` | string | - | Read | `individual` or `company` |
| `account_number` | string | - | Read | Full account number, the one debited in Peru |
| `routing_number` | string | - | Read | Full CBU, the one debited in Argentina |
| `account_type` | string | - | Read | `savings`, `checking` or `null` |
| `company_name` | string | - | Read | Account holder's name when `account_holder_type` is `company` |
| `first_name` | string | - | Read | Account holder's first name when `account_holder_type` is `individual` |
| `last_name` | string | - | Read | Account holder's last name when `account_holder_type` is `individual` |
| `tax_id_type` | string | - | Read | Account holder's tax id type: `CUIT` or `CUIL` in Argentina, `DNI` or `RUC` in Peru |
| `tax_id_number` | string | - | Read | Account holder's tax id |
| `customer_id` | integer | - | Read | Associated customer ID |
| `customer_doc_number` | string | - | Read | Customer's document number |
| `customer_doc_type` | string | - | Read | Customer's document type |
| `customer_email` | string | - | Read | Customer's email |
| `customer_external_reference` | string | - | Read | Customer's external reference |
| `created_at` | datetime | - | Read | - |
| `updated_at` | datetime | - | Read | - |

## Endpoints

### List all bank accounts from a customer

- `GET /api/v1/customers/{customer_id}/bank_accounts`

Returns 25 bank accounts per [page](../README.md#pagination), newest first.

**Alternative identification**: `external_reference` can be used with `?identifier=external_reference`.

###### Example request

```shell
curl -s https://<subdomain>.boxful.io/api/v1/customers/14038/bank_accounts \
  -H "Authorization: Bearer $TOKEN"
```

###### Example response

```json
{
  "data": [
    {
      "id": "512",
      "type": "bank_account",
      "attributes": {
        "id": 512,
        "object": "BankAccount",
        "account_holder_type": "individual",
        "account_number": null,
        "routing_number": "0000000000000000000000",
        "account_type": null,
        "created_at": "2026-01-15T10:00:00.000-03:00",
        "company_name": null,
        "customer_id": 14038,
        "customer_doc_number": "30123456",
        "customer_doc_type": "DNI",
        "customer_email": "customer@example.com",
        "customer_external_reference": "client-14038",
        "first_name": "Jane",
        "last_name": "Doe",
        "tax_id_type": "CUIL",
        "tax_id_number": "27301234560",
        "updated_at": "2026-01-15T10:00:00.000-03:00"
      }
    }
  ],
  "meta": {
    "total": 1,
    "per_page": 25,
    "pages": 1
  },
  "links": {
    "self": "https://<subdomain>.boxful.io/api/v1/customers/14038/bank_accounts?page=1",
    "first": "https://<subdomain>.boxful.io/api/v1/customers/14038/bank_accounts",
    "prev": null,
    "next": null,
    "last": "https://<subdomain>.boxful.io/api/v1/customers/14038/bank_accounts?page=1"
  }
}
```
