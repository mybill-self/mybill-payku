# Payku integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `payku`
- Class: `Modules\PaymentGateways\Payku\PaykuGateway`
- Installed path: `modules/payment-gateways/payku/PaykuGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `public_token` (password), required — Public Token. Token público from your Payku account. Use the sandbox token in test mode.
- `payment` (select) — Payment method

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
