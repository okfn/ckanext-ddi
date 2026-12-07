# OKF DDI Changelog

## v2.3.0 - 2026-12-07

Preparing DDI for CKAN 2.12

 - Tests run on CKAN 2.11 and 2.12. CKAN 2.10 is no longer supported
   [#14](https://github.com/okfn/ckanext-ddi/pull/14)
 - Tests use `ckanext-harvest` v1.6.3, `ckanext-scheming` 3.1.0 and Redis 7.

## v2.2.0 - 2026-05-05

 - Upgrade to CKAN 2.11 [#13](https://github.com/okfn/ckanext-ddi/pull/13)
 - Keep `geographies` and `outcome_areas` when importing a dataset

## v2.1.1 - 2023-08-21
Update call to avoid deprecations

## v2.1.0 - 2023-02-07

Preparing DDI for CKAN 2.10

New features:
 - Started using CSRF for CKAN 2.10
 - Upgrade `ckanext-harvest` for tests

## v2.04 - 2022-02-01
New features:
 - Force to include `country_codes` (for UNHCR `geographies`) [#10](https://github.com/okfn/ckanext-ddi/pull/10)

## v2.0.3 - 2021-11-29
New features:
 - Start capturing country codes from `nation` field [#9](https://github.com/okfn/ckanext-ddi/pull/9)
