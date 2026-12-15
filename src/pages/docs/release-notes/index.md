# Release notes

- [API changes](#api-changes)
- [Sandbox changes](#sandbox-changes)

**Important:** This section lists only features that are currently available in production. For planned enhancements and upcoming changes, see [Upcoming releases](./upcoming-releases.md).

## The Bridge and AI Kit now support churn propensity

### December 14, 2026

Partners can now use The Bridge and AI kit to identify customers at risk of not renewing their subscriptions and prioritize retention efforts.

**What's included**

- **The Bridge:** Provides churn-risk summaries across all resellers and for individual resellers, customer-level and product-level propensity signals, contributing factors, and recommended retention actions. Partners can also request churn propensity reports and download the completed CSV files.
- **AI Kit:** The AI Kit for Churn Propensity helps partners use AI-assisted development to integrate Adobe’s churn propensity APIs, with GIF, MP4, and PDF walkthroughs as visual references illustrating how to identify at-risk customers, explore churn insights, and download reports.

For more information:

- **AI Kit:** [GIF](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/churn-propensity/reference-files/visuals/Churn-Propensity-Walkthrough.gif), [MP4](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/churn-propensity/reference-files/visuals/Churn-Propensity-Walkthrough.mp4), [PDF](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/churn-propensity/reference-files/visuals/Churn-Propensity-Walkthrough%20%281%29.pdf).
- Bridge: [Churn propensity](../../bridge/supported-features.md#churn-propensity), including a video walkthrough.
- APIs: [Propensity Intelligence](../recommendations/index.md#propensity-intelligence).

## Marketplace Assistant (Beta) now supports flexible discounts

### December 10, 2026

Partners can now use Marketplace Assistant to discover flexible discount codes, check customer eligibility, and retrieve discounted pricing for new purchases, seat additions, and plan changes.

**What's included**

- **Discovery:** Find discount codes using criteria such as country, customer segment, discount type, validity, and discount name.
- **Eligibility and pricing:** Check customer eligibility for a specific order type, review eligible discount codes and estimated savings, and preview switch orders with a discount code.
- **Source information:** Review the resolved customer, order type, offer ID, and applied discovery filters to verify the response.

**Important:** Customer lookup requires a valid customer ID. Lookup by company name is not supported. Discount data availability varies by country, and some plan-change and upsell eligibility checks may be incomplete. Marketplace Assistant responses are AI-generated. Verify responses against official Adobe program guides and APIs before taking action.

For more information, see [Flexible discounts in Marketplace Assistant](../../bridge/marketplace-assistant/supported-features.md#flexible-discounts), including example prompts and limitations.

## The Bridge now supports local currency price lists

### December 4, 2026

Partners can now browse products in The Bridge catalog using country/region and currency filters when a country-specific price list is available. These filters complement the existing market segment, category, and type filters.

For more information, see [Product catalog and ordering](../../bridge/supported-features.md#product-catalog-and-ordering) and [Local currency support](../manage-pricing/index.md#local-currency-support) for country-specific pricing and currency transition rules.

## Local currency support

### November 27, 2026

Local currency support enables partners to retrieve country-specific prices using the existing [Fetch Price List](../manage-pricing/index.md) API and place eligible VIP Marketplace orders in supported local currencies. For more information, see [Local currency support](../manage-pricing/index.md#local-currency-support).

**Sandbox availability:** Sandbox has been updated to support the local currency API changes, enabling partners to test their integrations. This update does not include any Sandbox UI changes.

**Availability:** Country-specific USD pricing and local-currency ordering may have different effective dates. Adobe's partner notifications specify the applicable cutover dates and supported currencies.

**What changed?**

- Country-specific prices can differ from regional prices for the same offer, currency, and price list month. Each offer's `firstOrderDate` for each order indicates when the country-specific price takes effect for orders.
- New orders use the applicable country-specific price list and currency, subject to commitment exceptions. Existing subscriptions transition to the new currency at anniversary renewal, while active 3YC and HGO commitments retain the existing currency until the commitment ends.
- Subscriptions in both the old and new currencies can remain active for the same SKU. At renewal, eligible quantities from the old-currency subscription are consolidated into the new-currency subscription, excluding quantities that were renewed early. Partners can disable auto-renewal for the old-currency subscription to prevent consolidation.
- Old-currency subscriptions that transition to the new currency change to `migrated` status (`1004`).
- Existing flexible discount codes are carried over during consolidation.
- API requests to create orders or previews using the old currency are rejected after the currency change, subject to commitment exceptions.
- Switch Plan orders are accepted in the new currency.
- For end-of-term upgrades in the case of scheduled subscriptions, the new currency applies if the country’s cutover date is before the anniversary date, or if the partner explicitly specifies the new currency. Otherwise, the currency from the active subscription is retained.
- Eligible early renewals in the new currency cannot reference an old-currency subscription.

**Why it matters**

Partners can quote country-specific prices and manage currency transitions without losing subscription history or counting early-renewed seats twice.

**Action required**

| Action | Details |
|---|---|
| Request the applicable price list | Retrieve country-specific prices in the applicable currency. See the [pricing guide](../manage-pricing/index.md#request-country-specific-prices) for request details. |
| Track both subscriptions | Retain subscription IDs and currencies, and support two active subscriptions for the same SKU during the transition. |
| Review renewal quantities | Use [Preview Renewal](../order-management/order-scenarios.md#preview-renewal-orders) and review the [combined renewal rules](../renewals/auto-renewals.md#renewals-when-the-country-currency-changes). |
| Update order handling | Handle HTTP 422 currency rejections and the [exception for early renewals in the new currency](../renewals/manual-renewals.md#early-renewal-after-a-currency-change). |
| Preserve pricing exceptions | Retain commitment price locks, early renewals placed before cutover, and the original order's pricing and currency for returns and switch reverts. |

**Updated topics**

| Topic | Changes made |
|---|---|
| [Access Price Lists](../manage-pricing/index.md#local-currency-support) | Added country-specific price requests, cutover rules, currency transitions, commitment exceptions, and old-currency order rejections. |
| [Create order](../order-management/create-order.md#orders-after-a-country-currency-change) | Documented new-currency orders and seat additions, separate subscriptions, and commitment exceptions. |
| [Order creation scenarios](../order-management/order-scenarios.md#preview-renewal-orders) | Updated renewal previews for consolidated quantities, early-renewal subscription ID handling, and HTTP 422 currency rejections. |
| [Manage subscriptions](../subscription-management/index.md#subscriptions-during-a-country-currency-change) | Added old- and new-currency subscription tracking, currency selection rules, and anniversary renewal consolidation. |
| [Get details of a customer's subscriptions](../subscription-management/get-details-for-customers.md) | Added guidance to retain separate subscription IDs and currencies, including deployment context for global customers. |
| [Update subscription](../subscription-management/update-subscription.md#renewal-quantities-during-a-currency-change) | Explained how renewal quantities from both subscriptions contribute to consolidation without double-counting early renewals. |
| [Manage auto-renewals using APIs](../renewals/auto-renewals.md#renewals-when-the-country-currency-changes) | Added currency selection, combined renewal quantity calculations, auto-renewal preference handling, and carried-over discounts. |
| [Manage manual renewals using APIs](../renewals/manual-renewals.md#early-renewal-after-a-currency-change) | Documented early renewal in the new currency without the old subscription ID, currency rejections, and commitment exceptions. |
| [Manage Three-Year Commits](../customer-account/three-year-commit.md#country-specific-prices-and-currency-changes) | Clarified price locks before and after cutover, retention of the original currency, and early transition requirements. |
| [Manage deployments](../deployment-management/index.md) | Clarified deployment-specific cutover rules and consolidation only for subscriptions with the same deployment and SKU. |
| [Mid-term upgrades](../mid-term/index.md#pricing-when-the-country-currency-changes) | Added destination-currency pricing for eligible Switch Plans and original-order pricing and currency for returns and reverts. |
| [Resources and fields](../references/resources.md) | Added CAD and MXN to Price List currencies and documented the subscription's read-only `currencyCode` field. |

## AI Kit now includes local currency walkthroughs

### November 26, 2026

AI Kit now includes visual walkthroughs for local currency support and country-specific price lists. Partners can use the GIF, MP4, and PDF resources to review the user experience before implementation.

For more information:

- AI Kit: [GIF](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/local-currency-country-specific-pricelist/reference-files/visuals/Local-Currency-Walkthrough.gif), [MP4](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/local-currency-country-specific-pricelist/reference-files/visuals/Local-Currency-Walkthrough.mp4), [PDF](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/local-currency-country-specific-pricelist/reference-files/visuals/Local-Currency-Walkthrough.pdf).
- Documentation: [Available AI Kit features](../../ai-kit/available-features.md) and [Local currency support](../manage-pricing/index.md#local-currency-support).

## Churn propensity is now surfaced in the Recommendations API

### November 23, 2026

Partners can now see churn risk signals for each customer through the existing [Fetch Recommendations](../recommendations/apis.md#fetch-recommendations) (`POST /v3/recommendations`) API.

**What changed?**

Set the request parameter `includePropensity` to ['churn'] to retrieve the corresponding `churn` propensity signals. Each contains a `probability` rating (`HIGH`, `MEDIUM`, or `LOW`), a `refreshDate`, and a `reasons` array with up to seven leading indicators ordered by relevance.

**Important:** An empty object `{}` for either node means propensity data is not available for that customer. Do not interpret `{}` as LOW risk or LOW expansion potential.

**Why it matters**

Partners can now identify at-risk customers and high-growth opportunities using data-driven signals, rather than relying on anecdotal indicators or waiting for account-manager outreach.

**Action required**

| Action | Details |
|---|---|
| Parse the new `propensity` object | It appears at the same level as `productRecommendations`. Handle three states: absent (feature not enabled), empty `{}` (data unavailable), and populated (data available). |
| Do not equate `{}` with LOW | An empty object means no data. Treat it as unknown, not low risk. |
| No changes needed for existing fields | `productRecommendations` and `overlayRecommendations` are unchanged. Existing integrations continue to work without modification. |

For more information, see [Propensity Intelligence](../recommendations/index.md#propensity-intelligence).

### Testing Propensity Signals in sandbox

A set of 13 predefined test seeds is configured in the Sandbox so you can exercise every combination of rating level and empty-array behavior during integration testing. Each seed returns a fixed response.

For more information, see [Testing Propensity Signals in sandbox](../../sandbox/sandbox-portal/recommendations/index.md#testing-propensity-signals-in-sandbox).

## Data exports

### November 23, 2026

Data exports enable partners to retrieve data across their resellers as downloadable CSV reports. Currently, the churn propensity dataset is the only available report type.

**What's new?**

- [Create report](../data-exports/apis.md#create-report) (`POST /v3/reports`): Create a report for a specified scope and dataset, with optional filters. An HTTP `202` response returns a `reportId` with an `INITIATED` status, indicating that the report is being processed asynchronously. The response does not include the report file.
- [Get report status](../data-exports/apis.md#get-report-status) (`GET /v3/reports/{report-id}`): Check the report status while it is in `INITIATED` or `IN_PROGRESS` status. When the status is `COMPLETED`, use `downloadLink.url` to download the CSV and `downloadLink.expiresAt` to determine when the download link expires. Request the report status again using the same `reportId` to get a new download link for the retained file.
- [List reports](../data-exports/apis.md#list-reports) (`GET /v3/reports`): View the authenticated partner's reports, starting with the newest, using `limit` and `offset` for pagination.

For more information, see the [Data exports overview](../data-exports/index.md), [Manage data exports using APIs](../data-exports/apis.md), [Error codes for data exports](../data-exports/error-codes.md), and [Test data exports in Sandbox](../../sandbox/sandbox-portal/data-exports/index.md).

## Account screening introduces new Sanctioned and Screening statuses

### October 07, 2026

Partners can now view account screening progress while for reseller, customer, and deploy-to accounts, which are automatically screened against government restricted party lists at account creation before they can transact.

**What changed?**

Account creation now includes an asynchronous compliance screening process. Two new status codes have been added:

| Status | Meaning |
|---|---|
| 1023 (Screening) | The account is undergoing additional review before it can transact. |
| 1022 (Compliance Block) | The account has been blocked. |

These statuses apply to Reseller Account, Customer Account, and Deployment resources.

Status 1002 (Pending) remains unchanged but now indicates that screening has been successfully completed and the account is progressing through the remaining account creation checks.

**Why it matters**

Screening at account creation is part of Adobe’s ongoing trade compliance program. Most accounts will not be affected. For accounts that require additional review, the new statuses and notifications let your systems recognize when an account is not yet able to transact.

**Action required**

| Action | Details |
|---|---|
| Handle the new status codes | Update polling and account status logic to recognize 1023 and 1022 alongside existing Active, Inactive, and Pending statuses. |
| Expect delays before an account is usable | Orders, 3YC enrollment, and other actions that require an active account remain unavailable while an account is being screened, just as they are for any account that has not yet reached Active status. |
| No action needed for existing Active or Inactive accounts | The new statuses apply only to accounts undergoing creation or re-screening. |

Screening your customers and resellers for trade compliance remains your responsibility, and you are accountable for all orders placed through your marketplace.

For more information, see [Account screening statuses](../customer-account/create-customer-account.md#account-screening-statuses) and [Status codes and error handling](../references/error-handling.md).

## Extended-term customers can now enroll in 3YC during their last term year

### October 07, 2026

Partners can now enroll eligible extended-term customers in a Three-Year Commitment (3YC) during the final year of the customer's extended term.

**What changed?**

| Timing of 3YC enrollment request | Behavior |
|---|---|
| Within the final year of the extended term (from one year before the anniversary date through the anniversary date) | The customer is automatically converted from an extended-term to a regular commitment, and the 3YC clause is created as part of the same request. |
| More than one year before the anniversary date | The request is rejected with the existing validation error. The customer remains on an extended term. No change to current behavior. |

**Why it matters**

Partners can now enroll eligible extended-term customers in 3YC as soon as they enter the qualifying window.

**Action required**

| Action | Details |
|---|---|
| No integration changes required | Submit the 3YC `commitmentRequest` through the existing [PATCH Update Customer API](../customer-account/update-customer-account.md) as usual. The conversion happens automatically when the customer is in the qualifying window. |
| Stop filing manual conversion tickets | Extended-term customers within their last term year no longer need a manual conversion before enrolling in 3YC. |
| Continue to expect rejection outside the window | Enrollment requests submitted more than one year before the anniversary date are still rejected; this has not changed. |

For more information, see [Extended-term customers and 3YC enrollment](../customer-account/three-year-commit.md#extended-term-customers-and-3yc-enrollment).

## The Bridge and AI Kit now support partial quantity returns

### September 25, 2026

Partners can now use AI Kit and The Bridge UI to return a portion of an eligible line item quantity from a NEW or RENEWAL order within 14 days of the order date. 

For more information:

- AI Kit: [GIF](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/partial-returns/reference-files/visuals/Partial-Return-Walkthrough.gif), [MP4](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/partial-returns/reference-files/visuals/Partial-Return-Walkthrough.mp4), [PDF](https://github.com/adobe/adobe-commerce-partnerships-ai-kit/blob/main/feature-specs/partial-returns/reference-files/visuals/Partial-Return-Walkthrough.pdf).
- Bridge: [Supported features](../../bridge/supported-features.md#product-catalog-and-ordering)

## Marketplace Assistant (Beta) is now available

### September 17, 2026

Marketplace Assistant, an AI-powered conversational assistant built into the Bridge, is now available to partners with Bridge access. Marketplace Assistant answers questions about customer accounts, pricing, and renewals using the Adobe VIP Marketplace APIs and Adobe's product documentation, and identifies the source of each response so you can verify it before acting.

**What's included**

- **Customer data:** Account details, order history, and subscription status for a specific customer, including 3YC status, discount programs, and Linked Membership.
- **Price list:** Pricing, SKU discovery, and discount eligibility, including Three-Year Commit (3YC) pricing.
- **Renewals:** Upcoming renewal status, auto-renewal risk, and why a renewal did not complete.
- **VIP Marketplace product knowledge:** General questions about VIP Marketplace features, terms, and processes, answered from Adobe's documentation and knowledge base.

**Important:** Marketplace Assistant responses are AI-generated and may contain inaccuracies. Always verify responses against official Adobe program guides and APIs before acting on them.

**Access**

Marketplace Assistant is available only to partners who already have access to the Bridge. To use it, your organization's Admin Console administrator must assign the Marketplace Assistant user role to your account. No further setup is required after the role is assigned.

For more information, see [Marketplace Assistant (Beta)](../../bridge/marketplace-assistant/index.md), [Getting started](../../bridge/marketplace-assistant/getting-started.md), and [Supported features](../../bridge/marketplace-assistant/supported-features.md).

## Partial quantity returns for VIP Marketplace orders

### August 13, 2026

Partners can now return a portion of an eligible line item quantity from a NEW or RENEWAL order within 14 days of the order date. Previously, partners could return only the entire line item quantity in a single request.

**What changed?**

The following enhancements support partial quantity returns for eligible orders:

- The newly introduced  `remainingQuantity` parameter on the Order resource indicates the quantity that is still available for return in NEW and RENEWAL orders. The [Get Order Details](../order-management/get-order.md) and [Get Order History](../order-management/get-order.md#get-the-order-history-of-a-customer) APIs return this parameter. The value is initially set to the line item's quantity and decreases after each return or mid-term Switch Plan cancellation associated with that line item.
- You can now submit a return request for any quantity that is less than or equal to the line item's `remainingQuantity`. The request and response schemas of a `RETURN` order remains unchanged.
- You can submit multiple partial returns against the same line item. Each return request is validated against the line item's current `remainingQuantity`.
- Partial quantity returns are not supported for Switch Plan orders, Stock Credit Packs, Acrobat license packs, MOQ offers, or consumables such as Sign transactions.
- Licenses associated with a returned quantity are deprovisioned immediately after the return order is completed.

For complete request and response examples and a list of supported error codes, see [Return or cancellation of order](../order-management/order-scenarios.md#return-or-cancellation-of-order).

**Why it matters**

Previously, when a customer needed fewer licenses than originally ordered, partners had to return the entire line item and place a new order for the correct quantity. This process could result in a revenue gap of 1 to 14 days between the full-term billed return and the day-billed replacement order.

With partial quantity returns, partners can return only the quantity that the customer no longer requires through a single request, eliminating the need to create a replacement order.

**Action required**

Review the following updates to ensure that your integration supports partial quantity returns:

| Action | Details |
|----------|----------|
| Read `remainingQuantity` on `NEW` and `RENEWAL` orders | Use the `remainingQuantity` parameter instead of the line item's `quantity` parameter to determine how many units are eligible for return. |
| Handle the new 422 error codes | Support the following error codes: `RETURN_QTY_EXCEEDS_REMAINING`, `RETURN_NOT_SUPPORTED_MOQ_SKU`, `RETURN_NOT_SUPPORTED_SWITCH_ORDER`, and `RETURN_VIOLATES_3YC_MCQ`. |
| Continue using existing full-line return logic | No changes are required for existing full-line returns. Returning the full original quantity of a line item in a single request continues to work as before. |

### Sandbox changes

The Order details also display the remaining quantity available for return. For more information, see [Cancel an order in Sandbox](../../sandbox/sandbox-portal/order-management/cancel-order.md).

## The Bridge

### August 10, 2026

#### The Bridge is now available

The Bridge, a partner-facing marketplace UI built directly on top of the VIP Marketplace Commerce Partner APIs (CPAPI), is now  available to distributors and platinum resellers.

The Bridge gives partners a direct, browser-based interface to VIP Marketplace capabilities. It is a complementary, ready-to-use UI that gives partners immediate access to new VIP Marketplace capabilities as they are released and serves as a fail-safe to help ensure revenue continuity if a partner's platform integration is temporarily unavailable.

**What's included**

- Reseller and customer management, including searching and viewing account details.
- Customer insights, including active products, purchase history, and personalized recommendations.
- Discounts and programs, including flexible discounts and Three-Year Commit (3YC) enrollment. 3YC enrollment is available only to platinum resellers and is not available to distributors.
- Product catalog and ordering, including browsing pricelists, placing new orders, and returns.
- Subscription management, including adding licenses, mid-term upgrades, and auto-renewal preferences.
- Renewals, including early and late renewals.

The Bridge includes the most important capabilities, including the latest growth features such as Anytime Upgrades, Recommendations, and Flexible Discounts. A few lower-priority features are not available at launch; see [Supported features](../../bridge/supported-features.md) for details.

**Access**

Adobe grants access at the organization level. Once enabled, your organization's system administrators provision access for individual users and assign each user one of two Bridge roles: **View-only** or **Full Access**. This gives partners granular control over how the Bridge is used across their users and teams.

For more information, see [The Bridge](../../bridge/index.md), [Getting started with the Bridge](../../bridge/getting-started.md), and [Supported features](../../bridge/supported-features.md).

## AI kit

### June 26, 2026

The Adobe Commerce Partnerships AI Kit enables both technical and non-technical audiences to understand how a VIP Marketplace feature can look like on a partner’s marketplace platform.

The kit includes:

- Visual representations of VIP Marketplace features.
- Tools that allow technical users to prompt an LLM of their choice to visualize features and generate the corresponding integration code.

For more information, refer to the [Adobe Commerce Partnerships AI KIT Git repository](https://github.com/adobe/adobe-commerce-partnerships-ai-kit).

## API changes

### June 23, 2026

#### Flexible discounts for Switch Orders (Mid-term upgrade discounts)

Partners can now apply flexible discount codes when customers switch products mid-term using `POST /v3/customers/{customerId}/orders` with `orderType: SWITCH` or `PREVIEW_SWITCH`. This allows promotional pricing to be offered at the point of upgrade, instead of being limited to renewals.

**What changed**

The following APIs have been updated:

- Preview Switch Order (`PREVIEW_SWITCH`): 
  - Accepts `lineItems[].flexDiscountCodes` in the request.
  - Returns `lineItems[].flexDiscounts` in the response, indicating whether each code was successfully applied.
- Create Switch Order (`SWITCH`): 
  - Accepts `lineItems[].flexDiscountCodes` in the request. 
  - Returns `lineItems[].flexDiscounts` in the response.
- Get Order (`GET /v3/customers/{customerId}/orders/{orderId}`): 
  - Returns `lineItems[].flexDiscounts` for `SWITCH` orders, in addition to the existing behavior for other `orderTypes`, including `NEW` orders.
- Get Order History (`GET /v3/customers/{customerId}/orders`):  
  - Returns `lineItems[].flexDiscounts` for `SWITCH` orders in the order history list.

**Important:** `flexDiscountCodes` apply only to `lineItems` (the target product items being switched to). Codes on `cancellingItems` (the source product being canceled) are not accepted or returned.

**Why it matters**

  Partners can now incentivize customers to upgrade products during their active subscription term by applying promotional discounts at the time of the switch. Previously, flexible discounts were only available on new orders and renewals. This enables upsell campaigns where discount codes can be offered to customers making mid-term product upgrades.

  **Action required**

| Action                                   | Details                                                                                                                                         |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Add `flexDiscountCodes` to switch order requests | Include `lineItems[].flexDiscountCodes` (array of strings) in your `PREVIEW_SWITCH` and `SWITCH` order requests to apply a flexible discount. This field is optional. |
| Check `flexDiscounts[].result` in the response   | Verify that `result: "SUCCESS"` is returned for each applied code before confirming the discount to the customer.                                |
| Update `Get Order` and `Get Order History` API integrations | If your integration reads order details or history for `SWITCH` orders, expect the `lineItems[].flexDiscounts` field to now be present in responses. |
| Use `Preview Switch Order` before placing the order | Call `PREVIEW_SWITCH` first to confirm discount applicability and see the discounted pricing before committing the order.                        |

For more information, see [Manage Flexible Discounts](../flex-discounts/index.md).

#### Flexible Discounts for 3-Year Commitments (3YC)

Partners can discover and apply flexible discounts specifically designed for customers who are new to 3YC (orders that make them 3YC-compliant) or existing 3YC customers, including cases where minimum purchase quantity (MPQ) thresholds are met. Promotions can be reused and applied to the first term, the current term, or the full 3YC commitment duration.

**Why it matters**

Partners can now present 3YC-specific promotional pricing to eligible customers to incentivize new 3-year commitments or to reward existing 3YC subscribers. This removes the need for manual outreach to identify eligible customers.

**Action required**

| Action                                   | Details                                                                                                                                         |
|-------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Discover 3YC promotions through Get Flexible Discounts | Call `GET /v3/flex-discounts`.            |
| Apply the discount code on the order      | Include the `flexDiscountCodes` in your `NEW` or `RENEWAL` order request. Eligibility is evaluated dynamically. |

For more information, see [Manage Flexible Discounts](../flex-discounts/index.md).

### June 09, 2026

#### Closed discount details are now available when searching by code

Partners can now use the existing `GET /v3/flex-discounts` API to retrieve details for closed discounts when searching with a specific code shared with them.

Closed discounts are typically shared by Customer Account Managers (CAMs) or Sales Agents and are intended for targeted scenarios such as customer retention or upgrades.

**What changed?**

When a partner calls `GET /v3/flex-discounts?flex-discount-code=<code>`:

- If the code belongs to a closed discount, the API now returns discount details instead of an empty response. The response includes details such as:
  - `code`
  - `codeExpiryDate`
  - `baseOfferIds`
  - `outcomes`

  Read more about [response for a request that uses a closed discount code](../flex-discounts/apis.md#response-sample-for-a-request-that-uses-a-closed-discount-code).

For more information, see [Manage Flexible Discounts](../flex-discounts/index.md).

### May 18, 2026

#### Overlay recommendations are now surfaced to partners in select regions

Partners in certain regions can now view sales opportunities passed to them by Adobe representatives through the existing  [Fetch Recommendations](../recommendations/apis.md#fetch-recommendations) (`POST /v3/recommendations`) API. This enhancement is currently limited to specific regions. The API updates are backward-compatible and non-breaking. Your region leads will communicate the opportunities applicable in your region.

When an Adobe agent identifies purchase intent during an overlay interaction, an opportunity is created and returned in the recommendations response under a new `overlayRecommendations` object.

**What changed?**

The `POST /v3/recommendations` endpoint now returns an `overlayRecommendations` object alongside the existing `productRecommendations`. This object contains two arrays:

- **`new`**: Opportunities where the customer expressed intent to purchase new products.
- **`renew`**: Opportunities where the customer expressed intent to renew existing subscriptions.

Each opportunity includes `createdAt`, `expiresAt`, `status`, and an `items` array with `offerId` and `quantity`. Opportunities remain in an `OPEN` status until they are either consumed during order placement or automatically expired past their `expiresAt` date.

For more information, see [Overlay recommendations](../recommendations/index.md#overlay-recommendations).

### May 11, 2026

#### Flexible discounts are now discoverable before their start date

Partners can now retrieve upcoming flexible discounts using `GET /v3/flex-discounts`, so you can see upcoming offers ahead of their go-live date. This is the default behavior for the endpoint; no new parameters are required to see those discounts.

**What changed?**

The `GET /v3/flex-discounts` endpoint now returns upcoming flexible discounts in addition to those that are already live by default.

**Important:** A discount with a future `startDate` will still show `status: ACTIVE`. For integrations, `ACTIVE` should not be read as “can be applied to an order today.” Use `startDate` relative to the current date to decide whether a discount is eligible for orders now.

**Why it matters**

Partners can now prepare marketing campaigns, brief resellers, and configure storefronts ahead of a discount's live date, rather than waiting for comms or account-manager outreach

**Action required**

| Action                         | Details                                                                                                                                                                      |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Gate discount use on startDate | The status field alone no longer indicates whether a discount is live. Compare startDate to the current date to determine if a discount can be applied to orders today.     |
| Audit existing logic            | Find any code paths that assume `status: ACTIVE` means “usable right now” and align them with the rule above.                                                                              |
| To keep legacy behavior                 | Pass `start-date=<today>` as a query parameter to return only currently-live discounts to replicate the previous behavior of the API.                                                       |

For more information, see [Manage Flexible Discounts](../flex-discounts/index.md).

### April 09, 2026

#### Support for automatic discount continuity across renewals

The discount reusability allows eligible discounts to be reused beyond their initial end date under defined conditions. With this enhancement, a discount can be configured for extended usage if it meets the required eligibility criteria. Partners can continue to apply a reusable discount until the configured reusableUntilDate, provided the discount is used at least once before the discount end date.

**Key details**

- Allows customers to reuse an eligible discount for renewals and seat additions until a configured discount lock end date.
- Ensures customers who use a discount during its active period can continue to benefit from it for a defined time, reducing churn caused by sharp price increases.
- Enables customers to review the applied reusable discount using Preview Renewal.
- Eliminates the need for customers to explicitly opt in again using Update Subscription when a reusable discount has already been applied to an eligible subscription.
- Introduced the following changes to [Get Flexible Discounts](../flex-discounts/apis.md#get-flexible-discounts) API:
  - The `include-eligible-reusable-discounts` query parameter fetches reusable flexible discounts in the response.
  - The newly introduced `REUSABLE` value of the `status` parameter indicates whether a flexible discount is reusable.
  - The `discountLockEndDate` parameter in the response indicates the date through which a flexible discount may continue to be applied beyond its initial offering period (start/end date). Reusable discounts are identified by the presence of the discountLockEndDate field in the response.

**How reusable and non-reusable discounts work:**

In general, promotions and discounts are available only between their configured start and end dates. Reusable discounts extend this model by allowing continued application beyond the original end date, subject to prior use and configuration.

| Aspect | Standard (Non-reusable) discount | Reusable discount |
|------|----------------------------------|------------------|
| Availability | Only between the discount start and end dates. | Between the start date and beyond the end date until the discount lock end date. |
| Renewal usage | Not allowed after the discount end date. | Allowed if the discount was used at least once before the end date. |
| Seat additions after the end date | Not supported. | Supported until the discount lock end date.|
| Customer action required | Must opt in again with **Update Subscription** if applicable. | No additional opt-in required once applied. |

For more information, see [Manage Flexible Discounts](../flex-discounts/index.md).

**Sandbox changes**

The **Portal Resources > View Available Flex Discounts** page in the Sandbox UI lists the available flexible discounts. The **Edit Reusable Flex Discounts** tab allows you to change a discount's end date and test reusable flexible discounts. For more information, see [Edit reusable flexible discounts](../../sandbox/sandbox-portal/flex-discounts/index.md#edit-reusable-flexible-discounts).

### March 30, 2026

#### Early Renewals – Subscription renewal ahead of anniversary date

Facilitates the renewal of customer subscriptions before the Anniversary Date (AD). This capability enables customers to renew early while maintaining uninterrupted access to their existing subscription.

##### New capabilities

- **Early renewal window (AD‑30 to AD-1)**  
  Partners can now place renewal orders up to 30 days before the subscription’s anniversary date. Orders placed within this window are treated as renewal orders and are invoiced immediately.

- **Pricing based on date of renewal**

  Customers can benefit from the old price if they renew before a price change.

- **Three-year commitment (3YC) support**  
  For three-year commitment customers, price continues to be based on the 3YC commitment start date. Early renewals maintain compliance and may help non-compliant customers regain compliant status. Early renewals are not supported if the 3YC customer is in the last term.

- **Return policy enhancements**  
  Early renewal orders can be returned within the standard 14-day return window, even if the return occurs before the anniversary date. The anniversary date does not roll back after a return.

- **Auto-renew compatibility**  
  
  - Customers with auto-renewal enabled can still renew early. On the renewal date, any remaining quantities not covered by early renewals are automatically renewed.
  - Early renewing customers are not expected to turn off their auto-renewal configuration. Adobe intelligently handles the auto-renewals accordingly and subscription states and attributes are updated as part of the standard renewal cycle.

For more information, see:

- [Renewals - Overview](../renewals/overview.md)
- [Managing early renewals using APIs](../renewals/manual-renewals.md)
- [Managing auto-renewals using APIs](../renewals/auto-renewals.md)
- [Error codes specific to early renewals](../renewals/error-codes.md)

**Sandbox changes**

- The Customer records in the Sandbox UI displays early renewal details of subscriptions. For more information, see: [View customer details in Sandbox](../../sandbox/sandbox-portal/customer-management/get-customer-details.md).

### March 23, 2026

#### Pricing and invoicing data available in Get Order APIs

The VIP Marketplace now provides partners with enhanced access to pricing and invoicing information through the `GET Order by ID` and `GET Order History` APIs.

These enhancements allow partners to view the same pricing elements that appear in the invoice spreadsheets, which improves transparency and reconciliation accuracy.

#### New capabilities

- Pricing is now available in the following APIs when the `fetch-price=true` query parameter is included in the request:

  - Get Order by ID
  - Get Order History

- Partners can retrieve detailed pricing and invoicing data directly through these API responses, including:

  - `partnerPrice`
  - `discountedPartnerPrice`
  - `netPartnerPrice`
  - `lineItemPartnerPrice`
  - `pricingSummary`

- Pricing is returned only for:

  - Single‑currency orders
  - Orders with completed status (1000)
  - Orders placed after the pricing feature was introduced

- Additional details

  - The `proratedDays` field appears when pricing is fetched for mid‑term purchases.
Multi‑currency pricing for previews is not supported.

For more information, see:

- [Preview with Pricing](../order-management/order-scenarios.md)
- [Get order by ID](../order-management/get-order.md#get-details-of-a-specific-order)
- [Get order history for a customer](../order-management/get-order.md#get-the-order-history-of-a-customer)

**Sandbox changes**

- The Order and Customer records in the Sandbox UI display pricing information. For more information, see: [View order details in Sandbox](../../sandbox/sandbox-portal/order-management/view-order-details.md) and [View customer details in Sandbox](../../sandbox/sandbox-portal/customer-management/get-customer-details.md).

### March 16, 2026

#### Flexible Discounts – Introductory offers support

This release enhances the Flexible Discounts capability in VIP Marketplace to support Introductory Offers as a new discount category. The introductory offer is a type of discount that helps partners apply a fixed-price discount to a customer’s first purchase or first-time use of a specific product. Some benefits include:

- Incentivizing early onboarding of new Adobe products
- Transitioning from SKU-based promotions to promotional codes

**New capabilities:**

- **Category filtering:**  
  The newly introduced `categories` query parameter of the [Fetch Flexible Discounts](../flex-discounts/apis.md#get-flexible-discounts) endpoint supports filtering by category. Supported values:
  - `STANDARD`: Regular Flexible Discounts (% off, $ off)
  - `INTRO`: Introductory Offers

- **New discount type:**  
  The `type` parameter with value `FIXED_PRICE` allows partners to offer a product at a fixed price, regardless of its original price.
  *Example:* Adobe Express at $39.99 for new customers.

- **Eligibility enhancements:**  
  Flexible Discounts for Introductory Offers can be applied only if the customer has never owned the product previously.

For more information, see:

- [Flexible Discounts](../flex-discounts/index.md)
- [Manage Flexible Discounts using APIs](../flex-discounts/apis.md)

### February 11, 2026

#### Modified Price List documentation

- Added a disclaimer in the Price List documentation, stating that using the `includeOfferAttributes` parameter in the request, the API will attempt to return the specified attributes for each offer. However, it is not guaranteed that every offer in the response will contain all the requested attributes. The availability of each attribute depends on the underlying data applicability and validity for the specific offer. If an attribute is not relevant or does not have a valid (non-null) value for a given offer, it may be omitted from that offer’s attribute section in the response.

  For more information, see [Manage Price Lists](../manage-pricing/index.md).

### January 08, 2026

#### Flexible Discounts for subscription renewals

Partners can now access details about flexible discounts for a customer and apply them in the subscription’s auto-renewal settings while creating or updating the subscription.

**New capabilities:**

- [Preview Renewal with flexible discount code](../flex-discounts/apis.md#preview-renewal-with-flexible-discount-code)
- [Manual preview renewal with flexible discount code](../flex-discounts/apis.md#manual-preview-renewal-order-with-flexible-discount-code)
- [Create a scheduled Subscription with flexible discount](../flex-discounts/apis.md#create-a-scheduled-subscription-with-flexible-discount)
- [Update Subscription with a flexible discount code](../flex-discounts/apis.md#update-a-subscription-with-flexible-discount-code)
- [Remove  flexible discount from a subscription](../flex-discounts/apis.md#remove-a-flexible-discount-from-a-subscription)

**Other API documentation changes:**

- Updated [Create Subscription](../subscription-management/create-subscription.md) and [Update Subscription](../subscription-management/update-subscription.md) endpoint documentation to include the newly introduced `flexDiscountCodes` parameter in request and response.
- Updated [Subscription (top-level resource)](../references/resources.md#subscription-top-level-resource) section to include the `flexDiscountCodes` parameter.

**Sandbox changes:**

- In **Manage Records > Customers**, you can now view the subscription details, including any flexible discounts that have been applied.
- For more information, see [Manage Flexible Discounts](../../sandbox/sandbox-portal/flex-discounts/index.md#view-flexible-discounts-applied-to-a-subscription).

### January 06, 2026

#### The Fetch Price List API now supports price lists for Large Government Agencies (LGA)

To retrieve LGA price lists, use the `priceListType` request parameter with the value `STD-LGA`, which specifies that the Price List is intended for LGA customers. Read more about [Fetch Price List API](../manage-pricing/index.md).

### December 11, 2025

#### Mid-term upgrades

Partners can upgrade customer subscriptions during the active term, without waiting for the renewal date.

**New capabilities**

- [Upgrade path discovery](../mid-term/apis.md#discover-upgrade-path) - 
  Partners can retrieve valid upgrade paths using the new [GET Offer Switch Paths](../mid-term/apis.md#discover-upgrade-path) API, filtered by market segment, country, and language.

- [Preview switch order](../mid-term/apis.md#2-preview-switch-order) - 
  A new `orderType` value, **`PREVIEW_SWITCH`**, has been added to the **Create Order API**. This allows partners to generate upgrade quotes before placing a switch order.

- [Switch order execution](../mid-term/apis.md#apply-switch-plan) - 
  Partners can place upgrade orders using the `SWITCH` order type, specifying both the "From" and "To" product details. The API supports automatic user reassignment via the `reassign-users=true` query parameter.

- [Upgrade reversion](../mid-term/apis.md#revert-switch-order) - Partners can revert a switch order within 14 days using the new `REVERT_SWITCH` and `PREVIEW_REVERT_SWITCH` order types. This restores the original subscription and de-provisions the upgraded product.

- [Partial and full upgrades](../mid-term/apis.md#discover-upgrade-path) -  The system supports both full and partial upgrades, including seat expansions and product transitions (example: Acrobat Standard to Acrobat Pro).

- [Enhanced Error Handling](../mid-term/error-codes.md) -  Several new error codes have been introduced to provide clear feedback for mid-term upgrade scenarios, including:

  - 2149: Quantity mismatch
  - 2150: Switch path validity check failed
  - 2151: Quantity exceeded
  - 2152: Multiple line items not supported
  - 2153: Line item and canceling line item mismatch
  - 2154: Upgrade not supported
  - 3115: Invalid subscription

Read more about [Mid-term upgrades](../mid-term/index.md).

### November 11, 2025

#### Change to reseller change approval code validity

- The reseller approval code is now valid for 7 days, an increase from the previous 72 hours. This code is emailed to all customer administrators, who then share it with the new reseller to authorize the transfer. Read more about [Reseller change process](../reseller-change/index.md).

#### Display source of the Order in Create Order and Get Order API responses

- Added the `source` parameter in the responses of [Create Order](../order-management/create-order.md) and [Get Order](../order-management/get-order.md) APIs to indicate the origin of the order. Possible values are: `API` or `System`.

#### Changes to Get Customer List and Get Reseller List APIs

- Added the `companyProfile.companyName` parameter to [Get Customer List](../customer-account/get-customer-list.md) and [Get Reseller List](../reseller-account/get-reseller-list.md) API responses to display the customer name and reseller name, respectively.

#### Display deploymentID and currencyCode in Reseller Transfer API responses

- Added `deploymentId` and `currencyCode` parameters to the responses of [Preview Reseller Transfer](../reseller-change/preview-transfer.md), [Commit Transfer](../reseller-change/commit-transfer.md), and [Get Reseller Transfer](../reseller-change/get-transfer.md) APIs.

#### Base part number in the GET Open Acquisitions API response

- Introduced the `baseOfferId` parameter in the response payload of the GET Open Acquisitions (aka GET Licenses Pending Partner Order) API. This parameter in the API response allows partners to match the correct part number using product name details from notification emails and proceed with order placement.

  Read more about [Get licenses pending partner order API](../customer-account/get-licenses.md).

### August 22, 2025

#### Preview with pricing

- Partners can now retrieve the pricing details in the Preview Order and Preview Renewal APIs by setting the `fetch-price` query parameter to `true` in the request URL. This returns real-time partner pricing details for Adobe products, helping partners and resellers better estimate how much Adobe will invoice for an order.
  - Introduced `pricing` object in the `lineItem` level of the Preview Order and Preview Renewal API responses.
  - Added `pricingSummary` object to provide summarized pricing details of all line items.
  - Introduced new `fetch-price` query parameter for both Preview Order and Preview Renewal scenarios.
  - Introduced new `proratedDays` parameter in the response of Preview Order and Preview Renewal APIs to indicate the number of days for which the order will be invoiced. This parameter appears only when the `fetch-price` parameter is set to `true` in the request.
  - A [new error code (2148)](../references/error-handling.md) has been introduced for the `Preview Order` and `Preview Renewal` APIs to handle pricing requests involving multiple currencies.

  Read more about [preview with pricing](../order-management/order-scenarios.md).

#### Get Customer List and Get Reseller List APIs

- The [Get Reseller List API](../reseller-account/get-reseller-list.md) enables partners to retrieve a list of resellers linked to a distributor.
  - The API supports filtering by reseller status and sorting by creation date or reseller name. \<br /\>Read more about [Get Reseller List API](../reseller-account/get-reseller-list.md).
- The [Get Customer List API](../customer-account/get-customer-list.md) enables partners to retrieve customer accounts associated with a specific reseller.
  - This API is essential for partners who manage customer portfolios and require precise, real-time access to customer data for quoting, reporting, and renewal planning. \<br /\>Read more about [Get Customer List API](../customer-account/get-customer-list.md).

### June 19, 2025

#### Fetch Price List

- Partners can leverage the `Fetch Price List` API to retrieve up-to-date pricing information for Adobe products. This API modernizes Adobe’s price list distribution process. Read more about [how to access price lists using Fetch Price List API](../manage-pricing/index.md).
  - Introduced new [error codes specific to the Price List API](../manage-pricing/index.md#error-codes-specific-to-fetch-price-list-api).

### May 09, 2025

#### Manage Flexible Discounts

- Partners can access flexible discounts tailored to specific products, market segments, and countries, and apply them during the order process. Read more about [how to manage flexible discounts](../flex-discounts/index.md). \<br /\>The major [API changes](../flex-discounts/apis.md) include:

  - Introduced the `GET /v3/flex-discounts` API to get the list of available flexible discounts.
  - Preview Order API returns the applicable flexible discounts for the customer.
  - Partners can place the order by applying the  flexible discount code received.
  - Introduced [new error codes specific to Flexible Discounts](../flex-discounts/error-codes.md).

#### Fetch Recommendations

- Recommendations API enables VIP Marketplace partners to deliver intelligent, personalized, and in-context product recommendations, enhancing customer experience through upsell, cross-sell, and add-on opportunities. Read more about [how to manage recommendations](../recommendations/index.md). \<br /\> Major [API changes](../recommendations/apis.md) include:
  - Partners can use `POST /v3/recommendations` API to fetch the relevant product recommendations.
  - Both Preview Order and Preview Renewal APIs fetch the applicable recommendations.
  - Both Get Subscriptions and Get Order APIs can fetch recommendations.
  - Introduced new [error codes specific to recommendations](../recommendations/error-codes.md).

### January 23, 2025

#### Migrate High Volume Discount (HVD) customers from VIP

- High Volume Discount (HVD) customers in VIP can now migrate to VIP Marketplace. See [Migrate High Volume Discount customers from VIP to VIP Marketplace](../migration/migrate-hvd.md) for more details.

#### Manage High Growth Offers

- Introduced High Growth Offers for existing Acrobat Pro customers. These offers will replace the current High Volume Discounting program that exists in VIP.  See [Manage High Growth Offers](../customer-account/high-growth.md) for more details.

### Earlier releases from 2024

- Included customer's VIP renewal status within migration preview API response. See [Preview Offer](../migration/preview-offers.md) for more details.
- Ability to place renewal orders after anniversary date

  Added allowedActions field in the Get All Subscriptions for a Customer API to indicate the subscriptions that can be selected for manual renewals. See [Get Subscription Details](../subscription-management/get-details.md) for more information.

- The newly introduced `RENEWAL` order type in the Create Order API is used for renewals that are initiated after the anniversary date. See [Create Order Scenarios](../order-management/order-scenarios.md) for more details.
- Enabling Global customers for Create Subscription.

  Global customers can now use Create Subscription API to create scheduled subscriptions. See [Create Subscriptions](../subscription-management/create-subscription.md) for more details.

- Create and manage linked memberships

  Adding support for creating and managing linked memberships that facilitates combining purchases across linked customer accounts to achieve better volume discounts. See [Manage linked memberships](../customer-account/linked-membership.md) for more information.

- “Late renewals” or “Renewal” Order Type

  Introducing a new Order Type for partners to place “late renewal” after anniversary date. See  [Create Order](../order-management/create-order.md) for more information.

- Create orders

  Implemented a validation to prevent partners from placing new orders before the subscription’s anniversary date. If a partner attempts to place an order before this date, an error message will appear as the response.

- Worldwide offers:

  - Added ability to enable a customer for worldwide (global) sales
  - Added ability to create “Deployments” for a customer to purchase worldwide offers
  - Added an optional currencyCode to the order lineItem level to support global deployments
  - Added deploymentId to order lineItem (read/write)
  - Added deploymentId and currencyCode to subscription resource (read only)
  - Added deploymentId and currencyCode to transfer resource (read only)

- Included 3yc info in preview migration and preview/execution of reseller change API calls.

- Create Subscription:

  - Added ability to create future dated subscription that would become active on next anniversary date. See [Create Subscription](../subscription-management/create-subscription.md) for more information.

- Added a new API to fetch all customers (under a given reseller) who have added seats via Adobe’s Admin console.
- Added a new API to fetch all seats/licenses added by a given customer via admin console.
- These APIs will inform our partners to place corresponding orders backing the seats added by the customers via admin console.
- Added new Error Code for Preview / Create Transfer response. See [Status Codes & Error Handling](../references/error-handling.md) for more information.
- Added self-service capability for a customer and partner to move between resellers/partners. See [Reseller Change Process](../reseller-change/index.md) for more information.

## Sandbox changes

### November 27, 2026

#### Local currency support

**Sandbox availability:** Sandbox has been updated to support the local currency API changes, enabling partners to test their integrations. This update does not include any Sandbox UI changes.

For more information, see [Local currency support](../manage-pricing/index.md#local-currency-support).

### November 23, 2026

#### Testing Propensity Signals in sandbox

A set of 13 predefined test seeds is configured in the Sandbox so you can exercise every combination of rating level and empty-array behavior during integration testing. Each seed returns a fixed response.

For more information, see [Testing Propensity Signals in sandbox](../../sandbox/sandbox-portal/recommendations/index.md#testing-propensity-signals-in-sandbox).

#### Data exports

Data exports enable partners to retrieve data across their resellers as downloadable CSV reports. Currently, the churn propensity dataset is the only available report type.

For more information, see the [Data exports overview](../data-exports/index.md), [Manage data exports using APIs](../data-exports/apis.md), [Error codes for data exports](../data-exports/error-codes.md), and [Test data exports in Sandbox](../../sandbox/sandbox-portal/data-exports/index.md).

### August 25, 2026

#### Sandbox health check API and portal status banners

Partners can verify Sandbox availability before running integration tests using a new health check API, and can see planned maintenance, known issues, and partial service disruptions communicated directly in the Sandbox Portal through a new status banner.

**What's included**

- **Health check API:** Query `GET /v1/health` to confirm whether VIP Marketplace Sandbox and its underlying business components, customer management, order management, subscription management, and the Sandbox Partner Portal backend, are healthy before sending customer, order, or subscription requests. See [Health check API](../../sandbox/sandbox-portal/monitor-sandbox-health/health-check.md).
- **Automatic Service Unavailable message:** The Sandbox Portal now performs a health check when it loads and displays a full-page Service Unavailable message if the backend is unreachable, instead of loading partial or inconsistent content.
- **Sandbox maintenance and outage banner:** Administrators can publish a banner at the top of the Sandbox Portal to communicate planned maintenance windows, known issues, or partial service disruptions, using **Info**, **Warning**, or **Critical** severity levels.

**Why it matters**

Partners can confirm Sandbox availability before running batch integration tests or automate monitoring and alerting on repeated 503 responses, rather than discovering an outage mid-test. The Portal banner also gives partners visibility into ongoing maintenance or known issues without needing to check a separate status page.

**Action required**

| Action | Details |
|---|---|
| Call `/v1/health` before bulk operations | Poll the endpoint before sending a batch of customer, order, or subscription requests, not before every individual call. |
| Respect the minimum poll interval | Use a minimum polling interval of 30 to 60 seconds. Avoid repeated calls during a service disruption. |
| Handle component-level `DOWN` states | Pause requests to the affected business area (customer, order, or subscription management) until it reports `UP` again. |

For more information, see [Monitor Sandbox health](../../sandbox/sandbox-portal/monitor-sandbox-health/index.md), [Health check API](../../sandbox/sandbox-portal/monitor-sandbox-health/health-check.md), and [Banners](../../sandbox/sandbox-portal/monitor-sandbox-health/banner.md).

### August 13, 2026

#### Partial quantity returns for VIP Marketplace orders

The Order details also display the remaining quantity available for return. For more information, see [Cancel an order in Sandbox](../../sandbox/sandbox-portal/order-management/cancel-order.md).

### July 27, 2026

Support for closed discounts in the Sandbox portal:

- The **Portal Resources > View Available Flex Discounts** page now includes two new tabs, **Closed Discount Templates** and **Closed Discounts (Customer-Specific)**. Distributors can view available closed discount templates by market segment and create, search for, or delete customer-specific closed discount codes for testing purposes.
- For more information, see [Create, view, and manage closed discounts](../../sandbox/sandbox-portal/flex-discounts/index.md#create-view-and-manage-closed-discounts).

### April 09, 2026

#### Support for automatic discount continuity across renewals

The **Portal Resources > View Available Flex Discounts** page in the Sandbox UI lists the available flexible discounts. The **Edit Reusable Flex Discounts** tab allows you to change a discount's end date and test reusable flexible discounts. For more information, see [Edit reusable flexible discounts](../../sandbox/sandbox-portal/flex-discounts/index.md#edit-reusable-flexible-discounts).

### March 30, 2026

#### Early Renewals – Subscription renewal ahead of anniversary date

- The Customer records in the Sandbox UI displays early renewal details of subscriptions. For more information, see: [View customer details in Sandbox](../../sandbox/sandbox-portal/customer-management/get-customer-details.md).

### March 23, 2026

#### Pricing and invoicing data available in Get Order APIs

- The Order and Customer records in the Sandbox UI display pricing information. For more information, see: [View order details in Sandbox](../../sandbox/sandbox-portal/order-management/view-order-details.md) and [View customer details in Sandbox](../../sandbox/sandbox-portal/customer-management/get-customer-details.md).

### January 08, 2026

Changes to support on-demand flexible discount release:

- In **Manage Records > Customers**, you can now view the subscription details, including any flexible discounts that have been applied.
- For more information, see [Manage Flexible Discounts](../../sandbox/sandbox-portal/flex-discounts/index.md#view-flexible-discounts-applied-to-a-subscription).

### Earlier releases

- [View pricing data in order details](../../sandbox/sandbox-portal/order-management/view-order-details.md) and [View pricing details in customer records](../../sandbox/sandbox-portal/customer-management/get-customer-details.md)
- [Manage Flexible Discounts](../../sandbox/sandbox-portal/flex-discounts/index.md)
- [Manage Product Recommendations](../../sandbox/sandbox-portal/recommendations/index.md)
- [Manage High Growth Offers](../../sandbox/sandbox-portal/high-growth-offer/high-growth.md)
- [Migrate HVD customers from VIP to VIP Marketplace](../../sandbox/sandbox-portal/migrate-hvd-customers/migrate-hvd-customers.md)
- [Manage Linked Memberships](../../sandbox/sandbox-portal/linked-memberships/index.md)
- [View renewal status of memberships](../../sandbox/sandbox-portal/transfer-memberships/index.md)
