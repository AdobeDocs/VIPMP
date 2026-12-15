# Access Price Lists

Partners can leverage the `Fetch Price List` API to retrieve up-to-date pricing information for Adobe products. This API not only modernizes Adobe’s price list distribution process but also delivers several key advantages:

- **Real-time pricing access**

  Partners can retrieve available price lists programmatically to always work with the latest version of VIP Marketplace price lists, ensuring accuracy and reducing delays.

- **Historical pricing support (3YC)**

  The API provides access to historical pricing, including Three-Year Commitment (3YC) prices. This is essential for serving customers with price-locked agreements.

- **Comprehensive global coverage**

  Partners can access current price lists across all products, countries, and currencies.

- **Country-specific pricing support**

  Partners can retrieve country-specific price lists for accurate quoting in USD or a supported local currency. See [Local currency support](#local-currency-support) for pricing, subscription, and renewal behavior.

## Fetch Price List API

| Endpoint      | Method |
|---------------|--------|
| /v3/pricelist | POST   |

**Sample request URL:** `POST <env root url>/v3/pricelist?offset=0&limit=10`

The `POST /v3/pricelist` API retrieves the price list information for the partners.

### Integration Guide

Partners will receive email notifications whenever updates are made to the Price List. Upon receiving the notification, partners can initiate a request to the Fetch Price List API by following the steps below:

1. Initiate API request

   Use the `POST /v3/pricelist` API. The request must include required parameters, with optional filters available to refine the response. See [Request](#request-body) for the complete list of supported parameters.

2. Handle API errors

   If the API returns an error, refer to the [Error Handling](#http-status-codes) section for guidance on interpreting and resolving error codes.

3. Parse the response

   The API returns a JSON response. Partners should parse this response and process the data outlined in the [Response](#response-body) section.

4. Pagination support

   The API supports pagination. Refer to the pagination guidelines to understand how to navigate through paged results efficiently.

5. Store Price List data

   Partners are expected to store the Price List data in their internal systems. Key attributes to store include:

   - `offerId` – Unique identifier for the offer; required when placing orders through [Order](../order-management/create-order.md) APIs.
   - `productFamily` – Helps categorize and group offers that belong to the same product family.

   Additional attribute details are available in the [Response](#response-body)  section.

6. Track Price List changes

   To identify changes to the Price List, review the following fields:

   - `acdIndicator`: Indicates whether the offer is new, changed, or deleted.
   - `acdEffectiveDate`: The date on which the acdIndicator status was set.

## Request

### Request header

| Parameter        | Description                                                                                                                                                                                                                      |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-Request-Id     | A unique identifier for the call. The value should be reset for every single request. If this is not provided, then a request ID will be automatically generated. Using a duplicate request ID may return an error.              |
| X-Correlation-Id | **Required**. A unique identifier for the call. This is to ensure idempotency. In the case of a timeout, the retry call could include the same value. Upon receiving some response, the value should be reset for the next call. |
| Accept           | **Required**. Specifies the response type. Must be "application/json" for proper usage.                                                                                                                                          |
| Content-Type     | **Required**. Specifies the request type. Must be "application/json" for proper usage.                                                                                                                                           |
| Authorization    | **Required**. Authorization token in the form `Bearer <token>`                                                                                                                                                                   |
| X-Api-Key        | **Required**. The API Key for your integration                                                                                                                                                                                   |

### Query parameters

You can use the query parameters such as `limit` and `offset` in the request URL. For example: `POST <env root url>/v3/pricelist?offset=0&limit=10`

| **Field**                        | **Required** | **Type**           | **Description** |
|----------------------------------|--------------|--------------------|-----------------|
| `limit`            | No           | Integer            | Specifies the number of items to be returned per page, enabling pagination. The default value is 20.|
| `offset`       | No           | Integer            |  Specifies the starting point for retrieving items in a paginated list. It determines how many items to skip before beginning to return results. If not specified, the default value is 0, meaning the response will start from the first item. |

### Request body

The following example shows a sample request. Replace `<CC>` with the customer's two-letter country code and `<CUR>` with the supported three-letter currency code for the applicable price list.

```json
{
    "region": "NA",
    "marketSegment": "GOV",
    "priceListType": "3YC",
    "currency": "USD",
    "priceListMonth": "202601",
    "filters": {
        "offerId": "30001475CC01A12"
    },
    "includeOfferAttributes": [
        "productFamily",
        "productType",
        "productTypeDetail",
        "operatingSystem",
        "language",
        "version",
        "users",
        "metric",
        "bridge",
        "partNumber",
        "acdIndicator",
        "acdEffectiveDate",
        "levelDetails",
        "firstOrderDate",
        "lastOrderDate",
        "partnerPrice",
        "estimatedStreetPrice",
        "discountCode",
        "estimatedShipDate",
        "publicAnnounceDate",
        "rmaRequestDeadline",
        "acdDescription",
        "pool",
        "duration",
        "additionalDetail"
    ]
}
```

#### Request parameters

| **Field**                        | **Required** | **Type**           | **Description** |
|----------------------------------|--------------|--------------------|-----------------|
| `region` | Yes | String (Enum) | Specifies the region or country for which to retrieve the price list. See [Supported regions, countries, and currencies](#supported-regions-countries-and-currencies) for supported codes. For 3YC commitments accepted before the country-specific USD pricing effective date, use the region code until the commitment ends. For customers committed on or after cutover and customers without a 3YC commitment, use the customer's supported two-letter country code. See [Local currency support](#local-currency-support). |
| `marketSegment`                  | Yes          | String (Enum)      | Specifies the market segment. Must be one of the supported segments, such as: \<br /\> - COM \<br /\> - EDU \<br /\> - GOV. |
| `priceListType`                   | No           | String (Enum)      | Indicates the price list type. Possible values: \<br /\> - STANDARD \<br /\> - 3YC \<br /\> - STD-LGA (Standard Price List for Large Government Agencies)|
| `currency` | Yes | String (Enum) | Specifies the three-letter currency code supported for the partner and applicable price list. See [Supported regions, countries, and currencies](#supported-regions-countries-and-currencies) for supported codes. For 3YC commitments accepted before the country-specific USD pricing effective date, use the region currency until the commitment ends. Otherwise, use `USD` for country-specific USD pricing or the supported local currency after activation, subject to the existing commitment exceptions. |
| `priceListMonth`                | Yes          | String             | Specifies the month you want the Price List for, in `YYYYMM` format. Example: `202410`. |
| `filters`                        | No           | Object             | Filters to narrow down the Price List. All filters use AND logic. For example, if `offerId` and `productFamily` filters are included in the request, then the API response will include results that match `offerId` AND `productFamily` |
| `filters → offerId`             | No           | String             | Returns only offers matching the specified `offerId`. |
| `filters → productFamily`       | No           | String             | Returns only offers matching the exact, case-sensitive `productFamily`. |
| `filters → firstOrderDate`      | No           | Date               | Returns only those offers whose first order date is later than the specified date. |
| `filters → lastOrderDate`       | No           | Date               | Returns only those offers whose last order date is on or after the specified date. |
| `filters → discountCode`        | No           | String             | Returns only offers matching the specified discount code. |
| `includeOfferAttributes`        | No           | List  | List of additional offer attributes to include in the response. Unknown attributes will result in an error. Read more about how to [define offer data to be displayed in the response](#define-offer-data-to-be-displayed-in-the-response). |

### Supported regions, countries, and currencies

The Fetch Price List API supports the following region, country, and currency codes. Availability depends on the partner contract and requested price list.

| Category | Supported values |
|---|---|
| Regional codes (`region`) | `AP`, `WE`, `LA`, `EE`, `PA`, `NA` |
| Country codes (`region`) | Japan (`JP`), China (`CN`), Mexico (`MX`), South Korea (`KR`), Türkiye (`TR`), Brazil (`BR`), India (`IN`), Canada (`CA`) |
| Currency codes (`currency`) | `AUD`, `CAD`, `EUR`, `GBP`, `JPY`, `MXN`, `USD` |

These are supported parameter values, not a list of countries affected by a pricing or currency change. Not every listed currency is available for every region or country. Requests must use a region or country code and currency combination supported for the partner and applicable price list month. An unsupported combination returns HTTP 400 / code `1161`; a price list that is unavailable for the requested code, currency, or month returns HTTP 404 / code `1162`.

Adobe's partner notifications specify the applicable effective date and supported currency when pricing or currency changes apply. See [Local currency support](#local-currency-support) for ordering, commitment, and renewal behavior.

### Filter

You can refine the data returned in the response by using the filters property in the request body. This allows you to narrow down the price lists based on specific criteria. All filter fields are combined using AND logic, meaning that only results matching all specified conditions will be returned if multiple filters are applied. Filters with null or empty values will be ignored. You can filter the data using the following parameters:

- `offerId`
- `productFamily`
- `firstOrderDate`
- `lastOrderDate`
- `discountCode`

### Define offer data to be displayed in the response

To customize the offer details returned in the response, use the `includeOfferAttributes` parameter in the request body. This allows you to specify which offer attributes should be included in the response.  For example:

- `productType`
- `productTypeDetail`
- `language`

**Notes:**

- The response will include only the attributes listed in `includeOfferAttributes`, plus these default attributes:

  - `totalCount`
  - `limit`
  - `offset`
  - `offers`
  - `offer → offerId`
  - `offer → discountCode`
  - `offer → productFamily`
  - `offer → firstOrderDate`
  - `offer → lastOrderDate`
  - `offer → partnerPrice`
- Any request parameter that has no value is omitted from the response.

## Response body

**Disclaimer – Offer Attributes in Response**

- When using the `includeOfferAttributes` parameter in the request, the API will attempt to return the specified attributes for each offer. However, it is not guaranteed that every offer in the response will contain all the requested attributes.
- The availability of each attribute depends on the underlying data applicability and validity for the specific offer. If an attribute is not relevant or does not have a valid (non-null) value for a given offer, it may be omitted from that offer’s attribute section in the response.
- Requesting all available `includeOfferAttributes` does not ensure that all attributes will be present for every offer. Consumers of the API should design their integrations to handle missing or null attribute values gracefully.

A sample response is as follows:

```json
{
    "priceListMonth": "202601",
    "marketSegment": "GOV",
    "region": "NA",
    "currency": "USD",
    "priceListType": "3YC",
    "totalCount": 2,
    "count": 2,
    "limit": 100,
    "offset": 0,
    "offers": [
        {
            "offerId": "30001475CC01A12",
            "productFamily": "Creative Cloud For Enterprise All Apps",
            "productType": "Subscription New",
            "productTypeDetail": "Annual",
            "additionalDetail": "GOV | First Order Date and Last Order Date=3-year commit accept. RMA Request Deadline=Last eligible order date.",
            "operatingSystem": "Multiple Platforms",
            "language": "Multi NorthAmerican Language",
            "version": "ALL",
            "users": "1 User",
            "levelDetails": "Level 1 1 - 9",
            "firstOrderDate": "2022-05-03T00:00:00.000+00:00",
            "lastOrderDate": "2023-11-01T00:00:00.000+00:00",
            "partnerPrice": "1206.84",
            "estimatedStreetPrice": "1283.88",
            "pool": "Application",
            "duration": "12 Months"
        },
        {
            "offerId": "30001475CC01A12",
            "productFamily": "Creative Cloud For Enterprise All Apps",
            "productType": "Subscription New",
            "productTypeDetail": "Annual",
            "additionalDetail": "GOV | First Order Date and Last Order Date=3-year commit accept. RMA Request Deadline=Last eligible order date.",
            "operatingSystem": "Multiple Platforms",
            "language": "Multi NorthAmerican Language",
            "version": "ALL",
            "users": "1 User",
            "levelDetails": "Level 1 1 - 9",
            "firstOrderDate": "2023-11-02T00:00:00.000+00:00",
            "lastOrderDate": "2024-08-01T00:00:00.000+00:00",
            "partnerPrice": "1263.24",
            "estimatedStreetPrice": "1343.88",
            "pool": "Application",
            "duration": "12 Months"
        }
    ]
}
```

### Response parameters

| **Field** | **Not Null** | **Type** | **Description** |
|-----------|--------------|----------|-----------------|
| `priceListMonth` | Yes | String | Price List published month |
| `marketSegment` | Yes | String (Enum) | Market segment applicable for the offers included in the response. Possible values: \<br /\> - COM \<br /\> - EDU \<br /\> - GOV |
| `region` | Yes | String (Enum) | For regional price list requests, the region where the offer is sold. \<br /\> Possible values: \<br /\> - NA \<br /\> - PA \<br /\> - EE \<br /\> - MX \<br /\> - LA \<br /\> - WE \<br /\> - JP \<br /\> - AP |
| `currency` | Yes | String (Enum) | Currency applicable for the market segment and region or country. Must be supported for the partner and applicable price list. \<br /\> Possible Values: \<br /\> - AUD \<br /\> - CAD \<br /\> - EUR \<br /\> - GBP \<br /\> - JPY \<br /\> - MXN \<br /\> - USD |
| `priceListType` | Yes | String (Enum) | The price list type. \<br /\> Possible values:\<br /\> - STANDARD \<br /\> - 3YC \<br /\> - STD-LGA (Standard Price List for Large Government Agencies) |
| `totalCount` | Yes | Integer | Indicates the total items matched as per the search criteria. |
| `count` | Yes | Integer | Indicates the total number of offers returned in the response. |
| `limit` | Yes | Integer | The number of offers limited in the response. |
| `offset` | Yes | Integer | Specifies the starting point for retrieving items in a paginated list. It determines how many items to skip before beginning to return results. If not specified, the default value is 0, meaning the response will start from the first item. |
| `offers` | Yes | JSON List | List of Offers \<br /\> List will be empty if no Offers are available to return. |
| `offer → offerId` | Yes | String | Unique identifier of the Offer. Used as Offer ID in Order APIs |
| `offer → productFamily` | Yes | String | Indicates the grouping of products based on product code, product config, and so on. |
| `offer → productType` | Yes | String (Enum) | Possible values: \<br /\> - Enterprise Consumption (consumable) \<br /\> - Enterprise Hosted Subscription New \<br /\> - Feature Restricted Licensing Subscription New \<br /\> - Hosted Subscription \<br /\> - Subscription New \<br /\> - Team Consumption (consumable) \<br /\> - Transaction New (consumable) |
| `offer → productTypeDetail` | Yes | String (Enum) | Indicates whether the product is term base and if price is fixed or prorated. \<br /\> Possible values: \<br /\> - 12-month, no proration (fixed price) \<br /\> - Annual (proration based on duration) \<br /\> - No Proration (fixed price, no term) |
| `offer → additionalDetail` | No | String | Additional details for the product offer, such as the number of credits in a pack, the number of license bundles in a subscription, and so on. |
| `offer → operatingSystem` | Yes | String (Enum) | Possible values: \<br /\> - Multiple Platforms \<br /\> - Other \<br /\> - Windows |
| `offer → language` | Yes | String (Enum) | Language offered by Offer \<br /\> The following are the possible values: \<br /\> - EU English \<br /\> - Japanese \<br /\> - Multi Asian Languages \<br /\> - Multi European Languages \<br /\> - Multi Language Australia \<br /\> - Multi Latin American Languages \<br /\> - Multi NorthAmerican Language |
| `offer → version` | Yes | String | Possible values: \<br /\> - ALL |
| `offer → users` | Yes | String (Enum) | License type \<br /\> The Following are the possible values: \<br /\> - 1 User \<br /\> - Named \<br /\> - Per Credit Pack \<br /\> - Per Server \<br /\> - Per Transaction \<br /\> - Per Workstation \<br /\> - Subscription |
| `offer → levelDetails` | Yes | String | Level Description of Min and Max range for the price point. |
| `offer → firstOrderDate` | Yes | Date | The first date for the item's sale. For a country-specific price list, the date the offer's country-specific price applies to orders. For 3YC pricing, use the customer's applicable partner price lock date. |
| `offer → lastOrderDate` | Yes | Date | The last date for the item's sale. |
| `offer → partnerPrice` | Yes | String | List Price for Partner \<br /\> |
| `offer → estimatedStreetPrice` | Yes | String | Estimated retail price \<br /\>  |
| `offer → pool` | Yes | String (Enum) | The category or grouping to which the offer belongs. This field helps in identifying the broader classification of the offer. Possible values are: \<br /\> - Application \<br /\> - Discount1 \<br /\> - Discount2 \<br /\> - Pricing Version 23 \<br /\> - Pricing Version 24 \<br /\> - Pricing Version 25 \<br /\>|
| `offer → duration` | Yes | String | The time period for which the offer is valid or applicable. This field specifies the length of time the offer is effective. |

## HTTP status codes

| Status code | Description                                       |
| ----------- | ------------------------------------------------- |
| 200         | Successfully retrieved the price list.            |
| 400         | Bad request                                       |
| 401         | Invalid Authorization token                       |
| 403         | Invalid API Key                                   |
| 404         | Price list not found for the given request/offset |

## Error codes specific to Fetch Price List API

The following table lists the error codes that are specific to the Fetch Price List API:

| Code | Message | Applicable API calls | HTTP Code |
|--|--|--|--|
|1159 |Inactive Partner Contract |Fetch Price Lists |400 |
|1160 |Invalid Market Segment for Partner |Fetch Price Lists |400 |
|1161 |Invalid Currency/Region for Partner |Fetch Price Lists |400 |
|1162 |Price List not found |Fetch Price Lists |404 |
|5122 |Invalid Request |Fetch Price Lists |400 |

For the complete set of error codes, see [Status codes and error handling](../references/error-handling.md).

For HTTP 404 / code `1162`, check the requested region or country code, currency, and price list month. For HTTP 400 / code `1161`, verify that the code and currency pairing is supported for the partner. Include `X-Correlation-Id` when contacting Adobe partner support.

## Local currency support

Local currency support enables partners to retrieve country-specific prices and place eligible VIP Marketplace orders in supported currencies. It includes two capabilities:

- **Country-specific USD pricing:** Country-specific USD price lists replace regional USD pricing for eligible orders, while the transaction currency remains USD.
- **Local-currency ordering:** After local-currency activation, eligible orders use the supported local currency. Existing USD subscriptions transition at eligible anniversary renewals, subject to commitment protections and the customer's auto-renewal settings.



**Important:** 

Country-specific USD pricing and local-currency ordering can have different effective dates. Adobe's partner notifications specify the applicable cutover date and supported currency for each country.

### Request country-specific prices

For customers with 3YC commitments accepted on or after the country-specific USD pricing effective date and customers without a 3YC commitment, use `POST /v3/pricelist` with the customer's country code in the existing `region` field and the applicable country currency in `currency`. Use `currency: "USD"` for country-specific USD pricing, or `currency: "<CUR>"` for the supported local currency after activation, subject to commitment protections. The transition to country-specific USD pricing does not change offer IDs, authentication requirements, request headers, or pagination behavior. See [Request parameters](#request-parameters).

Country-specific prices can differ from regional prices for the same offer, currency, and price list month. After cutover, use country-specific pricing, subject to existing 3YC partner price locks.

Each offer's `firstOrderDate` indicates when its country-specific price applies. The following example retrieves a price for `Türkiye`. The month and offer ID are illustrative.

```json
{
    "region": "TR",
    "marketSegment": "COM",
    "priceListType": "STANDARD",
    "currency": "USD",
    "priceListMonth": "202610",
    "filters": {
        "offerId": "65324779CA01A12"
    }
}
```

For 3YC commitments accepted before country-specific USD pricing takes effect, continue using the region code and currency to retrieve committed regional prices until the commitment ends. The API cannot resolve these prices using a country code. Because HTTP 200 may return regional prices instead of country-specific prices, validate the requested code and response data.

Before cutover, update stored price lists and open quotes, configure currency selection, and test country-specific requests, commitment pricing, and regional-code handling.

### Quote and place orders at cutover

| Scenario | Pricing behavior |
|---|---|
| New orders, renewals, early renewals, mid-term seat additions, and `SWITCH_PLAN` on or after cutover | Use country-specific pricing and currency after cutover, subject to commitment exceptions. If the currency changes, create a new-currency subscription instead of adding seats to the old-currency subscription. |
| 3YC commitment accepted before cutover | Retain the regional price list from the partner price lock date and the original currency until the commitment ends. |
| 3YC commitment accepted on or after cutover | Lock to the country-specific price list at the commitment acceptance date. |
| Early renewal placed before cutover | Retain regional pricing. |
| Returns and switch reverts | Use the original order price and currency. Existing eligibility rules still apply. |

For order requests, send the applicable `currencyCode` on each line item as described in [Create order](../order-management/create-order.md).

### Track subscriptions when the currency changes

When an eligible customer transitions from USD to a supported local currency:

- New orders placed after local-currency activation create separate subscriptions in the supported local currency, each with a new subscription ID. Existing USD subscriptions retain their original currency.
- Existing USD subscriptions remain active until their anniversary date. Local-currency activation does not automatically cancel them.
- When auto-renewal is enabled, Adobe automatically renews eligible seats in the supported local currency at the next anniversary. If a local-currency subscription does not exist, Adobe creates one with a new subscription ID. Partners do not need to submit a renewal order.
- If a local-currency subscription is created at renewal, it inherits the auto-renewal setting of the USD subscription.
- If a local-currency subscription already exists, for example from a `NEW` order or an early renewal, its auto-renewal setting determines whether renewal happens. A USD subscription with auto-renewal disabled is not merged into it.
- If auto-renewal is disabled, the subscription does not renew automatically. To renew it, place a `RENEWAL` order for the USD subscription on or before the anniversary date, or within the 14-day late-renewal window. The order is priced in the country's local currency. After it completes, the seats move to a local-currency subscription and the USD subscription is marked `MIGRATED`.
- For customers without a 3YC commitment, partners can continue to enable or disable auto-renewal and update renewal quantities on USD subscriptions after cutover. When auto-renewal runs, eligible USD subscriptions migrate to subscriptions in the supported local currency.
- Protected 3YC and High Growth Offer (HGO) commitments remain in USD until the commitment ends.
- Scheduled subscriptions migrate with the active subscription.

During the transition, two active subscriptions can exist for the same SKU. When tracking these subscriptions:

- Retain both subscription IDs and their `currencyCode` values.
- Do not treat the new subscription as a duplicate.
- Do not overwrite the history of the old subscription.

Currency changes also apply to global customers. Renewal consolidation applies only to subscriptions with the same deployment and SKU, not to all subscriptions for that SKU across deployments. Continue to use `deploymentId` for deployment-specific orders. See [Manage deployments](../deployment-management/index.md).

Use [Get details of a customer's subscriptions](../subscription-management/get-details-for-customers.md) to track the separate records and [Manage auto-renewals](../renewals/auto-renewals.md#renewals-when-the-country-currency-changes) to calculate the combined renewal quantity.

Before the anniversary date, retain the existing `renewalQuantity` or use [Update Subscription](../subscription-management/update-subscription.md) to adjust it to the customer's intended renewal quantity. With auto-renew enabled, the eligible target renews in the local currency. Review the renewal quantities of both subscriptions to ensure that the same seats are not counted twice.

At an eligible anniversary renewal, subscriptions for the same deployment and SKU are consolidated into one renewal order in the new currency. A USD subscription with auto-renewal disabled is excluded from automatic consolidation. [Preview Renewal](../order-management/order-scenarios.md#preview-renewal-orders) shows the combined renewal quantity. The renewal quantity is calculated as follows:

- For each subscription, use `renewalQuantity` as the target quantity, including when its value is `0`. Use `currentQuantity` only when `renewalQuantity` is null.
- Subtract any quantity already early renewed from each subscription's target quantity.
- Add the remaining quantities from the old-currency and new-currency subscriptions to determine the final renewal quantity.
- If part of a subscription has been renewed early, the early-renewed quantity remains in the existing subscription until the next commitment. At the anniversary date, the remaining quantity is migrated to the new-currency subscription.

For example, if the USD subscription has a target of 100 licenses and 40 were already early renewed, and the CAD subscription has a target of 20 with no early renewals, the anniversary renewal is for 80 licenses in CAD:

```json
(100 - 40) + (20 - 0) = 80
```

When the subscriptions are consolidated:

- `renewalQuantity` is combined across both subscriptions. Either subscription can be updated before the anniversary date.
- The `autoRenewable` setting from the new-currency subscription applies.
- `flexDiscountCodes` are carried over.
- The Renewal / MOQ code is carried over.

### Handle old-currency order rejections

After a country changes currency, new orders, order previews, early renewals, and seat additions in the old currency are rejected with `CURRENCY_NOT_ACTIVE_FOR_COUNTRY` (HTTP 422), subject to the commitment exceptions. A manual `RENEWAL` order for a USD subscription with auto-renewal disabled uses the country's local-currency pricing and migrates the seats as described above.

For eligible customers:

- Place a new order in the new currency instead of adding licenses to the old-currency subscription.
- For new orders, seat additions, and early renewals, do not attempt to migrate an old subscription by changing the currency in a request that still references that subscription. Manual `RENEWAL` orders follow the USD subscription renewal flow described above.
- Eligible customers can renew early starting 30 days before the anniversary date. Specify the supported local currency without referencing the old USD `subscriptionId`.
- For early renewals, do not reference the old USD subscription, even if the request specifies `currencyCode: "<CUR>"`.
- The new-currency subscription runs until the next anniversary date.

See [Early renewal after a currency change](../renewals/manual-renewals.md#early-renewal-after-a-currency-change) for the request rules.

### Preserve commitment pricing and currency

Existing commitments have the following exceptions:

- **3YC accepted before cutover:** Retains the existing price list and currency until the commitment ends. Orders cannot be placed in the new currency during the commitment.
- **3YC early renewal:** Active 3YC customers can continue to early renew in USD, subject to existing eligibility rules.
- **Early currency transition:** To move a customer to the new currency before the 3YC commitment ends, contact support to terminate the 3YC first.
- **HGO commitments:** Remain in the old currency until the commitment ends.
- **HGO subscriptions:** Remain ineligible for `SWITCH_PLAN`.

### Switch plans and process returns

For switch plans, returns, and reverts:

- An eligible `SWITCH_PLAN` across currencies uses the destination currency for the entire transaction.
- Returns retain the original order price and currency.
- Switch reverts retain the original order price and currency.
- Existing product, commitment, return-window, and switch-eligibility restrictions continue to apply.

See [Mid-term upgrades](../mid-term/index.md).
