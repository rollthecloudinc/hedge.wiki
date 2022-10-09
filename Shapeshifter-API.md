The shapeshifter API is used to write non-relational data such as; JSON and image files to Github repositories. Data is enriched with automatic, organic version control, activity logging, and low latency access highly available distributed via Github pages websites. Data and files can be optionally indexed inside OpenSearch for advanced searching capabilities.

## Download

Take data storage to the next level using our low carbon and carbon aware Github App. Once installed in a repo authorized users will be able to use the following API Catalog to save JSON Documents and media files directly to the Github repository.

https://github.com/apps/rtc-vertigo _(preview – NON-FUNCTIONAL)_

## API Catalog

### Entity API

This API is used to store JSON Documents.

| Method  | URL | Description |
| ------------- | ------------- |------|
| POST  | https://vertigo.druidcloud.io/{owner}/{repo}/shapeshifter/{path}  | Create JSON Document entity |
| PUT  | https://vertigo.druidcloud.io/{owner}/{repo}/shapeshifter/{path}  | Update JSON Document entity |
| GET  | https://vertigo.druidcloud.io/{owner}/{repo}/shapeshifter/{path}  | Get JSON Document entity bypassing cache |

Use Case: E-Commerce Products

Create product SKU for store.

POST https://vertigo.druidcloud.io/rollthecloudinc/commerce-objects-prod/shapeshifter/products
```javascript
{
  "barcode": "1234_pink",
  "compare_at_price": "299.00",
  "created_at": "2012-08-24T14:01:47-04:00",
  "fulfillment_service": "manual",
  "grams": 567,
  "id": 808950810,
  "image_id": 434522,
  "inventory_item_id": 342916,
  "inventory_management": "shopify",
  "inventory_policy": "continue",
  "inventory_quantity": 10,
  "old_inventory_quantity": 5,
  "inventory_quantity_adjustment": 5,
  "option": {
    "option1": "Pink"
  },
  "presentment_prices": {
    "presentment_prices": [
      {
        "price": {
          "currency_code": "USD",
          "amount": "199.99"
        },
        "compare_at_price": {
          "currency_code": "USD",
          "amount": "249.99"
        }
      },
      {
        "price": {
          "currency_code": "EUR",
          "amount": "158.95"
        },
        "compare_at_price": {
          "currency_code": "EUR",
          "amount": "198.95"
        }
      },
      {
        "price": {
          "currency_code": "GBP",
          "amount": "143.00"
        },
        "compare_at_price": {
          "currency_code": "GBP",
          "amount": "179.00"
        }
      },
      {
        "price": {
          "currency_code": "JPY",
          "amount": "22400"
        },
        "compare_at_price": {
          "currency_code": "JPY",
          "amount": "28000"
        }
      }
    ]
  },
  "position": 1,
  "price": "199.00",
  "product_id": 632910392,
  "requires_shipping": true,
  "sku": "IPOD2008PINK",
  "taxable": true,
  "tax_code": "DA040000",
  "title": "Pink",
  "updated_at": "2012-08-24T14:01:47-04:00",
  "weight": 100,
  "weight_unit": "oz"
}
```

### Media API

This API is used to store files like images below 100mb in size.