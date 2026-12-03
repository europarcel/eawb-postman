# eAWB public API — Postman collection

The Postman collection for the [eAWB public API](https://www.eawb.ro/docs/api): parcels, envelopes, pallets and cargo, in Romania and abroad (EU and non-EU, with customs data).

- Collection: [`eawb-public-api.postman_collection.json`](eawb-public-api.postman_collection.json) (Postman Collection v2.1)
- Documentation: https://www.eawb.ro/docs/api
- Swagger: https://api.europarcel.com/api/documentation

## Use it

1. In Postman: **Import** → **Link**, and paste the raw URL of `eawb-public-api.postman_collection.json`, or download the file and import it.
2. Get your API key at https://www.eawb.ro/dashboard/integrations.
3. Open the collection → **Auth** (API Key, header `X-API-Key`) and set the key, or set the `europarcel.api.key` variable.
4. The base URL is the `europarcel.api.url` variable: `https://api.europarcel.com/api/public` (production; there is no staging environment).

Every request has example responses. Pallets, cargo, EU and non-EU orders are in **Orders → Pallets, cargo and international**.

## Notes

- Orders created through the API are real orders on your account.
- Rate limit: 400 requests per minute per API key and 120 requests per minute per IP.
- Support: https://www.eawb.ro/contact
