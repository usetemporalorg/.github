<div align="center">
  <img src="logo.png" alt="Temporal" width="88" />
  <h1>Temporal</h1>
  <p>Borrow USDG against your Stock Tokens at a rate and term you agree on up front, funded by the people who choose to lend it.</p>
  <p>
    <a href="https://usetemporal.org">usetemporal.org</a> &nbsp;·&nbsp;
    <a href="https://usetemporal.org/platform">Open the app</a> &nbsp;·&nbsp;
    <a href="https://docs.usetemporal.org">Documentation</a> &nbsp;·&nbsp;
    <a href="https://x.com/usetemporalorg">@usetemporalorg</a>
  </p>
</div>

## What we're building

Temporal is a lending market on Robinhood Chain. Someone holding tokenized stocks can raise USDG without selling them, and someone holding USDG can lend it at a price they set themselves.

A borrower names the amount, a term between 7 and 90 days and the highest APR they'll accept. Lenders sign offers off-chain, which costs them nothing and can be withdrawn whenever they like. When enough offers meet the request, one transaction does the rest: the collateral goes into escrow, the USDG goes to the borrower, and every lender receives a slice token recording their share and their rate.

The rate is fixed for the whole term. Each loan has its own small group of lenders, and a slice only ever carries the risk of the loan it belongs to. If a loan's health factor drops below 1.0, anyone can open a 45 minute Dutch auction on the collateral. Near maturity, the borrower can roll the loan over to a fresh set of lenders instead of repaying.

## Repositories

| Repository | Contents |
| :-- | :-- |
| [webapp](https://github.com/usetemporalorg/webapp) | The website and the app that runs at `/platform`, built with Next.js, Tailwind, Supabase and Privy |
| [contracts](https://github.com/usetemporalorg/contracts) | The protocol in Solidity: CreditHub, QuoteBook, SliceNote, the liquidation and rollover auctions, OracleGuard and RiskConfig, plus Foundry tests and deploy scripts |
| [documentation](https://github.com/usetemporalorg/documentation) | The source for [docs.usetemporal.org](https://docs.usetemporal.org), published through GitBook |

## How we work

- **Repayment can't be blocked.** No pause, parameter or key can stop a borrower repaying a loan and taking their collateral back.
- **The core contracts are fixed.** CreditHub, QuoteBook, SliceNote and both auctions have no proxy and no admin. Improvements ship as new deployments.
- **Changes are slow and public.** Risk parameters sit behind a timelock, and every change is published with the reasoning for it before it takes effect.
- **Everything is on the record.** Fills, repayments, rollovers and auctions all emit events, and the Explorer in the app links each one to its transaction on Blockscout.

## Get involved

Bug reports and pull requests are welcome in each repository. If you're unsure where something belongs, the [documentation](https://docs.usetemporal.org) is a good place to start.

If you find a security issue, please email **security@usetemporal.org** rather than opening a public issue. We reply within one business day, and responsible disclosures qualify for the bug bounty.

For anything else, write to hello@usetemporal.org or find us on X at [@usetemporalorg](https://x.com/usetemporalorg).
