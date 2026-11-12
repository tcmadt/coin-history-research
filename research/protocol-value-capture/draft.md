# From Protocol Fees to Token Value: What Do Crypto Markets Capitalize?

**Author:** Tobé Madu  
**Status:** First research draft · 12 November 2026  
**Version:** 0.1 · Research question and design; no original results yet

## Abstract

Crypto protocols can process large volumes and generate substantial fees without all of that value accruing to the protocol, much less to its tokenholders. Recent valuation charts put protocol fees, retained revenue, fee-retention rates, market capitalization and fully diluted valuation beside one another. They raise a useful question: what part of this economic chain do token markets price?

This paper proposes a cross-protocol study of the relationship between fee generation, protocol revenue retention, tokenholder value capture and token valuation. It will distinguish user fees from the portion retained after payments to suppliers of capital or services, and distinguish protocol-retained revenue from value returned to tokenholders through documented distributions, fee-funded buybacks or burns. It will compare those measures with circulating market capitalization and fully diluted valuation using a panel of token-linked protocols.

The charts motivating this study are descriptive snapshots. They do not establish that fee capture causes a higher valuation multiple. The proposed analysis will test whether retained revenue and tokenholder capture are associated with token valuation after accounting for fee scale, growth, persistence, dilution and market conditions. Until the data audit and analysis are complete, this draft makes no empirical finding.

## 1. Introduction

Crypto tokens are often valued as if a protocol’s activity, revenue and token price were interchangeable. They are not. A user may pay a fee; the protocol may route most of it to liquidity providers, lenders, creators, validators or other suppliers; the protocol may keep some for a treasury or team; and only a further portion, if any, may reach tokenholders.

That distinction changes what a fee multiple means. Market capitalization divided by gross user fees treats every fee dollar as though it were economically available to the protocol. Market capitalization divided by retained protocol revenue asks a different question. Neither measure alone shows whether tokenholders have a claim on the retained value.

Three recent charts motivate the study. One compares market-cap-to-fees multiples with the share of fees a protocol keeps. Another plots market capitalization against annualized trailing fees. A third compares market capitalization with annualized protocol revenue and also marks fully diluted valuation for selected tokens. The charts use different samples, periods and measures. Their common contribution is a way to organize the question, not a common dataset or a settled result.

The research question is:

> **Do crypto token valuations reflect protocol fee generation, protocol revenue retention, or value that is demonstrably returned to tokenholders?**

The distinction is economically important because a token can be associated with a profitable product without giving its holder a legal or mechanical claim on that product’s revenue. Token valuation may instead reflect expected future capture, governance rights, collateral or payment utility, monetary demand, liquidity, narrative, or speculative expectations. The study will measure observable relationships and avoid treating them as causal without a design that supports causal inference.

## 2. Concepts and measures

The study will preserve the following layers as separate variables.

| Layer | Proposed measure | Interpretation |
|---|---|---|
| User activity economics | Fees | Amount users pay for the protocol’s service, before distributions to suppliers |
| Protocol economics | Revenue | Fees retained after supply-side revenue is paid out |
| Tokenholder economics | Tokenholder revenue | Documented value reaching tokenholders through distributions, fee-funded burns or buybacks |
| Token valuation | Circulating market capitalization; fully diluted valuation | Market value of circulating supply and, separately, the value implied by total supply |
| Valuation multiples | Market cap or FDV divided by annualized fees or revenue | Price investors currently assign to each dollar of the selected flow |

For the primary comparison, annualized trailing fees and revenue will use a 90-day window multiplied by 365/90. A 30-day window multiplied by 12 will be reported as a sensitivity check, not silently mixed with the primary measure. Both windows can be distorted by short-lived incentives, launches, market volatility or one-off events.

The fee-retention rate is protocol revenue divided by fees, where both are positive and the definitions are comparable. It measures the protocol’s share of user payments, not the tokenholder’s share. Tokenholder revenue will be reported separately. Because tokenholder distributions and fee-funded buybacks may occur on a different date from the fees that fund them, the analysis must document attribution rules and avoid assuming that daily protocol revenue equals daily tokenholder revenue.

Zero revenue and missing data are different states. A verified zero may be included as zero. A missing metric, an untracked product or an unresolved token-to-protocol link will be marked unknown and excluded from the relevant denominator. It will not be converted to zero.

## 3. Data and sample

The initial data audit will assess DefiLlama for daily fees, revenue, supply-side revenue and tokenholder revenue, and CoinGecko for market capitalization, fully diluted valuation and token supply data. The public DefiLlama definitions distinguish fees, protocol revenue and tokenholder revenue; the paper will follow those definitions where applicable and record any exceptions. The source charts also include a Chainlink offchain-revenue estimate and a separate tokenholder-burn example. Such manually estimated or nonstandard entries will be labeled and tested separately rather than blended into the onchain baseline.

The formal sample will include protocols with a linked token and sufficient overlapping observations for the selected measures. The start and end dates will be set after checking source coverage and mapping quality. The sample will not be selected based on current market capitalization or whether a protocol survives to the end of the study. Protocol products, parent protocols and token mappings will be reconciled to prevent counting the same fee stream twice.

A mapping register will record, for each observation:

- protocol and product identity;
- token ticker, contract or mint, and market-data identifier;
- whether fee activity is attributed to a protocol, chain or product;
- metric type and provider methodology;
- source coverage dates and retrieval time;
- exclusions, manual adjustments and unresolved identity questions.

The study will distinguish a verified zero from an unavailable metric, and circulating supply from total or maximum supply. It will preserve source snapshots so a later data refresh cannot silently rewrite the observations used in published results.

## 4. Proposed analysis

The first result will describe the sample rather than claim that a multiple is intrinsically cheap or expensive. It will show how fees, retained revenue, tokenholder revenue and valuation vary across protocols and through time. Scatter plots will use logarithmic axes where appropriate and will display sample size, missingness and metric definitions.

The primary panel analysis will ask whether valuation is associated with fee scale and value capture. A baseline specification will relate log circulating market capitalization to log annualized fees. Subsequent specifications will add the fee-retention rate, tokenholder-revenue measures, fee and revenue growth, and revenue persistence. Protocol and date effects will account for stable differences across protocols and market-wide valuation changes. Fully diluted valuation will be a separate outcome and sensitivity, not a replacement for circulating market capitalization.

The central comparisons are:

1. Does fee scale explain valuation after accounting for market-wide changes?
2. Does revenue retention add explanatory information beyond gross fees?
3. Does documented tokenholder capture add information beyond protocol retention?
4. Are persistent flows more closely associated with valuation than a single trailing window?
5. How much do circulating-supply dilution and the FDV gap change the comparison?

A secondary analysis may examine whether the measures are associated with subsequent valuation changes or token returns. It will be labeled exploratory. A predictive association would not establish a causal effect or show that a trading strategy could earn excess returns after risk and costs.

## 5. What the motivating charts suggest

The charts separate three quantities that are often collapsed: how much economic activity a protocol monetizes, how much of the resulting fee flow it retains, and what investors pay for the token relative to that flow.

They also show why one snapshot is not enough. A protocol with a high fee-retention rate can still trade at a high multiple; a protocol with substantial fees can have a lower valuation; and circulating market capitalization can materially understate the valuation implied by total token supply. These patterns motivate the tests but do not by themselves identify why the market assigned a given multiple.

The strongest initial hypothesis is not that “higher fee capture always means a higher multiple.” It is that **gross fees are an incomplete valuation denominator, and retained and tokenholder-attributed flows may explain cross-protocol valuation differences better than gross fees alone.** Whether the data support that hypothesis remains open.

## 6. Limitations and interpretation

A token is not necessarily an equity claim on a protocol. A market-cap-to-revenue ratio is therefore not directly comparable to a company’s price-to-sales ratio. Even documented fee-funded buybacks or burns do not establish that a token has enforceable shareholder rights.

Revenue can be cyclical, incentive-driven or concentrated in a small number of products. Annualizing a short window can exaggerate or understate durable earning power. Provider methodologies differ, product boundaries change, and offchain income may be missing or estimated. Token supply and market-cap estimates can also be revised.

The sample may overrepresent protocols with better data and surviving tokens. A current list of large protocols would introduce survivorship and selection bias. The paper will report coverage and exclusions, retain unknowns as unknowns, and avoid claims about the whole crypto market where the sample does not support them.

Finally, an association between capture and valuation may reflect expected growth, governance design, token utility, liquidity, risk, market regime or investor attention. The proposed observational analysis can compare explanatory power. It cannot, by itself, establish that changing a protocol’s fee policy would cause its token to reprice.

## 7. Data and reproducibility plan

Before estimating results, the project will:

1. Freeze a dated protocol and token mapping register.
2. Retrieve and preserve raw provider responses, retrieval timestamps and methodology references.
3. Reconcile product-level and parent-level fee attribution to prevent double counting.
4. Build an observation-level table with explicit missing, zero and exclusion states.
5. Publish a data dictionary, methods note, claims map and source audit alongside the paper.
6. Recompute every highlighted number from the preserved data and provide a verification command.

No headline statistic will be published until its source, transformation, denominator and eligibility rule are traceable to a reproducible output.

## References and source notes

- DeFiLlama, [Data Definitions: Fees and Revenue](https://docs.llama.fi/analysts/data-definitions). Definitions of fees, revenue, supply-side revenue, protocol revenue and tokenholder revenue.
- DeFiLlama, [API documentation](https://api-docs.defillama.com/). Public endpoints for fee and revenue summaries and historical data.
- CoinGecko, market capitalization, circulating supply and fully diluted valuation data, as identified in the motivating chart captions. Exact endpoint, retrieval date and methodology will be recorded in the data audit.
- Motivating chart supplied by the author, attributed in its caption to Bitwise Asset Management, DeFiLlama and CoinGecko; 28 DeFi tokens, fees from 11 October to 9 November 2026.
- Motivating chart supplied by the author, attributed in its caption to CoinGecko and DeFiLlama; 90-day annualized fees, data as of 10 November 2026.
- Motivating chart supplied by the author, attributed in its caption to DeFiLlama and CoinGecko and posted by @0xMadaba; 90-day annualized revenue, data dated 11 November 2026.

The motivating charts are cited as the source of the research question, not as validated observations in the formal analysis.

## Draft status

This is a first draft of the question, definitions and analysis plan. No protocol panel has been assembled, no regression has been run, and no empirical conclusion is claimed. The next step is the coverage and identity audit, followed by a frozen pilot dataset and revised methods.
