---
sidebar_position: 1
title: Install the extension
description: Composer install for byte8/module-horizon, setup:upgrade, and verifying the route mount.
---

# Install the Magento extension

The Horizon Magento extension is `byte8/module-horizon` — a thin module that mounts an AI-friendly REST API on your Magento store. The hosted gateway calls into this REST surface; agents don't talk to your Magento directly.

## Composer install

From the Magento server:

```bash
composer require byte8/module-horizon
bin/magento setup:upgrade
bin/magento setup:di:compile         # production mode only
bin/magento setup:static-content:deploy  # production mode only
bin/magento cache:flush
```

If you're using [Orbit](https://docs.byte8.io/orbit/) for zero-downtime deploys, just bump `composer.json` and the next deploy handles `setup:upgrade` plus cache flushes automatically.

## Composer registry

`byte8/module-horizon` ships from the **Byte8 Composer registry (Cargoman)**, not Packagist. If your `composer.json` doesn't already have the Byte8 repository configured, add:

```json
{
  "repositories": [
    {
      "type": "composer",
      "url": "https://cargoman.io"
    }
  ]
}
```

Authentication uses HTTP basic auth tokens issued on first Byte8 sign-up. Configure in `auth.json`:

```bash
composer config --global --auth http-basic.cargoman.io <username> <token>
```

If your CI runs Composer (and it should), drop the same credentials into the CI secrets — Orbit users can use a personal access token for this.

## What gets installed

After `setup:upgrade`:

- Module `Byte8_Horizon` is registered.
- The API route is mounted — i.e. `https://your-store.example/horizon/api/v1/*`.
- A new table `byte8_horizon_product_index` is created, kept fresh by the native `byte8_horizon_product` indexer (see [Index freshness](/docs/magento-extension/indexer)).
- A CLI command `bin/magento horizon:reindex` for full index rebuilds (alias of `indexer:reindex byte8_horizon_product`).
- An admin config section appears at **Stores → Configuration → Byte8 → Horizon**.

## Verify the route is mounted

The simplest smoke test — from anywhere with internet access:

```bash
curl -i https://your-store.example/horizon/api/v1/health
```

Before configuration you'll get a `503` with code `DISABLED` (module not enabled yet) or `NOT_CONFIGURED` (no API key saved) — that's correct: the endpoint exists, it just isn't configured. If you get a Magento 404 page, `setup:upgrade` didn't pick up the module — recheck the install.

Once **Enabled** is on and the API key is set in admin (next page), the same endpoint returns `200` when called with the `X-Horizon-Key: <key>` header — and `401` for a wrong or missing key.

## Updating the extension

```bash
composer update byte8/module-horizon
bin/magento setup:upgrade
bin/magento cache:flush
```

The `RELEASING.md` in the module repo and the [Horizon changelog](/blog) list breaking changes per minor version. We don't ship breaking changes in patch releases.

## Uninstalling

```bash
composer remove byte8/module-horizon
bin/magento setup:upgrade
bin/magento cache:flush
```

This unmounts the route and removes the module's config section. The `byte8_horizon_product_index` table and the module's rows in `core_config_data` stay behind, as with any Magento module removed through Composer. To remove the package, the table and the config rows in one step use `bin/magento module:uninstall -r Byte8_Horizon` instead of `composer remove`. Your data in the Horizon dashboard (store record, historic usage) is untouched — delete the store from the dashboard separately if you want it gone.

## Next

- [Configuration reference](/docs/magento-extension/configuration) — every admin field, every CLI flag.
- [Indexer behaviour](/docs/magento-extension/indexer) — when AI sees stale data and how to control that.
