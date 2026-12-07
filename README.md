# Namecheap for MyBill

Register, transfer and renew domains through your Namecheap reseller account, with DNS, WhoisGuard privacy and price import.

This is the official Namecheap domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Namecheap website: https://www.namecheap.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Toggle WHOIS privacy
- Manage DNS records
- Import TLD pricing

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Namecheap** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Namecheap credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API User | text | Yes |
| API Key | password | Yes |
| Username (usually same as API User) | text | No |
| Whitelisted server IP | text | Yes |

- **API User** — Your Namecheap username. Turn on API access under Profile > Tools > Namecheap API Access.
- **Whitelisted server IP** — The public IPv4 address of this server. Add the same IP to the whitelist on the Namecheap API Access page.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-namecheap/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
