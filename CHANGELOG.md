# Changelog

What's new in TronRental. The same log, with tag filters and an RSS feed, is published at https://docs.tronrental.com/changelog.

## 2026-12-30 · Check an address through the API

Tags: API, Energy, Bandwidth

One request tells you whether a TRON address is activated, its TRX and USDT balances, and its energy and bandwidth, including the bandwidth it can spend now. No API key is needed. [Check Address](https://docs.tronrental.com/api-reference/energy/address-info)

## 2026-12-30 · Transfer Packages: what a refused purchase charged

Tags: Transfer Packages, API

When the purchase of a package from your balance is refused, the API error now has a code that says what was charged: nothing, only the address activation, or unknown. If it is unknown, check the purchase before you try again. [Buy Package](https://docs.tronrental.com/api-reference/transfer-packages/buy)

## 2026-12-29 · Withdrawals in TRX only

Tags: Withdrawals, API

Breaking change: the balance is now withdrawn in TRX only. The USDT option is gone from the withdrawal page and from the AI assistant, and the API returns `400 USDT_WITHDRAWAL_CLOSED` for `currency: USDT` without charging anything. The USDT rate lock endpoint is removed, and `GET /v1/account/withdrawal-fee` no longer returns the USDT fields. Your earlier USDT withdrawals stay in the history. Deposits and invoices in USDT work as before. [Withdrawals](https://docs.tronrental.com/api-reference/account/withdrawals)

## 2026-12-28 · USDT rate with no fee

Tags: Payments, Withdrawals

USDT is now converted to TRX at the current Binance rate, with no fee. Before, 2% was added to the rate, so the same USDT deposit now brings 2% more TRX to your balance. Invoices and transfer packages paid in USDT, as well as USDT withdrawals, use the same rate. [Deposits](https://docs.tronrental.com/api-reference/account/deposits)

Since 2026-12-29: the balance is withdrawn in TRX only; withdrawals in USDT are closed.

## 2026-12-28 · Smart Mode or energy Auto-Refill: one per address

Tags: Smart Mode, Auto-Refill, API

Breaking change: Smart Mode and energy Auto-Refill no longer run together on one address of an account, so you do not pay for both. While one of them is on, turning on the other returns `400 SMART_MODE_AUTOREFILL_ON` or `409 AUTOREFILL_SMART_MODE_ON`: pause or delete the first one and try again. Bandwidth Auto-Refill works next to Smart Mode as before. [Auto Refill Overview](https://docs.tronrental.com/api-reference/auto-refill/overview)

## 2026-12-28 · Energy Broadcaster: use your own bandwidth first

Tags: Broadcaster, Bandwidth

Energy Broadcaster can now use the sender's own bandwidth first, including the free daily 600, and charge you for bandwidth only when it is not enough. Choose "Own first" under "Delegate bandwidth" in the broadcaster settings. At least 1 TRX must be left on the sender's address after the transfer, otherwise bandwidth is delegated and charged as before. [Energy Broadcaster](https://docs.tronrental.com/resources/energy-broadcaster)

## 2026-12-28 · Refund for an activation that did not get into a block

Tags: API

If an activation transaction does not get into a block, for example because someone else activated the address in the same seconds, the charge automatically returns to your balance. About 3 minutes after the first `activation.updated` event a second one arrives, with the same `data.id` and with `cost_trx` equal to `0`. If you track spending by webhooks, take both events into account. [Webhooks Overview](https://docs.tronrental.com/api-reference/webhooks/overview)

## 2026-12-27 · Delegation hashes of large energy orders

Tags: Energy, API

An energy order over 1,000,000 may be delivered in parts. The API and the `order.updated` webhook now return a `delegations` list for such orders: the `txid` and `volume` of each part. The `delegate_txid` field holds the first known hash from this list. [Get Order](https://docs.tronrental.com/api-reference/orders/get-order)

## 2026-12-27 · Energy price alerts: choose when to get them

Tags: Energy, API

Get the energy price in Telegram once a day, when it drops below yours, when it changes by a step you set, or at every change. At launch, you could choose the mode in the dashboard, in the Telegram bot or through the API. Until you choose a mode, the alerts are off. [Energy Price Alerts](https://docs.tronrental.com/api-reference/account/energy-price-alerts)

Since 2026-12-29: the API key can only read these settings. Change them in the dashboard or the Telegram bot.

## 2026-12-27 · Deleting transfer packages

Tags: Transfer Packages, API

Remove a closed or paused package from your list and archive for good, in the dashboard or through the API. Deleting a paused package burns its unused transfers without a refund, so you have to confirm their number. [Delete Package](https://docs.tronrental.com/api-reference/transfer-packages/delete)

## 2026-12-25 · Energy Broadcaster: account permission changes

Tags: Broadcaster, Bandwidth

You can now change account permissions through Energy Broadcaster: the sender's address gets bandwidth for such a transaction, as it does for a TRX transfer. The network fee for changing permissions, 100 TRX, is still paid by the sender. [Energy Broadcaster](https://tronrental.com/en/energy-broadcaster)

## 2026-12-23 · Energy rental from 5 minutes

Tags: Energy, API

Rent energy for any term from 5 to 59 minutes, not only for an hour: on the website, in the Telegram bot and through the API, where `duration` takes any whole number of minutes from `5m` to `59m`. Minute terms are paid from your balance; an invoice still buys energy for an hour. [Buy TRON Energy](https://tronrental.com/en/buy-tron-energy)

## 2026-12-23 · Early reclaim of energy orders

Tags: Energy, API

Take back the energy of an order as soon as the address has made the transfer it was rented for, instead of waiting for the end of the term: `POST /orders/{order_id}/reclaim` now accepts energy orders, not only bandwidth ones. The unused time is not refunded. An order that cannot be reclaimed early is refused with `409 ORDER_NOT_RECLAIMABLE`. [Reclaim Order](https://docs.tronrental.com/api-reference/orders/reclaim-order)

## 2026-12-23 · Node API: Ethereum-style JSON-RPC

Tags: Node API

Node API answers Ethereum-style `eth_*` calls at `/jsonrpc`, with the same key as the other methods. Read balances, contracts, blocks and logs with ethers, viem or web3.py. JSON-RPC only reads: send transactions through `/wallet`. [JSON-RPC](https://docs.tronrental.com/node-api/json-rpc)

## 2026-12-23 · Agent tool new_deposit_address removed

Tags: Payments, API

Breaking change: the agent tool `new_deposit_address` is removed, and API keys and connected apps can no longer issue a new deposit address. Get a new address in the dashboard as the account owner or as a team member with the Settings permission. `get_deposit_address` and `list_deposits` work as before. [Tools](https://docs.tronrental.com/agents/reference/tools)

## 2026-12-17 · Staking from your balance closed to new stakes

Tags: Staking, API

TronRental no longer accepts new stakes from your balance. Stakes made earlier keep earning rewards, and you can claim and unstake them in the dashboard as before. To stake TRX now, use non-custodial staking, where the TRX stays in your own wallet. Breaking change: the `stake` agent tool is removed, and a connected app gets `403 AGENT_ROUTE_CLOSED` on that route; `unstake`, `cancel_unstake` and `claim_stake` still work. [Staking](https://tronrental.com/en/staking)

## 2026-12-17 · Your own prices in GET /prices

Tags: Energy, Bandwidth, API

Send your API key to `GET /prices` and the response holds your account's own prices instead of the public ones. `bandwidth_trx` is then exactly what buying 350 bandwidth charges you, fixed fee included. [Get Prices](https://docs.tronrental.com/api-reference/energy/get-prices)

## 2026-12-16 · API keys created by team members

Tags: API

Breaking change: an API key that a team member creates on a team account reaches only the routes of the agent tools catalog, with the permissions of the member's role, the same as a connected app. Any other route answers `403 AGENT_ROUTE_CLOSED`; for such a route, use an API key created by the account owner. [Permissions](https://docs.tronrental.com/agents/reference/permissions)

## 2026-12-15 · Unlimited bandwidth rental

Tags: Bandwidth, API

Keep bandwidth on an address with no end date. Each next day is bought at your account's price and charged to your balance about 10 minutes before the paid one ends, until you cancel the rental or the balance runs out. Choose from 1 to 100,000 bandwidth a day, and pause, resume or cancel a rental in the dashboard or through the API. [Start Unlimited Rental](https://docs.tronrental.com/api-reference/bandwidth/start-unlimited-rental)

## 2026-12-14 · Energy Broadcaster API

Tags: Broadcaster, API

Create, list, change, pause and delete your Energy Broadcaster URLs through the API: the same broadcasters as on the Broadcast page of your dashboard. An API key or a connected app needs the `broadcaster` scope. [Energy Broadcaster Overview](https://docs.tronrental.com/api-reference/broadcast/overview)

## 2026-12-14 · Activation cost in quotes and order webhooks

Tags: Energy, Bandwidth, API

Pass `target_address` to `GET /energy/quote/me` or `GET /bandwidth/quote/me`: if the address does not exist on-chain yet, `activation_cost_trx` shows what activating it costs on top of `total_trx`. The `order.updated` webhook carries the activation cost of the order as well. [Quote Price](https://docs.tronrental.com/api-reference/energy/quote)

## 2026-12-14 · Safe retries for Smart Mode, Auto-Bandwidth and Auto-Refill

Tags: Smart Mode, Auto-Bandwidth, Auto-Refill, API

Send an `Idempotency-Key` header when you activate Smart Mode or create an Auto-Bandwidth subscription or an Auto-Refill rule: a retry with the same key and the same body returns the first response instead of creating a second one. [Activate](https://docs.tronrental.com/api-reference/smart-mode/activate)

## 2026-12-13 · Energy price chart

Tags: Energy

The Price page now charts the public energy price over time: candles or a line, timeframes from 5 minutes to 1 week, the volume of paid energy orders and your device's time zone. Scroll back for the history. [Energy price](https://tronrental.com/en/price)

## 2026-12-11 · Smart Mode: choose the bandwidth guarantee volume

Tags: Smart Mode, Bandwidth, API

With BW Guarantee on, choose how much bandwidth Smart Mode keeps on the address, from 350 to 5,000 units: 350 covers one USDT transfer, 700 covers two in a row. The daily fee follows the volume; in the API, pass `bw_amount` to Activate. [Activate](https://docs.tronrental.com/api-reference/smart-mode/activate)

## 2026-12-10 · Webhook URLs on test and TronRental domains refused

Tags: API

Breaking change: a webhook URL on an example or test domain, such as `example.com` or a name under `.test`, `.localhost` or `.internal`, or on a TronRental domain is refused with `422` when you save it. Such a URL saved earlier receives no deliveries. [Webhooks Overview](https://docs.tronrental.com/api-reference/webhooks/overview)

## 2026-12-09 · Webhook event id and retries for up to 8 hours

Tags: API

Every webhook delivery carries an event `id`, also in the `X-Webhook-Id` header; a retry of the same event has the same `id`, so a repeat is easy to drop. After no answer, a `5xx`, `408` or `429`, an event is retried for up to about 8 hours; any other `3xx` or `4xx` is final. Breaking change: a URL with a port other than the default, `80`, `443` or `1024`–`65535` outside well-known service ports is refused with `422` when saved and receives nothing. [Webhooks Overview](https://docs.tronrental.com/api-reference/webhooks/overview)

## 2026-12-08 · Transfer Packages: one daily fee per address

Tags: Transfer Packages

The daily fee of Transfer Packages is charged per address, not per package: all your packages on one address pay one transfer every 24 hours together, from the oldest active package that still has transfers left. A package bought for an address where you already have an active package starts with all its transfers. [Transfer Packages Overview](https://docs.tronrental.com/api-reference/transfer-packages/overview)

## 2026-12-07 · Energy Broadcaster: allowed sender addresses

Tags: Broadcaster

List your wallets' addresses in the broadcaster settings, up to 100, and only transactions from them get energy; a transaction from any other address is rejected and nothing is charged. With the list empty, any address can use the broadcaster, as before. [Energy Broadcaster](https://docs.tronrental.com/resources/energy-broadcaster)

## 2026-11-27 · Withdrawal amounts in whole SUN

Tags: Withdrawals, API

Breaking change: the withdrawal amount `amount_trx` takes at most 6 decimal places (1 SUN). A finer amount is refused with `422` before anything is charged, instead of being rounded; trailing zeros are fine. This applies to TRX and USDT withdrawals. [Withdrawals](https://docs.tronrental.com/api-reference/account/withdrawals)

Since 2026-12-29: the balance is withdrawn in TRX only; withdrawals in USDT are closed.

## 2026-11-27 · Auto-Refill rules: 10 TRX for a new account

Tags: Auto-Refill, API

Breaking change: creating an energy or bandwidth Auto-Refill rule needs at least 10 TRX on the balance, unless the account has ever deposited 10 TRX in total. Otherwise the request is refused with `402 INSUFFICIENT_BALANCE` and `required_trx`, and no rule is created. [Create Energy Rule](https://docs.tronrental.com/api-reference/auto-refill/create-energy-rule)

## 2026-11-25 · Transfer Packages: switch BW Guarantee on a bought package

Tags: Transfer Packages, Bandwidth, API

Turn BW Guarantee on or off for an active or paused package. Turning it on charges the guarantee fee for the transfers left; turning it off refunds that fee and takes the bandwidth back. Asking for the state the package already has changes nothing, so a retry is safe. [Switch BW Guarantee](https://docs.tronrental.com/api-reference/transfer-packages/set-bw)

## 2026-11-25 · Transfer Packages: name and archive wallets

Tags: Transfer Packages, API

Give each wallet of your Transfer Packages a name of up to 50 characters, move a wallet whose packages are all closed to the archive and restore it later, and list your packages page by page with the archive kept apart. [List Packages by Page](https://docs.tronrental.com/api-reference/transfer-packages/list-page)

## 2026-11-20 · AI agents over MCP

Tags: API

Connect Claude, ChatGPT, Claude Code, Cursor or any other MCP client to your account at `https://mcp.tronrental.com/mcp`. It signs in with TronRental, with nothing to install and no API key to copy, and can quote and buy energy and bandwidth, run subscriptions and create invoices. You approve each connection, choose its permissions and set its daily spending cap. [Connect an AI agent](https://tronrental.com/en/mcp)

## 2026-11-19 · Auto-renewing bandwidth rental retired

Tags: Bandwidth, API

Breaking change: the auto-renewing bandwidth rental is retired. `POST /bandwidth/rentals`, `GET /bandwidth/rentals` and the rental cancel endpoint answer `404`. To keep bandwidth on an address, use Auto-Bandwidth. [Auto Bandwidth Overview](https://docs.tronrental.com/api-reference/auto-bandwidth/overview)

## 2026-11-18 · API keys after top-ups of 100 TRX

Tags: API

Breaking change: a new API key is issued once your account's top-ups total at least 100 TRX. Below that, `POST /auth/api-keys` answers `403 API_KEY_DEPOSIT_REQUIRED` with the amount still missing in `missing_trx`. The total counts every top-up ever credited, so spending the balance does not take a key away. [Authentication](https://docs.tronrental.com/authentication)

## 2026-11-18 · Pause Transfer Packages

Tags: Transfer Packages, API

Pause all your packages on an address while it sends no transfers: the daily charge stops, and the remaining transfers are kept with no time limit. Resume them when you need the address again; your webhook receives `package.paused` and `package.resumed`. [Pause Packages](https://docs.tronrental.com/api-reference/transfer-packages/pause)

## 2026-11-18 · Move Transfer Packages to a new address

Tags: Transfer Packages, API

When the wallet that sends your transfers changes, move all your packages from the old address to the new one with all their remaining transfers. The move is free with no limit on how often, and your webhook receives `package.moved`. [Move Packages](https://docs.tronrental.com/api-reference/transfer-packages/move)

Since 2026-12-08: the new address may already hold working packages of yours; the moved transfers are added to them.

## 2026-11-17 · Lower prices for Node API plans

Tags: Node API

Node API plans and quota overage now cost less. The current prices are always listed on the plans page and in the plan catalog of the API. [Plans and Billing](https://docs.tronrental.com/node-api/plans)

## 2026-11-16 · Withdrawals and top-ups in the AI assistant chat

Tags: Withdrawals, Payments

Ask the AI assistant to withdraw TRX or USDT and it fills in a withdrawal card: check the address and amount and confirm with your 2FA code or passkey right in the card; the code never reaches the AI. Ask how to top up, and the card shows your deposit address with its QR code. [AI Assistant](https://tronrental.com/en/ai-assistant)

Since 2026-12-29: the balance is withdrawn in TRX only; withdrawals in USDT are closed.

## 2026-11-16 · Webhook events for withdrawals

Tags: Withdrawals, API

Your webhook now receives `withdrawal.completed` when a withdrawal from your balance is sent and `withdrawal.failed` when it is declined and its sum returned to your balance, whether you requested it through the API, on the website or in the Telegram bot. [Webhooks Overview](https://docs.tronrental.com/api-reference/webhooks/overview)

## 2026-11-16 · No limit on Auto-Refill rules and Auto-Bandwidth subscriptions

Tags: Auto-Refill, Auto-Bandwidth

An account can now hold any number of Auto-Refill rules and Auto-Bandwidth subscriptions, active or paused; the previous cap of 20 is gone. [Auto Refill Overview](https://docs.tronrental.com/api-reference/auto-refill/overview)

## 2026-11-13 · AI assistant

Tags: Energy, Bandwidth

Ask the TronRental AI assistant about current energy and bandwidth prices, check an address and see what you save on USDT transfers. It prepares a card to order energy or bandwidth or to connect Auto-Bandwidth, Auto-Refill, Smart Mode or the Energy Broadcaster, and nothing is bought or connected until you press the button in the card. Without an account you can ask questions, check addresses and get an invoice to pay. [AI Assistant](https://tronrental.com/en/ai-assistant)

## 2026-11-13 · Auto-Bandwidth API

Tags: Auto-Bandwidth, API

Manage Auto-Bandwidth through the API: create, change, pause and delete subscriptions, get a quote before you subscribe, and add the contracts of your own TRC-20 tokens. [Auto Bandwidth Overview](https://docs.tronrental.com/api-reference/auto-bandwidth/overview)

## 2026-11-13 · Why an order failed and what was refunded

Tags: Energy, Bandwidth, API

A failed order now says why: `fail_reason` in your orders and in the `order.updated` webhook tells what went wrong and whether a retry makes sense, and `refunded_trx` shows the amount returned to your balance. [Get Order](https://docs.tronrental.com/api-reference/orders/get-order)

## 2026-11-11 · Reclaim a bandwidth order early

Tags: Bandwidth, API

Take back the bandwidth of an order as soon as the address has made the transfer it was rented for, instead of waiting for the end of the term, with `POST /orders/{order_id}/reclaim`. The unused time is not refunded, and repeated calls are safe. [Reclaim Order](https://docs.tronrental.com/api-reference/orders/reclaim-order)

## 2026-11-09 · Price cap for energy purchases

Tags: Energy, API

`POST /energy/buy` accepts an optional `max_price_trx`: pass the `total_trx` from the quote, and an order that would cost more is refused with `409 PRICE_CHANGED` before anything is charged. The energy quote is rounded to the SUN exactly as the order is charged, and an `Idempotency-Key` header makes retries of a purchase safe. [Buy Energy](https://docs.tronrental.com/api-reference/energy/buy-energy)

## 2026-11-03 · Webhooks for every order, activations and invoices

Tags: API

`order.updated` now arrives for every energy and bandwidth order of your account, whether it was placed through the API, on the website, in the Telegram bot or by Auto-Refill; the `source` field tells them apart. New events `activation.updated` and `invoice.updated` report settled address activations and invoice status changes. [Webhooks Overview](https://docs.tronrental.com/api-reference/webhooks/overview)

## 2026-11-03 · Smart Mode: switch off after the next transfer

Tags: Smart Mode, API

Smart Mode can serve only the next USDT transfer from an address and then pause itself; resume it whenever you need it again. In the API, pass `stop_after_transfer: true` to Activate. [Activate](https://docs.tronrental.com/api-reference/smart-mode/activate)

## 2026-10-30 · Energy Broadcaster for TRC-20 tokens, swaps and contract calls

Tags: Broadcaster

The Energy Broadcaster now serves more than USDT: transfers of other TRC-20 tokens, swaps on SunSwap and calls to other smart contracts get energy and bandwidth, and TRX transfers get bandwidth. The cost of each call is calculated from its simulation; less common tokens, swaps and contract calls are served within your account's limits and can be switched off in the broadcaster settings. Optional revert protection can stop a call that would fail before it is sent. [Energy Broadcaster](https://tronrental.com/en/energy-broadcaster)

## 2026-10-29 · Sign-up confirmed with an email code

Tags: API

New accounts registered with an email address are confirmed with a 6-digit code sent to that address. Breaking change for scripts that sign up through the API: `POST /auth/register` now answers `requires_email_code: true` instead of returning tokens, and the account is created by `POST /auth/email-code/verify`. Existing accounts are not affected. [Authentication](https://docs.tronrental.com/authentication)

## 2026-10-29 · Bandwidth rental from 5 minutes

Tags: Bandwidth, API

Rent bandwidth for any term from 5 to 59 minutes at a discount off the hourly rate, not only for an hour or a day. The new quote endpoint returns the exact amount, and the optional `max_price_trx` refuses a purchase whose price changed after the quote. [Quote Bandwidth](https://docs.tronrental.com/api-reference/bandwidth/quote)

## 2026-10-28 · Energy and bandwidth from 1 unit

Tags: Energy, Bandwidth, API

The minimum order is now 1 unit of energy or bandwidth, below the usual market minimum: on the website, in the API, in the Telegram bot and in Auto-Refill rules. Invoices and Instant Buy for energy still start at 32,000. [Buy Energy](https://docs.tronrental.com/api-reference/energy/buy-energy)

## 2026-10-28 · Auto-Bandwidth

Tags: Auto-Bandwidth

Turn on Auto-Bandwidth for an address and its outgoing transfers get bandwidth, so the network does not burn TRX for it. It works for USDT, TRX, USDD and any TRC-20 token, waits while the address's free daily bandwidth is enough, and is billed per day plus per transfer that used our bandwidth. [Auto-Bandwidth](https://tronrental.com/en/auto-bandwidth)

## 2026-10-27 · API keys with the withdraw scope confirmed with 2FA

Tags: API, Withdrawals

Enabling the `withdraw` scope on an API key, changing the IP whitelist of such a key and regenerating it are now confirmed with your 2FA code or passkey. Keys issued earlier keep working. [API key scopes](https://docs.tronrental.com/api-reference/account/api-key-scopes)

## 2026-10-20 · Safe retries for withdrawals

Tags: Withdrawals, API

`POST /account/withdrawal` accepts an optional `Idempotency-Key` header: a repeated request with the same key returns the first withdrawal instead of creating a second one. With the header, the pause between withdrawals is 5 seconds instead of 60. [Withdrawals](https://docs.tronrental.com/api-reference/account/withdrawals)

## 2026-10-19 · Node API

Tags: Node API

Subscription access to the TRON HTTP and gRPC API at `node.tronrental.com`: plans with monthly quotas, a 7-day trial plan, auto-renewal and API keys managed in your dashboard. [Node API](https://tronrental.com/en/node-api)

## 2026-10-16 · Transfer Packages: at least 2 transfers per package

Tags: Transfer Packages, API

Breaking change: `POST /transfer-packages/buy` and `POST /transfer-packages/buy-invoice` reject `package_size: 1` with HTTP 422. A package holds 2 to 10,000 transfers; a single transfer is bought with `single_transfer: true`. [Buy a package](https://docs.tronrental.com/api-reference/transfer-packages/buy)

## 2026-10-16 · Transfer Packages webhooks

Tags: Transfer Packages, API

The package owner's webhook now receives 4 events: `package.transfer` for each transfer with the remaining balance, `package.completed`, `package.activated` and `package.expired`. The Telegram notification for the final transfer of a package now arrives as well. [Webhooks](https://docs.tronrental.com/api-reference/webhooks/overview)

## 2026-10-13 · Auto-Refill for energy and bandwidth

Tags: Auto-Refill, Energy, Bandwidth, API

Set a threshold for an address: when its available energy or bandwidth falls below it, we top it up from your balance automatically. Rules are managed in the dashboard, in the Telegram bot and through the API, and every refill appears in your orders. [Auto-Refill](https://tronrental.com/en/auto-refill)

## 2026-09-24 · Fee savings analyzer

Tags: Energy

The free fee savings analyzer shows what any TRON address spent on transfers over 7 days, 30 days, a year or all time and what renting energy would have cost instead, with a shareable report link. No sign-up and no wallet connection needed. [Fee savings analyzer](https://tronrental.com/en/fee-savings-analyzer)

## 2026-09-21 · Cancel a withdrawal within 20 seconds

Tags: Withdrawals, API

After you confirm a withdrawal in the dashboard, you have 20 seconds to cancel it, and the full amount including the fee returns to your balance. Withdrawals in the API show the statuses `scheduled`, `processing` and `cancelled`. [Withdrawals](https://docs.tronrental.com/api-reference/account/withdrawals)

## 2026-09-14 · Energy price quote

Tags: Energy, API

`GET /energy/quote` returns the exact total for a volume: the rental plus the fixed fee, in TRX and USD. With an API key it uses your personal price; without a key, the market price. [Quote Energy](https://docs.tronrental.com/api-reference/energy/quote)

## 2026-09-11 · Webhooks: set up in the dashboard, signed deliveries

Tags: API

Your webhook URL is now one per account and is set in the dashboard, where you also find the signing secret. Each delivery carries an `X-Webhook-Signature` header and a `timestamp` field and is made in up to 3 attempts. Breaking change: `POST /webhooks/configure` called with an API key returns HTTP 403 `FORBIDDEN_SESSION_TYPE`. [Configure webhooks](https://docs.tronrental.com/api-reference/webhooks/configure)

Since 2026-12-09: an event that did not get a `2xx` is retried for up to about 8 hours.

## 2026-09-10 · Energy Broadcaster

Tags: Broadcaster

Paste your broadcaster URL into TronLink, TokenPocket or your own code once, and your USDT transfers get energy and bandwidth automatically, paid from your TronRental balance instead of burning TRX. You decide whether a transfer is blocked or sent as usual when the balance runs out. [Energy Broadcaster](https://tronrental.com/en/energy-broadcaster)

## 2026-09-03 · API key request log

Tags: API

Open an API key in the dashboard to see its requests from the last 7 days: method, path, status, latency and IP. The key list also shows how many requests each key made in 7 days and when it was last used. [Authentication](https://docs.tronrental.com/authentication)

## 2026-08-13 · Balance history

Tags: API, Payments

Every change of your balance (orders, refunds, deposits, withdrawals, staking rewards) is listed in the All history tab of your orders and in `GET /account/history`. An order also shows the cost of activating the recipient address when it had to be activated. [Balance history](https://docs.tronrental.com/api-reference/account/history)

## 2026-08-06 · Activating an already active address

Tags: API

Activating an address that is already active on-chain no longer fails: the API answers HTTP 200 with `status: "already_activated"`, and nothing is charged. [Activate address](https://docs.tronrental.com/api-reference/energy/activate-address)

## 2026-08-03 · Buy bandwidth for any address without an account

Tags: Bandwidth, Payments

The Buy TRON Bandwidth page rents bandwidth to any address without registration: pay the invoice in TRX or USDT, or from your balance, for 1 hour or 1 day. One invoice can also combine energy and bandwidth. [Buy TRON Bandwidth](https://tronrental.com/en/buy-tron-bandwidth)

## 2026-08-02 · USDT withdrawals

Tags: Withdrawals, API

Withdraw your balance in USDT: you receive exactly the USDT amount you enter, and the exchange rate is locked while you confirm. In the API, pass `currency: "USDT"` to `POST /account/withdrawal`. [Withdrawals](https://docs.tronrental.com/api-reference/account/withdrawals)

Since 2026-12-29: the balance is withdrawn in TRX only; withdrawals in USDT are closed.

## 2026-08-02 · Staking from your balance

Tags: Staking

Stake TRX straight from your TronRental balance, from 1 TRX and without a wallet: choose automatic compounding or simple rewards that you claim to your balance. [Staking](https://tronrental.com/en/staking)

Since 2026-12-17: new stakes from the balance are no longer accepted; stakes made earlier keep earning rewards and can still be claimed and unstaked.

## 2026-03-14 · Webhooks

Tags: API

Set a webhook URL in the dashboard and receive order status updates for orders placed through the API.

Since 2026-11-03: for every order of the account wherever it was placed, plus activation and invoice events. [Webhooks](https://docs.tronrental.com/api-reference/webhooks/overview)

## 2026-02-27 · Transfer Packages

Tags: Transfer Packages, Bandwidth

Prepaid packages of USDT transfers: buy a package for an address, and each USDT transfer from it uses 1 transfer of the package. Optional BW Guarantee delegates bandwidth for the transfers too. [Transfer Packages](https://docs.tronrental.com/api-reference/transfer-packages/overview)

## 2026-02-27 · Bandwidth API

Tags: Bandwidth, API

Buy bandwidth for any TRON address through the API, for 1 hour or 1 day.

Since 2026-10-29: also for any term from 5 to 59 minutes. [Buy Bandwidth](https://docs.tronrental.com/api-reference/bandwidth/buy-bandwidth)

## 2026-02-27 · IP whitelist for API keys

Tags: API

Limit an API key to a list of IP addresses in the dashboard; requests from other addresses are rejected. [Authentication](https://docs.tronrental.com/authentication)

## 2026-02-23 · Withdrawal API

Tags: Withdrawals, API

Withdraw TRX from your balance to any TRON address through the API.

Since 2026-08-02: USDT as well. [Withdrawals](https://docs.tronrental.com/api-reference/account/withdrawals)

Since 2026-12-29: the balance is withdrawn in TRX only; withdrawals in USDT are closed.

## 2026-02-22 · Smart Mode

Tags: Smart Mode

Automatic energy for USDT transfers: connect an address, and every USDT transfer from it gets energy without separate orders.

Since 2026-02-27: optional BW Guarantee delegates bandwidth for the transfers too. [Smart Mode](https://docs.tronrental.com/api-reference/smart-mode/overview)

## 2026-02-20 · Invoices

Tags: Energy, API

Buy energy for any address without an account: create an invoice, pay it from any wallet, and the energy is delegated after the payment arrives. [Create invoice](https://docs.tronrental.com/api-reference/invoices/create-invoice)

## 2026-02-10 · TronRental launch

Tags: Energy, Bandwidth, Payments, API

Rent TRON energy and bandwidth for any address to cut USDT transfer fees: an account balance with deposits, real-time prices, and the same features on the website and through the API. [TronRental](https://tronrental.com/en)
