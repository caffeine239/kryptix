# Crypto wallet operations

The wallet follows Peatio's separation of blockchains, currencies, treasury wallets, deposit addresses and payments. The local reference was `E:\New folder\peaRef\peatio-main`; the implementation runs in the existing .NET application.

SC (Sweeps) and GC (Gold Coins) are built in. All other available currencies come from the new registry at `/admin/crypto`. The old blockchain registry no longer supplies the currency catalog. Historical transaction currencies remain in account history.

## Supported networks

* Bitcoin-compatible full-node JSON-RPC: native assets with eight decimals. The node must provide wallet RPCs, including `getnewaddress`, `fundrawtransaction`, `signrawtransactionwithwallet` and `sendrawtransaction`. A loaded, funded node wallet is required. Configure its wallet name in each treasury entry. The scanner reads full blocks and distinguishes outputs by transaction ID and output index.
* EVM JSON-RPC: native assets with eighteen decimals, plus ERC-20 contracts with 0–18 decimals. The scanner reads direct native transfers and ERC-20 Transfer logs. Internal contract-originated native transfers are not indexed. Use a node/account manager supporting `personal_newAccount`, `personal_unlockAccount` where needed, and `eth_signTransaction`. Hosted read-only RPC providers cannot generate accounts or sign payments. Adding an EVM chain does not add a signer to such a provider.

An unsupported protocol requires another adapter. Network chain IDs and Bitcoin genesis hashes prevent accidentally switching an existing network to another chain. Currency codes, network associations, contract addresses and precision cannot be edited in place.

## Initial setup

1. In **Networks**, configure the node URL, optional RPC basic credentials, confirmations, and initial scan height. Test the connection. Enable the network after checking its chain identity and scan height. Keep RPC endpoints private and authenticated.
2. In **Currencies**, add the native coin, then any ERC-20 contracts. Contract bytecode and token decimals are checked against an enabled node. Set deposit and withdrawal minimums, the withdrawal fee, the per-user 24-hour limit, visibility and payment switches. One native asset and one entry per token contract are permitted per network.
3. In **Treasuries**, add enabled **deposit** and **hot** wallets for each asset. Bitcoin entries refer to the loaded node wallet. EVM sending entries refer to node-managed funded accounts. Passphrases are write-only. Add **fee**, **warm** and **cold** wallets as needed. Cold entries are receiving destinations and cannot sign application transfers.
4. Fund the on-chain hot wallets and native gas accounts. A ledger balance is a liability; it does not create on-chain treasury funds.
5. Optional SC redemption and GC bundle purchases require a USD price quote saved by an administrator. Quotes expire after 30 minutes. There is no hardcoded market-price fallback. Refresh quotes before offering conversions.

The background worker runs approximately every ten seconds and scans up to twenty blocks per network per pass. Check the cursor, tip, timestamp and error in the network table; **Sync Now** performs another pass. Disabled or halted networks cannot accept new payment requests.

## Deposits, withdrawals and treasury transfers

The customer wallet's **Crypto** tab generates a real node address, renders its QR code locally, and shows minimums, network and confirmation requirements. Customers cannot report a transaction hash to credit themselves. Each known output/log has a unique event key. Credits happen once after the block is canonical and sufficiently confirmed. Deposits below the configured minimum remain visible as `below_minimum`; lowering the minimum allows the worker to reconsider them.

Withdrawal requests reserve the send amount plus the configured fee under the same database user lock used by games and bonuses. They enter `requested`, then an administrator approves or rejects them in **Payments**. Rejecting an unsigned request refunds the original reserved currency once. An approved request can also be rejected until signing starts. A database row lock serializes rejection against signing.

The worker stores an encrypted signed transaction and its hash before broadcasting. An uncertain broadcast is retried using those same bytes, preventing another debit, reused EVM nonce, or a separately generated payment. Signed and broadcast requests cannot be cancelled through the refund endpoint. Confirmation updates the linked account ledger. A reverted transaction is marked `failed_on_chain`; an operator must reconcile the network fee and original debit before issuing an audited reimbursement. Reorganizations halt the network. Reconcile affected credited deposits before using **Reconcile / Resume**.

**Addresses → Collect** moves an EVM deposit account's on-chain funds into an enabled hot, warm or cold treasury. It does not alter the customer ledger. Native collections must leave gas. ERC-20 accounts must first receive native gas through **Treasuries → Transfer / Fund Gas**, using a native fee wallet. Minimum collection and receiving maximum balance apply. Bitcoin deposits already belong to their pooled node wallet; treasury transfers can send pooled funds to a cold-storage address.

SC redemption reserves SC and queues an actual blockchain payout after subtracting the SC redemption fee and the selected asset's withdrawal fee. Rejection restores SC. A GC bundle purchase atomically debits an already funded crypto balance, credits GC and the bundle SC bonus, and records its USD price as transaction metadata. It cannot credit a bundle through a simulated checkout.

## Migration and credentials

The migration expands wallet and transaction storage to decimal(36,18), enforces one wallet per account/currency, merges duplicate wallet rows, and moves VGC/VSC balances into the GC/SC wallets' vault fields. No vault currency remains in the active catalog. Pre-migration cryptocurrency balances are preserved in `Wallet.LegacyBalance`, separate from spendable balances; an administrator can reconcile and release them from **Legacy** after configuring and funding the asset. Historical wallet address/key metadata is retained, but new deposits exclusively use node-generated `CryptoPaymentAddress` records.

Node credentials, account passphrases and signed transactions use ASP.NET Data Protection. Persistent keys are in `.local-runtime/crypto-keys`, protected with Windows DPAPI when running on Windows. Back up the database and key directory together, using the same Windows identity for DPAPI recovery. No secret fields are returned by the admin API. An application restart must keep that key directory.

Migration tools read `ConnectionStrings__DefaultConnection` from the environment. The financial migration's rollback deliberately requires restoring a verified database backup together with the previous build. The local pre-migration backup is `.local-runtime/pre-crypto-wallet.sql`; it contains private account data and must remain private.

## Verification

`Kryptix.WalletTests` is an executable integration suite using disposable rows in the configured MySQL database and in-memory JSON-RPC fixtures. It exercises actual service/database transactions, confirmation crediting, duplicate block scans, concurrency, encryption, broadcast recovery, SC refunds, exact EVM units, ERC-20 logs and signing, expired quotes, and reorganization halts. It does not send live cryptocurrency.

```powershell
$env:ConnectionStrings__DefaultConnection = '<test database connection>'
dotnet run --project Kryptix.WalletTests
```

Live transfers require your own funded nodes and signing accounts. No network, contract, payment address, or credential is seeded as if it were ready for deposits.
