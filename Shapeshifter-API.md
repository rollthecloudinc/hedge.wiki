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
{}
```

### Media API

This API is used to store files like images below 100mb in size.