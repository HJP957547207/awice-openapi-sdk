# Changelog

## Volume service filter documentation — 2026-12-02

- On API servers supporting the new volume filter, request `service_type=ddu` or `ddp` and check the applied filter in `resolved.service_type`. Filtered quotes return the group and a separate `service_code`. Unfiltered quotes keep their original `service_type` values.
- Each quote includes `service_type_name`, the full Chinese service name for display. The existing SDK methods accept the filter. The Postman example and offline fixtures cover the new fields.

## 1.2.0 — 2026-12-01

- Add door-to-door freight rates by weight and volume to the PHP, Python and Java SDKs.
- Include both requests in the Postman collection and document pagination, numeric estimates and text rates.
- Verify the new signed requests and response shapes in the offline suites.

## 1.1.0 — 2026-10-20

- Publish `orderTracking` / `order_tracking`, `updateOrder` / `update_order`, and `cancelOrder` / `cancel_order` for PHP, Python and Java. Together with four create methods, options and details, all 9 order endpoints are available at 0 credits.
- Document visible customer bills in order details, saved tracking events, update/void status restrictions and idempotent requests.
- Document FCL surcharge `charge_unit` and `singleprice`, including per-container, per-bill, mixed and unknown units, legacy duplicated amounts and separate currency totals. Responses continue to pass these fields through unchanged.
- Include a Postman collection with all 9 order requests and automatic signing.
- Add standalone offline order/surcharge checks for PHP and Python, extend Java checks, and verify Postman signing.

Source release only; no Composer, PyPI or Maven Central package is published by this update.
