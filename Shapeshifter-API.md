The shapeshifter API is used to write non-relational data such as; JSON and image files to Github repositories. Data is enriched with automatic, organic version control, activity logging, and low latency access highly available distributed via Github pages websites. Data and files can be optionally indexed inside OpenSearch for advanced searching capabilities.

## Download

Transform Github repos into low carbon, energy efficient carbon aware highly available, performant data storages using the Github App.

https://github.com/apps/rtc-vertigo

## API Catalog

### Entity API

This API is used to store JSON Documents.

| Method  | URL | Description |
| ------------- | ------------- |------|
| POST  | https://vertigo.druidcloud.io/{owner}/{repo}/shapeshifter/{path}  | Create JSON Document entity |
| PUT  | https://vertigo.druidcloud.io/{owner}/{repo}/shapeshifter/{path}  | Update JSON Document entity |
| GET  | https://vertigo.druidcloud.io/{owner}/{repo}/shapeshifter/{path}  | Get JSON Document entity bypassing cache |

### Media API

This API is used to store files like images below 100mb in size.