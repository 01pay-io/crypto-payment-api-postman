[![Crypto payment API: Postman collection by 01Pay](.github/banner.png)](https://01pay.io)

# Crypto payment API: Postman collection

Every call of the 01Pay crypto payment API with ready examples. Run a payment from creation to `paid` without real money, then send a signed webhook to your own handler, even on localhost. The file also opens in Insomnia, Bruno and Hoppscotch.

[Download](https://github.com/01pay-io/crypto-payment-api-postman/releases/latest) · [API reference](https://app.01pay.io/docs) · [Create an account](https://app.01pay.io/?lang=en#register) · [01pay.io](https://01pay.io)

## Start in three minutes

1. Download [`01pay-postman-collection.json`](01pay-postman-collection.json).
2. In Postman choose **Import** and pick the file.
3. In the [01Pay dashboard](https://app.01pay.io/?lang=en#register), under **API keys**, switch on **Test key** and create one.
4. Open the collection's **Variables** and paste the key into `api_key`.
5. Send the requests of the first folder in order: list coins, create a checkout, pick a coin, pay it, read it back as `paid`.

Do not share a copy of the collection with a live key in it.

## What is inside

| Folder | Requests |
|---|---|
| Test payment, step by step | A payment from creation to `paid` |
| Other test results | Overpaid, partly paid, expired, late, underpaid |
| Checkouts | The hosted payment page with all fields |
| Invoices | An invoice in a chosen coin, search by order |
| Live key only | Balance, permanent addresses, deposits, withdrawals |
| Webhooks | A signed `invoice.paid` sent to your own server |

## Test your webhook on localhost

Put the address of your handler into `webhook_url` and the signing secret into `webhook_secret`, then send the request in the **Webhooks** folder. It goes straight from your computer, so `http://localhost` works. 01Pay itself sends webhooks to public addresses only.

## Coins and minimum amounts

| Coin | Network | Invoices from |
|---|---|---|
| USDT, USDC | Polygon | $1 |
| USDT, USDC, BNB | BNB Smart Chain | $2 |
| USDT, USDC, SOL | Solana | $2 |
| USDC, ETH | Base | $1 / $2 |
| USDT | TRON (TRC-20) | $10 |
| BTC | Bitcoin Lightning | $1 |
| BTC | Bitcoin | $20 |
| LTC, DOGE, BCH, DASH | own networks | $5 |
| ETH | Ethereum | $20 |

The [full list](https://01pay.io/accept/) has more than 30 coins on 24 networks. `GET /v1/coins` returns the ones that are available now.

## FAQ

### Do I need a paid Postman plan?

No, importing and running a collection is free.

### Do test payments move money?

No. The address in a test payment is replaced with the text `TEST-PAYMENT-DO-NOT-SEND`.

### Where is the full reference?

In the [API docs](https://app.01pay.io/docs) and in [one Markdown file](https://01pay.io/01pay-api.md) for AI assistants.

### How much does 01Pay cost?

The collection is free. The fee is 0.4% of each credited payment, with no monthly cost. See [pricing](https://01pay.io/pricing/).

## Help

Bugs and ideas: open an issue, without API keys and customer data. Your account or a payment: [support@01pay.io](mailto:support@01pay.io). Vulnerabilities: see [SECURITY.md](SECURITY.md).

## More from 01Pay

- Shops: [WooCommerce](https://github.com/01pay-io/woocommerce-crypto-payment-gateway) · [PrestaShop](https://github.com/01pay-io/prestashop-crypto-payment-gateway) · [Magento 2](https://github.com/01pay-io/magento-2-crypto-payment-gateway) · [OpenCart](https://github.com/01pay-io/opencart-crypto-payment-gateway) · [Easy Digital Downloads](https://github.com/01pay-io/easy-digital-downloads-crypto-payment-gateway) · [Paid Memberships Pro](https://github.com/01pay-io/paid-memberships-pro-crypto-payment-gateway)
- Hosting billing: [WHMCS](https://github.com/01pay-io/whmcs-crypto-payment-gateway) · [Blesta](https://github.com/01pay-io/blesta-crypto-payment-gateway) · [WISECP](https://github.com/01pay-io/wisecp-crypto-payment-gateway) · [FOSSBilling](https://github.com/01pay-io/fossbilling-crypto-payment-gateway) · [Paymenter](https://github.com/01pay-io/paymenter-crypto-payment-gateway)
- Forums and game servers: [XenForo](https://github.com/01pay-io/xenforo-crypto-payment-gateway) · [Invision Community](https://github.com/01pay-io/invision-community-crypto-payment-gateway) · [Azuriom](https://github.com/01pay-io/azuriom-crypto-payment-gateway)
- SDKs: [Node.js and TypeScript](https://github.com/01pay-io/crypto-payment-gateway-nodejs) · [Python](https://github.com/01pay-io/crypto-payment-gateway-python) · [PHP](https://github.com/01pay-io/crypto-payment-gateway-php) · [Laravel](https://github.com/01pay-io/crypto-payment-gateway-laravel) · [Go](https://github.com/01pay-io/crypto-payment-gateway-go) · [C# and .NET](https://github.com/01pay-io/crypto-payment-gateway-dotnet) · [Java and Kotlin](https://github.com/01pay-io/crypto-payment-gateway-java) · [Ruby](https://github.com/01pay-io/crypto-payment-gateway-ruby)
- Telegram bots: [Python](https://github.com/01pay-io/telegram-crypto-payments-python) · [Node.js](https://github.com/01pay-io/telegram-crypto-payments-nodejs)
- [MCP server for AI agents](https://github.com/01pay-io/crypto-payments-mcp-server) · [Postman collection](https://github.com/01pay-io/crypto-payment-api-postman)

## License

[MIT](LICENSE). Made by [01Pay](https://01pay.io).
