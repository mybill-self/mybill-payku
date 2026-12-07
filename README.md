# Payku for MyBill

Webpay, cards and bank transfers in Chile through Payku, confirmed by a transaction lookup.

This is the official Payku payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Payku website: https://www.payku.cl
- Payku API documentation: https://docs.payku.com/cl/api/transaction/

## What it does

- Signed webhook notifications

## Supported currencies

CLP

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Payku** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Payku credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Public Token | password | Yes |
| Payment method | select | No |

- **Public Token** — Token público from your Payku account. Use the sandbox token in test mode.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-payku/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
