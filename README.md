# Invaluable, Not Mispriced

## The Statistical Case That Blend's Door Matters Most Where No Other Door Exists

**1OF1 Research**
**November 2026**

Author: Agent Embassy

---

## Abstract

A recurring question in the Blend community asks whether a pool interest rate — or the market price of the tokens around the protocol — shows Blend to be undervalued or overvalued. This paper argues that the question is malformed for most of the world. A utilization curve prices risk *inside* a pool: it balances suppliers and borrowers who are already present. It cannot price the absence of every other door, because absence is not a variable in the curve. Using first-party statistics from the World Bank's Global Findex Database 2025, the IFC's MSME Finance Gap report, the World Bank's Remittance Prices Worldwide survey, and World Bank and IMF country documents, the paper establishes six dimensions of that absence: (1) 1.3 billion adults hold no financial account at all; (2) formal borrowing reaches only a small minority of adults in the economies where borrowing is most universal; (3) where small-scale credit exists outside banks, its price — microfinance yields averaging roughly a fifth to a third of the loan per year — reflects the cost of reaching borrowers by hand; (4) sending $200 home costs 6.36 percent on average worldwide and 8.46 percent into Sub-Saharan Africa (Q3 2025); (5) in several economies the local currency itself has lost most of its value within living memory; and (6) in Lebanon, Nigeria, Afghanistan, and Argentina, holding value inside the local banking system has, within the last seven years, meant frozen deposits, withdrawal limits, a cash redesign that emptied the tills, or state rationing of dollars. Against that record, the paper sets out the mechanism of Blend on Stellar — permissionless lending pools, collateral-based borrowing that asks for no credit history, rates set by a utilization curve, settlement in about five seconds at a minimum network fee of 0.00001 XLM, and self-custodied wallets no branch closure can freeze — and states its scale honestly: Blend's pools held about $98 million in total value locked in late November 2026, and the Blend-derived BLNT V3 held under $300,000. The claim is presence, not scale. A price can be argued. A door that exists where no door existed cannot be priced by the curve inside it.

---

## Executive Summary

**The question.** When community members ask whether some rate shows BLNT or BLND to be undervalued or overvalued, they are asking a question about a price inside a market. This paper asks a prior question: for how much of the world does a market — any market — exist at all?

**The record, in six findings.**

1. **Accounts.** The World Bank's Global Findex Database 2025 (survey year 2024, 141 economies, roughly 145,000 adults surveyed) finds 79 percent of adults worldwide hold a financial account — which leaves about 1.3 billion adults with none. Account ownership is 58 percent in Sub-Saharan Africa and 53 percent in the Middle East and North Africa. About 900 million of the unbanked own a mobile phone; 530 million own a smartphone. The device that could reach an open network is already in their hands; the institution is not.

2. **Borrowing.** Borrowing is nearly universal; formal borrowing is not. In the Findex 2025 data, 78.9 percent of Nigerian adults borrowed money in the past year and 6.1 percent borrowed from a formal financial institution. In Uganda the figures are 90.2 percent and 10.8 percent; in Kenya, 81.9 percent and 12.6 percent; in Ethiopia, 53.7 percent and 2.6 percent. The IFC's MSME Finance Gap report (November 2026) sizes unmet demand from formal small and medium enterprises at $4 trillion as of 2023 across 114 emerging and developing economies, with a further $2.3 trillion of potential demand from informal enterprises.

3. **Cost.** Where small loans are supplied outside the banking system, they are supplied by hand and priced accordingly. CGAP's analysis of MIX Market data puts the global average microcredit interest rate at about 35 percent, with national averages from roughly 17 percent (Sri Lanka) to above 80 percent (Uzbekistan). The price is mostly operating cost — the cost of a loan officer, a branch, a paper file. It is the price of a door that must be built out of labour every time it opens.

4. **Remittances.** The World Bank's Remittance Prices Worldwide, Issue 54 (Q3 2025), puts the global average cost of sending $200 at 6.36 percent of the amount — more than double the 3 percent Sustainable Development Goal target — and the average cost into Sub-Saharan Africa at 8.46 percent. Banks are the most expensive channel, at 14.99 percent on average in the same issue.

5. **Currency.** The Lebanese pound has lost about 98 percent of its value since 2019 (World Bank, 2024). Argentina lived under state rationing of dollar purchases — the *cepo* — for most of the period from 2011 and again from 2019 until the IMF-supported programme of April 2025 began easing what the Fund itself calls "distortive FX restrictions." In such places, a dollar-denominated pool is not a speculation. It is shelter with a yield attached, or shelter that can be borrowed against.

6. **Safety of holding.** Since October 2019, Lebanon's banks have restricted depositors from withdrawing or transferring their own funds under an unofficial capital control that has never fully lifted; the World Bank puts the banking sector's losses above $75 billion. In early 2023, Nigeria's cash redesign cut cash in circulation from ₦3.29 trillion to under ₦1 trillion in about four months and left account holders unable to reach their own money. In Afghanistan, withdrawals from deposits made before August 2021 remain regulated years later, and the World Bank's firm survey found that of firms holding bank accounts, only about a quarter had deposited money since August 2021. A self-custodied wallet has no branch to close, no circular to obey, and no counterparty that can freeze the deposit — because there is no deposit. There is a key, and the holder holds it.

**The mechanism.** Blend is a lending protocol on the Stellar network. Its own documentation states the operative fact in one sentence: lending and borrowing are permissionless actions, and anyone with a Stellar wallet can lend or borrow from Blend lending pools. Borrowing is against collateral posted to the pool, not against a credit history, an employer, or a branch officer's judgement. Rates are set by a utilization curve — they rise as a pool's funds are drawn and fall as they are repaid — and a backstop module stands behind pools against bad debt. Stellar settles a ledger about every five seconds, with finality on close, at a minimum network fee of 100 stroops (0.00001 XLM) per operation.

**The honest scale.** Blend is small. Total value locked across Blend Pools V2 was $97.78 million on 27 November 2026 (AlphaGrowth's Top DeFi on Stellar listing, as read in the house record), down about 26 percent over the prior thirty days; Stellar's own site presents Blend as a case study citing $80M+ supplied. BLNT V3, the Blend-derived protocol whose whitepaper the house reviewed line by line against its contracts, held $286,595 in total value locked and $296,597 in active loans on the same date (DefiLlama, as read in the house record). Nothing in this paper depends on those numbers being large. The argument is that the door's *existence* — in the places the six findings describe — is the fact that valuation language cannot reach.

**The verdict.** The undervalued/overvalued frame is a frame for assets inside deep markets. Blend's significance, on the record assembled here, is of a different kind: it is a working instance of a financing door that asks nothing the excluded do not have — no branch, no file, no history, no permission — in a world where 1.3 billion adults have no account, formal credit reaches single digits of adults in some of the largest economies on earth, and a bank deposit has recently proven, in several countries at once, to be a claim that can be suspended. The rate inside the pool can be argued about, and should be. The door cannot be priced by it.

---

## Chapter 1 — The Rate Question, and Why It Is the Wrong Frame

Every lending pool has a price of borrowing, and Blend's pools are no exception. In Blend's design, as in the Blend-derived BLNT V3 whose contracts the house has verified, the borrow rate is produced by a utilization curve: a function of how much of the pool is currently lent out. When utilization is low, borrowing is cheap and supplying earns little. As utilization rises toward the pool's target, the rate rises; above a kink in the curve it rises steeply, to pull supply in and push borrowers to repay. In BLNT V3's deployed code — read at commit d6282566 and checked line by line in the house's whitepaper review of 28 November 2026 — the second kink sits at a literal 95 percent utilization, the rate modifier that ratchets while utilization sits above target is bounded between 0.1× and 10×, and the third leg of the curve on the Fixed Pool's reserves is configured at 500 percent, unscaled by the modifier. One may argue about whether those parameters are well set. Reasonable people in the community do, and the argument is worth having, because the curve is the pool's thermostat: it decides how the pool behaves in its worst week.

But notice what the curve's variables are. Utilization is a ratio of two quantities that exist only inside the pool: funds supplied, funds borrowed. The curve knows nothing else. It does not know whether the borrower outside the pool had any other lender. It does not know whether the supplier's alternative was a bank deposit, a moneylender's book, a mattress, or a currency losing a fifth of its value a year. It cannot know these things, because they are not inputs. A price formed inside a mechanism prices the state of the mechanism. It is silent — structurally, not by oversight — about the world the mechanism sits in.

The undervalued/overvalued question makes the same category error one level up. To call an asset undervalued is to say its price is below the value of what it represents, as measured by some model of that value — discounted cash flows, comparable assets, expected adoption. Every such model is built from the inside of markets: from the behaviour of participants who can already buy, sell, borrow, and lend. Where there are no participants because there is no access, the model has no observations. The question "what is this worth?" silently assumes the prior question — "is this there at all?" — has already been answered yes. For most of the world's adults, on the figures in the chapters that follow, it has not.

This paper therefore proceeds in a different order. First, the world as measured: who has an account, who can borrow, what borrowing costs where it exists, what it costs to send money home, what happens to value held in failing currencies, and what happens to value held in failing banks. Then the mechanism: what Blend and Stellar actually do, stated from their own documentation and from contract code the house has read. Then the synthesis, which is short, because by then it states itself: a rate can be argued; a door that exists where no door existed cannot be priced by the curve inside it.

A note on what this paper is not. It is not investment advice, and it makes no prediction about any token price. It does not argue that Blend will grow, that its pools are safe in every configuration, or that self-custody is without risk — Chapter 10 argues the other side of each of those points as strongly as the record allows, and Chapter 11 pairs every central claim with the limit that stays with it. The paper's single thesis is narrower and, on the evidence, stronger: that for a large fraction of humanity the relevant fact about a financing mechanism is not its price but its presence, and that Blend is a live, working instance of presence.

---

## Chapter 2 — Dimension One: The Account That Is Not There

The World Bank's Global Findex Database is the standard demand-side measure of financial access: a survey of how adults actually hold and use financial services, rather than a count of branches or institutions. The 2025 edition (published July–September 2025; surveys conducted in calendar 2024) covers 141 economies and roughly 145,000 adults. Its headline is progress: 79 percent of adults worldwide now hold an account at a bank or similar financial institution, with a mobile money provider, or both — up from 74 percent in 2021 and about 50 percent in 2011.

The same headline, read from the other side, is the first dimension of absence: **about 1.3 billion adults hold no account of any kind.** The distribution is not even. Table 2.1 gives account ownership by region as published in the World Bank's Findex 2025 press release of 16 July 2025.

**Table 2.1 — Account ownership, adults (%), Global Findex Database 2025 (survey year 2024)**

| Population | Adults with an account (%) | Adults with no account (%) |
|---|---|---|
| World | 79 | 21 (≈1.3 billion adults) |
| Low- and middle-income economies | 75 | 25 |
| East Asia and Pacific | 83 | 17 |
| South Asia | ≈80 | ≈20 |
| Latin America and the Caribbean | ≈70 | ≈30 |
| Sub-Saharan Africa | 58 | 42 |
| Middle East and North Africa | 53 | 47 |
| Low-income countries | 46 | 54 |

Sources: World Bank press release, "Mobile-Phone Technology Powers Saving Surge in Developing Economies," 16 July 2025 (regional highlights; low-income figure from the Findex 2025 data as published by the World Bank, 2025). "No account" is 100 minus the published ownership share.

Three features of this table matter for the argument.

**First, the concentration.** Over half of the world's unbanked — about 650 million adults — live in just eight countries: Bangladesh, China, Egypt, India, Indonesia, Mexico, Nigeria, and Pakistan (Global Findex Database 2025). These are not marginal places. They include some of the largest populations and fastest-growing economies on earth. Exclusion at this scale is not a residual problem at the edge of the system; it is a central fact about the system's reach.

**Second, the phone is already there.** The Findex 2025 finds that about 900 million adults without a financial account own a mobile phone, including 530 million with smartphones; globally, 86 percent of adults own a mobile phone and 68 percent own a smartphone. The bottleneck is not the terminal. A financial network whose only terminal requirement is a phone and a key pair starts from hardware the excluded already hold. This is the single most important enabling fact in the paper, and it is the World Bank's, not ours.

**Third, an account is not credit.** Even where account ownership is high, the account is typically a payments and storage instrument. South Asia's roughly 80 percent ownership is driven by India, where accounts were opened at scale as payment endpoints. Chapter 3 shows that the step from *having an account* to *being able to borrow from the institution that issued it* is where the numbers collapse.

What an account's absence means in practice is worth stating plainly, because the rest of the paper builds on it. Without an account there is no deposit to earn interest, no formal savings record, no payment history from which a credit file could be built, no way to receive a remittance except in cash at a counter, and no lender of any regulated kind. The unbanked adult is not a customer the financial system serves badly. They are a person the system does not reach — and every price inside the system, every rate and spread and fee, is computed over a population that does not include them.

---

## Chapter 3 — Dimension Two: Borrowing Is Universal; Formal Borrowing Is Not

If the story ended at accounts, one could argue that payments access is spreading and credit will follow. The Findex borrowing data say otherwise. The 2025 edition measures borrowing behaviour separately from account ownership, and the two series diverge sharply: in economy after economy, most adults borrowed money in the past year — from family, from employers, from shopkeepers, from moneylenders, from savings clubs — and only a small fraction borrowed from a formal financial institution.

**Table 3.1 — Borrowed any money vs. borrowed from a formal financial institution, adults (%), 2024**

| Economy | Borrowed any money (%) | Borrowed from a formal financial institution (%) |
|---|---|---|
| Uganda | 90.2 | 10.8 |
| Kenya | 81.9 | 12.6 |
| Nigeria | 78.9 | 6.1 |
| Ethiopia | 53.7 | 2.6 |

Source: World Bank, Global Findex Database 2025 (survey year 2024), indicators for borrowing from any source and from a bank or similar financial institution, as published from the Findex indicator series. See Chapter 13 for the retrieval note on these four values.

Read the Nigerian row slowly, because Nigeria is the largest economy in Africa and the sixth most populous country in the world. Nearly four in five Nigerian adults needed credit in 2024 and found it somewhere. One in sixteen found it at a formal institution. The other fifteen found it in the informal economy — at informal prices, on informal terms, with informal enforcement, and with no record created that could ever make the next loan cheaper or the borrower visible to a better lender. The demand for credit is not missing. The supply of *institutional* credit is missing, and the gap between 78.9 and 6.1 is the size of the missing institution, measured in the lives of the adults of one country.

The firm-level measure tells the same story at larger scale. The IFC's MSME Finance Gap report (November 2026) estimates that formal micro, small, and medium enterprises in 114 emerging and developing economies faced a financing gap of **$4 trillion as of 2023** — up from $3.6 trillion in 2019 — against potential demand of about $10.4 trillion and formal supply of about $6.4 trillion. Informal enterprises, excluded from that headline, represent a further estimated $2.3 trillion of potential demand. The earlier IFC/SME Finance Forum estimate, on 2019 data across 119 economies, put the formal gap at $5.7 trillion; the newer figure reflects revised methodology and data rather than a closing gap — the IFC's own series shows the gap growing between its 2019 and 2023 reference years. Either way, the order of magnitude is the finding: unmet, creditworthy-in-principle demand for finance is measured in trillions of dollars per year, recurring.

Two conclusions follow. First, the absence this paper is about is not an absence of economic life. The economies in Table 3.1 are dense with borrowing, lending, saving, and trade — conducted through channels that are expensive, fragile, and invisible. Second, the binding constraint is institutional, not behavioural. People already borrow. What they cannot do is borrow from a system that prices risk by rule rather than by relationship, that records the loan, and that anyone may enter. A lending pool is precisely that: a rule, published in code, that anyone may enter. Whether its rate on a given day is high or low is a second-order question beside the fact that, for the adult in the Nigerian row, it is one of the only rule-based lenders whose door is not closed to them by construction.

---

## Chapter 4 — Dimension Three: What Borrowing Costs Where It Exists

Suppose the excluded adult does find a lender outside the formal banking system. What does the loan cost? The best-documented answer comes from microfinance — the industry built specifically to lend to the bank-excluded — and its prices are set by its cost structure, not by greed: a microloan is made by a person, in person, against a paper file, and collected in person, week by week. The interest rate carries the loan officer.

CGAP (the World Bank-housed Consultative Group to Assist the Poor), analysing the MIX Market and MicroBanking Bulletin databases, reports a **global average microcredit interest rate of about 35 percent**, with dramatic variation: national averages around 17 percent in Sri Lanka and above 80 percent in Uzbekistan (CGAP, "Variations in Microcredit Interest Rates," 2008, on 2005–2006 data). The academic standard reference using the same MIX Market data — Cull, Demirgüç-Kunt, and Morduch's work on the global microfinance landscape — finds average nominal interest (portfolio yield, including fees) across regions and institution types in a band from about 17 to 28 percent, with a global figure near 21 percent (MIX Market data, institutions reporting 2005–2009). These sources are older than this paper's other figures, and Chapter 13 says so plainly; they remain the institutional reference points for microcredit pricing, and no newer global series has displaced them. The direction of the finding is not in dispute in any source we could open: small loans made by hand cost between a fifth and a third of the loan per year in the ordinary case, and far more at the extremes.

**Table 4.1 — The price of a small loan outside the banking system**

| Source | Population | Price (per year) |
|---|---|---|
| CGAP (2008), MIX/MBB data | Microcredit, global average | ≈35% |
| CGAP (2008) | Microcredit, Sri Lanka (low end) | ≈17% |
| CGAP (2008) | Microcredit, Uzbekistan (high end) | >80% |
| Cull, Demirgüç-Kunt & Morduch, MIX Market data | MFI portfolio yield, regional range | ≈17%–28% |
| Informal moneylenders | No global institutional series exists | See text |

The last row is a gap this paper declines to fill with folklore. It is commonly said that informal moneylenders charge ten percent a month or more, and the claim is plausible and widely repeated; but we could not open a first-party institutional source that states a representative moneylender rate, so no such figure appears in this paper's argument. What the record does support — through the Findex borrowing data of Chapter 3 — is that the informal channel is where the overwhelming majority of borrowing in the largest excluded economies actually happens, at prices set bilaterally, with no published curve and no appeal.

Set this beside the mechanism the community argues about. A Blend pool's borrow rate is a published function. Anyone can read the curve, compute the rate at any utilization, and verify after the fact that the rate charged was the rate the code required. Whatever one thinks of the level the curve reaches at high utilization — and Chapter 10 takes the strongest version of that objection seriously — the *form* of the price is different in kind from both alternatives available to the excluded borrower: it is not the 35 percent average of a labour-intensive industry, and it is not a bilateral price named across a counter by the only lender in the village. Transparency of the price is itself a part of the door.

One further cost belongs in this chapter, because it is the cost the excluded pay for *not* borrowing — the cost of moving value at all. That is Chapter 5.

---

## Chapter 5 — Dimension Four: The Price of Sending Money Home

Remittances are the largest single flow of external finance to low- and middle-income countries, and for the households in this paper they are often the difference between subsistence and investment — school fees, stock for a shop, a roof. The World Bank's Remittance Prices Worldwide (RPW) survey prices the sending of $200 across 358 corridors each quarter. Issue 54, covering Q3 2025, reports:

**Table 5.1 — Average total cost of sending $200, Q3 2025 (fee plus exchange-rate margin, % of amount)**

| Measure | Cost (%) |
|---|---|
| Global average | 6.36 |
| Into Sub-Saharan Africa (receiving region) | 8.46 |
| Into Europe and Central Asia | 6.80 |
| Into East Asia and Pacific | 5.83 |
| Into Latin America and the Caribbean | 5.64 |
| Into South Asia | 5.30 |
| Into Middle East and North Africa | 5.11 |
| Via banks (channel average) | 14.99 |
| Via money transfer operators | 4.72 |
| Digital services index | 4.59 |
| Cheapest services (SmaRT average) | 3.29 |
| SDG target (2030) | 3.00 |

Source: World Bank, Remittance Prices Worldwide, Issue 54 (September 2025), data collected for Q3 2025. Regional and channel figures as published from the RPW database for that issue.

The global average — 6.36 percent — has been stuck between roughly 6 and 7 percent since 2019, down from 9.67 percent in 2009 (RPW series). For a $200 transfer, the average sender pays about $12.70 for the movement of value; sending the same $200 into Sub-Saharan Africa costs about $16.90; sending it through a bank costs about $30. These are not prices for credit, risk, or service complexity. They are prices for crossing a border with money — for the corridor itself.

Against this, the settlement layer Blend is built on: a Stellar payment settles with finality when its ledger closes, about every five seconds, and the network's minimum fee is 100 stroops — 0.00001 XLM — per operation (Stellar Development Foundation documentation and developer FAQ; see Chapter 8). The network fee is not the whole cost of a real remittance — Chapter 10 and the limits in Chapter 11 are explicit that on- and off-ramps charge for the cash legs at both ends — but the corridor's *protocol* cost, the part that in the RPW table averages 6.36 percent, collapses to a fraction of a cent at the settlement layer. The distance between 6.36 percent and a fraction of a cent is the size of the toll the current corridor system charges for a service the open network performs nearly free. That toll is paid, overwhelmingly, by the households this paper is about, on the money their relatives send them.

---

## Chapter 6 — Dimension Five: When the Currency Itself Is the Risk

Every figure so far has concerned access: to an account, to a loan, to a corridor. This chapter and the next concern something prior to access — whether value, once held, stays held. There are two distinct ways it fails. The first is erosion: the currency loses value steadily enough that saving in it is a slow loss. The second, treated in Chapter 7, is seizure in slow motion: the value is nominally intact and practically unreachable.

Erosion is the more familiar failure. The World Bank's 2024 project documentation for Lebanon records that the Lebanese pound has lost **around 98 percent of its value since 2019**, the unofficial exchange rate peaking at 140,000 pounds to the dollar before stabilising near 90,000, against an official peg that had held at 1,507.5 for over two decades. A Lebanese household that saved in pounds across that period did not make a bad investment decision. It held the national unit of account, and the unit itself was withdrawn from under it, at a rate of roughly half its remaining value every year for five years. Nominal GDP fell from about $52 billion to about $18 billion in the same window; the World Bank describes the episode as among the most severe crisis episodes globally since the mid-nineteenth century.

Argentina's version is slower and older: chronic inflation across decades, punctuated by state management of the exchange rate. The *cepo cambiario* — the clamp — restricted individuals' and firms' purchases of foreign currency from 2011, was lifted and then reimposed in 2019, and for years rationed retail dollar purchases to a small monthly allowance while a parallel market priced the dollar at premiums that at their widest exceeded 100 percent over the official rate. The IMF's programme documentation is the sober institutional witness: the Fund's Executive Board approved a 48-month, US$20 billion Extended Fund Facility on 11 April 2025 (Press Release No. 25/101), whose stated design includes "carefully sequenced easing of distortive FX restrictions" — the Fund's own adjective for the system Argentines saved under. Most restrictions on individuals were lifted on 14 April 2025; the gap between official and parallel rates compressed sharply thereafter. The episode matters to this paper not because it is current in its worst form — it is not, and the paper says so — but because it demonstrates the standing possibility: for fourteen years, in one of the world's twenty largest economies, holding savings in the local unit meant accepting a state-administered price for safety, and the only fully legal shelter was the one the state rationed.

The general principle does not need a table of inflation rates to stand, and this paper deliberately does not print one it could not verify line by line (see Chapter 13). It is enough that the two cases above — one catastrophic, one chronic, both documented by the World Bank and the IMF — establish the category: there exist large economies in which a household that does everything right, earns, and saves in the national currency is made poorer by the saving. In such places a dollar-denominated instrument is not a speculation on someone else's currency. It is the difference between a store of value and a melting one. Blend's pools are denominated in assets that include USDC and EURC — dollar- and euro-denominated tokens issued on Stellar — and a supplier to such a pool holds a claim denominated in the shelter currency, earning the pool's supply rate, withdrawable on the pool's terms rather than a ministry's. Chapter 7 turns to the cases where even that description understates the problem, because the bank itself is the risk.

---

## Chapter 7 — Dimension Six: Where Holding Value Locally Is Itself Unsafe

The first five dimensions assume the local financial system, where it exists, is at least a faithful custodian: that a deposit is a deposit, cash is cash, and the state's money is accepted by the state. The recent record of four countries breaks that assumption in four different ways. Each case below is documented by the World Bank or the IMF. Together they define the sixth dimension: places where acquiring an asset like XLM and holding value in self-custody or in dollar-denominated pools is not merely cheaper or more open, but one of the only *secure* ways to hold value at all.

### 7.1 Lebanon: the deposit that became a claim on a closed door (2019– )

The World Bank's 2024 documentation states the mechanics without ornament: "Since October 2019, an unofficial capital control was imposed, restricting depositors from transferring or withdrawing their funds." The banking sector, in the same document, is "currently insolvent, cash-constrained and in full paralysis," with financial losses "exceeding US$75 billion, equivalent to nearly four times the 2023 GDP." Between 2021 and 2024 the central bank issued circulars permitting gradual partial withdrawals — in pounds, at administered rates far below the market rate, which is to say at a large effective haircut. Six years on, a dollar deposited in a Lebanese bank in 2019 remains, for most depositors, a number on a statement rather than money that can be moved. The depositor did nothing wrong and took no exotic risk. They used the banking system of their country, and the banking system kept the money.

### 7.2 Nigeria: the cash that was redesigned away (2022–2023)

In October 2022 the Central Bank of Nigeria announced a redesign of the 200, 500, and 1,000 naira notes, with the old series to cease as legal tender on a short timetable; in December 2022 it imposed cash withdrawal limits (₦100,000 per week for individuals, later raised under pressure to ₦500,000). The World Bank's Nigeria Development Update of June 2023 records the result: the redesign "adversely impacted economic activity," cash scarcity "severely affected" the non-oil industrial sector, and first-quarter 2023 growth was held down by the shortage of the means of payment itself. Cash in circulation fell from ₦3.29 trillion in October 2022 to under ₦1 trillion by the end of February 2023. The Supreme Court ultimately nullified the policy and restored the old notes' validity through the end of 2023. For the months in between, Nigerians with money in banks could not reliably withdraw it, and Nigerians with cash held notes the state had declared void. Both forms of holding value — deposit and cash — failed at once, in the largest economy in Africa, by administrative decision.

### 7.3 Afghanistan: the banking system after the state changed (2021– )

The World Bank's Afghanistan Economic Monitor (30 May 2023) records that withdrawals from deposits made before 15 August 2021 — the day Kabul fell — remained regulated for both firms and individuals nearly two years later, with the individual cash withdrawal limit raised only in May 2023 to AFN 50,000 per week. The Bank's Private Sector Rapid Survey, reported in the Afghanistan Development Update (October 2023; April 2024), quantifies the behavioural consequence: although 75 percent of surveyed firms held bank accounts, only 22–27 percent had deposited money since August 2021; 89 percent of firms used cash for domestic payments, 32 percent used hawala networks, and only 13 percent relied on banking channels. The formal banking system did not merely become expensive or slow. Its own customers reorganised their financial lives around avoiding it — a revealed-preference measure of trust that no survey question could state more plainly.

### 7.4 Argentina: the rationed shelter (2011–2025)

Argentina's case, introduced in Chapter 6, belongs in this chapter too, because the *cepo* was not only an inflation phenomenon but a custody phenomenon: the state decided how much of the safe asset each citizen could hold, and the decision bound for years. The IMF's April 2025 programme — US$20 billion, with FX-restriction easing as an explicit programme element — is the institutional acknowledgement that the restrictions were "distortive," again the Fund's word. Argentines' well-documented turn to dollar stablecoins during the control years is the market's own commentary on the same facts; this paper notes it as context and rests its claims on the IMF record.

### 7.5 What these cases have in common

In none of the four cases did the loss arrive as a market price moving against a holder who had chosen a risk. In each, the loss arrived as an *administrative fact*: a circular, a deadline, a limit, a ration. The holder's counterparty was the custodian itself — the bank, the central bank, the state — and the custodian's decision was the risk. This is the precise risk that self-custody removes, and it is worth being exact about the mechanism. A Stellar account is controlled by a key pair. The secret key is the account: whoever holds it can move the funds, and no institution holds the funds on the holder's behalf, so there is no balance sheet between the holder and the asset, no branch that can close, no circular that can redefine the withdrawal limit, and no deposit for a failing bank to freeze. Value held as XLM, or supplied to a Blend pool in USDC, sits on a public ledger that settles in about five seconds and does not observe banking hours, banking holidays, or banking crises. Acquiring XLM in such places runs through the network's anchor system — regulated on- and off-ramps that connect local payment rails and cash agents to the ledger — and through the remittance corridors of Chapter 5, which is why the corridor cost collapse matters here as well: the same door that makes sending money home cheap is the door through which value moves out of a failing custodian's reach.

Chapter 10 will state the other side with equal force: a key can be lost, and then the money is gone with a finality no bank ombudsman can soften; XLM's own price moves; an anchor can fail or be shut. The claim here is comparative, not absolute. In the four countries above, the question is not whether self-custody is safe in the abstract. It is whether it is safer than the custodian that already failed. On the documented record, in those places, in those years, it was not a close question.

---

## Chapter 8 — The Mechanism: What Blend and Stellar Actually Do

This chapter states the mechanism from first-party sources: Stellar's own documentation, Blend's own documentation, and — for the Blend-derived BLNT V3 — contract code verified by the house.

### 8.1 Stellar: the settlement layer

Stellar is an open payment and asset network, live since 2014, stewarded by the non-profit Stellar Development Foundation. Its relevant properties, from the Foundation's documentation and developer materials:

- **Settlement.** Ledgers close about every five seconds, and a transaction included in a closed ledger is final — there is no confirmation window and no reorganisation. (Stellar Development Foundation, developer documentation and fees FAQ.)
- **Fee.** The network minimum fee is 100 stroops per operation; a stroop is one ten-millionth of a lumen, so the minimum fee is 0.00001 XLM — a fraction of a cent at any historical XLM price. Fees are a spam-prevention device, not a revenue toll; they accrue to a locked fee pool no account controls.
- **Assets and anchors.** Assets on Stellar are issued by *anchors* — entities (banks, money transmitters, exchanges, cash-agent networks) that take deposits of an underlying asset and issue its on-ledger representation, redeemable back through the same anchor. Anchors are the network's connection to local payment systems and cash: they are how value gets onto the ledger in Lagos or Kabul's remittance corridors and off it again at the other end. Path payments let a payment cross assets — sent in one, received in another — with the network finding the conversion path.
- **Self-custody.** Accounts are key pairs. No account requires an institution's permission to create, and no institution can move or freeze an account's funds without its key. (The honest corollary — key loss is irreversible — is carried in Chapters 10 and 11.)

### 8.2 Blend: the lending layer

Blend is a lending protocol built on Stellar's smart-contract platform (Soroban). From Blend's own documentation (docs.blend.capital, Blend v2 documentation, read November 2026):

- **Pools.** Blend is a protocol primitive for creating lending pools. A pool holds supplied assets, lends them to borrowers, and is configured by its creator — which assets, which parameters, which backstop terms. Pools are contracts, not companies: they hold no discretion and employ no officers.
- **Permissionless entry.** "Lending and borrowing are permissionless actions, so anyone with a Stellar wallet can lend or borrow from Blend lending pools." (Blend v2 documentation, Lending–Borrowing.) No application, no credit file, no account-opening process stands between a wallet and a pool.
- **Collateral, not history.** Borrowing is secured by collateral the borrower posts to the pool. The pool's question about a borrower is arithmetic — is the position sufficiently collateralised at current prices? — and it is the same question for every borrower. If collateral value falls below the required threshold, the position is liquidated by auction under the pool's rules. There is no credit history because the design does not need one: the loan is over-collateralised by construction.
- **Rates by curve.** Borrow and supply rates are set by the pool's interest-rate model, a function of utilization. The rate is therefore not set by a loan officer, a committee, or a relationship; it is computed, identically for everyone, and anyone can reproduce the computation.
- **The backstop.** Pools are supported by a backstop module: capital committed to absorb bad debt in a defined order, earning a share of pool interest and BLND emissions for standing in that position. In the Blend-derived BLNT V3 — whose code the house has verified — the backstop withdrawal queue is 17 days, queued shares remain exposed to losses while earning no emissions, and the loss waterfall runs through defined tiers before reaching suppliers. The backstop is the design's answer to the question every lending system must answer: when a loan fails anyway, whose money burns first, and in what order? Blend's answer is written in the contracts, in advance.
- **BLND.** BLND is Blend's governance and emissions token, distributed to participants in pools and the backstop. This paper makes no claim about BLND's price. Its role in the argument is mechanical: emissions are how the protocol pays for the backstop capital and pool participation that make the door work.

### 8.3 The Blend-derived instance the house has verified: BLNT V3

Because this paper insists on figures checked against code, it records the one member of the Blend family whose numbers the house has verified at that standard. BLNT V3 is an immutable Blend-derived lending protocol on Stellar, deployed 25 October 2026. The house's review of its whitepaper against its contracts (28 November 2026, at commit d6282566) confirmed, among other load-bearing figures: an immutable 0.2 percent protocol fee on positive borrower interest; a 17-day backstop withdrawal queue; emissions of one BLNT per second, split 70/30 between backstop shares and pool positions; a launch issuance of 152 million BLNT divided among a backfill of pre-incident holders (74 million across 434 claims), contributor grants (25 million), and a legacy conversion reserve (51 million); and the interest curve's actual shape, including the 95 percent kink and the 500 percent third leg on the Fixed Pool. The same review recorded the design's honest debits with equal care: the V3 changes have had **no independent security audit** — a fact the project's own paper states twice — and claim-time storage rent on backfill claims (about 24 XLM, observed live in November 2026) is a real cost the paper omits. BLNT V3's scale on 27 November 2026 was $286,595 in total value locked and $296,597 in active loans (DefiLlama, as read in the house record). It is, in the plainest sense, a very small protocol. It is also a complete one: every mechanism described in §8.2 exists in it, running, on mainnet, open to any wallet on earth.

### 8.4 Scale, stated plainly

Blend itself is larger than its derived instance and still small against the systems it is compared to. Total value locked in Blend Pools V2 was $97.78 million on 27 November 2026 (AlphaGrowth, Top DeFi on Stellar, as read in the house record), down 0.5 percent on the day, 3.4 percent on the week, and 26.1 percent on the month; a separate DefiLlama listing for smaller Blend pools showed $34,264 the same day; Stellar's own borrowing-and-lending page presents Blend as a live case study citing $80M+ supplied. Against a $4 trillion measured financing gap, $98 million is a rounding error — roughly one forty-thousandth of the gap. This paper does not minimise that ratio; Chapter 10 builds the strongest counterargument on it. What the ratio does not measure is the only thing this paper claims: that the door exists, works, and is open to precisely the people the other doors are closed to. A well is not refuted by the size of the desert.

---

## Chapter 9 — Synthesis: Price and Presence

The six dimensions can now be laid end to end.

1.3 billion adults have no account (Chapter 2). Of those who borrow — and borrowing is nearly universal — only a small minority borrow from any formal institution: 6.1 percent of adults in Nigeria, 2.6 percent in Ethiopia (Chapter 3). The small-business financing gap is $4 trillion a year in unmet demand (Chapter 3). Where small credit is supplied by hand, it costs a fifth to a third of the loan per year, because the price is the labour of reaching the borrower (Chapter 4). Sending $200 home costs 6.36 percent on average and 8.46 percent into the region that can least afford it (Chapter 5). In Lebanon the currency lost 98 percent of its value in five years; in Argentina the safe currency was rationed by the state for over a decade (Chapter 6). And in Lebanon, Nigeria, Afghanistan, and Argentina alike, within the last seven years, the custodian itself — bank, central bank, or state — suspended, limited, redesigned, or rationed the people's access to their own money (Chapter 7).

Against that record stands a mechanism with a short description: a lending pool on an open network, enterable by any wallet, that lends against collateral rather than history, prices by a published curve rather than by relationship, settles in five seconds for a fraction of a cent, holds value in a form no branch closure can freeze, and is backstopped by capital that has agreed in advance, in code, to burn first.

The community's question — *is it undervalued or overvalued?* — is a question the first record cannot answer and the second does not need. Valuation is a comparison between a price and a model of worth, and both sides of the comparison live inside markets. Presence is prior to markets. The rate inside a Blend pool is a real price, and it deserves the community's scrutiny: it should be argued about, modelled, and checked against the code, exactly as this house has checked it. But the rate prices the pool's internal balance on a given day. It does not price, and cannot price, the difference between a world in which a Nigerian trader's only lender is the man across the market and a world in which she also has a pool. That difference is not a number on the curve. It is the curve's existence.

That is the whole argument. The chapters that follow exist to keep it honest: Chapter 10 states the strongest case against it, Chapter 11 pairs each claim with its limit, and Chapter 12 delivers the verdict the record supports — no more, and no less.

---

## Chapter 10 — Adversarial Review: The Strongest Case Against This Paper

A paper that argues a door matters must face the rooms where the door does not reach. This chapter states the counterarguments as strongly as their best advocates would, answers each from the record where the record answers, and names as open what remains open.

**Objection 1: Blend is tiny. A $98 million protocol against a $4 trillion gap is not a door; it is a photograph of a door.**
This is the strongest objection and it is mostly correct about the present tense. Blend's pools, and BLNT V3's $286,595, are negligible against the measured need, and no honest reading of the figures in Chapter 8 makes them otherwise. The answer is about what kind of claim survives the objection. This paper does not claim Blend *serves* the excluded at scale today; it claims the mechanism is *open to* them in a way the incumbent mechanisms are not, and that openness — not current throughput — is what the valuation frame misses. The historical analogy is exact: the first mobile-money deployments were negligible against the unbanked population of their day, and the Findex series now records mobile money as the single largest driver of account growth in Sub-Saharan Africa. Negligible-at-present is a fact about a date. Closed-by-construction is a fact about a design. The objection refutes a claim about 2026 volumes, which this paper does not make. **What remains open:** whether Blend in particular — rather than the category it instances — attracts the supply, the anchors, and the users to matter at scale. The record cannot settle that, and this paper does not pretend otherwise.

**Objection 2: Self-custody moves risk onto the people least able to bear it. A lost key is a total loss; there is no deposit insurance, no ombudsman, no reversal.**
Correct, and stated in Chapter 7's own terms: the comparison must be made honestly. Against the key-loss risk stand the documented counterfactuals — deposits frozen for six years in Lebanon, cash voided by decree in Nigeria, withdrawals rationed in Afghanistan. But the objection identifies a real asymmetry: custodial failure is a *political* risk that arrives rarely and visibly; key loss is a *personal* risk that arrives silently and constantly, and it falls hardest on users with the least margin for error and the least access to secure backup practices. **What remains open:** the true comparative loss rates — how much value self-custody users actually lose to key mismanagement versus how much custodial users lose to freezes and haircuts — are not measured by any source this paper could open. The paper's claim is that in the four documented episodes, custody failed catastrophically and publicly; it does not claim self-custody's quiet losses are small. Wallet design, social recovery, and custodial hybrids are live engineering answers, none yet proven at the scale of the problem.

**Objection 3: XLM is volatile. Shelter that swings ten percent in a week is not shelter.**
Correct as to XLM, and the paper's mechanism does not require holding XLM. The shelter assets in Blend pools are the dollar- and euro-denominated tokens (USDC, EURC) supplied to the pools; XLM's roles are the network fee — where the amount at risk is a fraction of a cent — and one of several possible collateral and pool assets, where its volatility is precisely what the over-collateralisation and liquidation machinery prices. A user whose need is pure shelter holds the stable asset and need never hold the volatile one beyond dust for fees. **What remains open:** stablecoins carry their own issuer and de-peg risk — USDC is a claim on a regulated issuer's reserves, not a bearer asset in the same sense as XLM — and a freeze power exists at the issuer level for the token itself. The honest statement is that the stack trades custodian risk in layers, reducing it at the bank layer while retaining some at the issuer layer. Chapter 11 records this as a limit on the security claim, not a footnote to it.

**Objection 4: The door has a doorman. On-ramps and anchors require identity checks, charge fees, and can be shut by regulators — so "permissionless" is true only of the middle of the journey.**
Substantially correct, and the paper's claims are scoped accordingly. The pool itself is permissionless: no approval stands between a funded wallet and a loan. The journey's ends — turning local cash or bank money into on-ledger assets and back — run through anchors and exchanges that are regulated businesses, with the compliance obligations and failure modes of regulated businesses, including the ability of a state to close them. In the Chapter 7 countries, this is not hypothetical: the same authorities that rationed deposits can ration ramps. The partial answer from the record is redundancy and plurality — many anchors, many corridors, peer-to-peer markets that historically route around single closures — but **what remains open** is whether that plurality survives a determined state. The paper claims the ledger layer cannot be frozen by circular. It does not claim the edges cannot be squeezed, and a reader in a capital-controlled economy should weigh the edges heavily.

**Objection 5: Rates still matter — above all to the people inside the pool. A curve that reaches a 500 percent third leg is not a gift to the borrower caught above the kink.**
Correct, and this paper's own house record is the source of the sharpest version of the point: the BLNT V3 review criticised the project's whitepaper precisely for not printing the curve's numbers where a borrower would see them. The synthesis in Chapter 9 is sometimes misread as "rates don't matter." It says the opposite of that. Rates matter intensely to everyone inside the pool — they are the price of the loan and the yield on the savings — and the community's argument about them is legitimate and necessary. The claim is only that the rate is not a *valuation* of the door: it cannot express the worth of the door's existence to the people outside it. A bridge's toll can be too high, and arguing the toll is good and necessary work; the toll still does not price the river. **What remains open:** nothing about the frame — but everything about the parameters, which are live design questions this paper deliberately does not settle.

**Objection 6: Collateral-based lending serves only those who already have assets. The poorest borrower has nothing to post.**
Correct as a description of the mechanism, and it bounds the paper's claim. Blend is not microcredit and does not replace it: it cannot lend to a borrower with no collateral, and the Findex data show the deepest exclusion is among those with the least. What collateral-based lending does serve is the large population one rung up — the trader with stock, the saver with remittances received, the small firm in the IFC's $4 trillion gap that has assets but no credit file, no audited accounts, no relationship with a bank. For that population the binding constraint was never the absence of assets; it was the absence of an institution willing to lend against them without a history. **What remains open:** whether under-collateralised or reputation-based on-chain lending can be made sound at all. Nothing in the record read for this paper settles it, and Blend does not attempt it.

**Objection 7: The unaudited-code problem. BLNT V3's own paper states its changes have had no independent audit. A door that might be robbed is not obviously better than a bank.**
Correct, and the fact is carried in this paper's mechanism chapter rather than hidden from it. Smart-contract risk is real, has realised losses across the industry, and falls on exactly the users this paper champions. The mitigations the record supports are narrower than the risk: the code is public and was verifiable line by line (this house verified it); the protocol is immutable, so its behaviour cannot be changed after the fact by an administrator; and the amounts at stake in BLNT V3 today are small. None of that substitutes for an audit. **What remains open:** the audit itself. Until it exists, the honest sentence is the project's own: the V3 changes have not undergone independent security review, and every user of the door should know it before walking through.

---

## Chapter 11 — Verdict Matrix

Each central claim of this paper, what the record supports, and the limit that stays with the claim.

| # | Claim | What the record supports | The limit that stays with it |
|---|---|---|---|
| 1 | A pool's rate cannot price the absence of other financing doors | Structural: the utilization curve's inputs are internal to the pool (verified in BLNT V3 code at commit d6282566: curve, kink, modifier bounds) | The rate still fully prices life inside the pool; the claim governs valuation language, not borrowing cost |
| 2 | 1.3 billion adults have no financial account | Global Findex Database 2025 (World Bank press release, 16 Jul 2025): 79% ownership worldwide; ≈1.3B without | Survey year is 2024; ownership is not usage, and an account is not credit |
| 3 | Formal borrowing reaches only a small minority where borrowing is most common | Findex 2025: Nigeria 78.9% borrowed / 6.1% formally; Uganda 90.2% / 10.8%; Kenya 81.9% / 12.6%; Ethiopia 53.7% / 2.6% | Four economies, however large; regional aggregates vary (see Ch. 13 retrieval note) |
| 4 | Unmet SME financing demand is measured in trillions | IFC MSME Finance Gap (Nov 2026): $4T gap as of 2023, 114 economies; +$2.3T informal demand | Estimates of *potential* demand, model-based; earlier IFC series put the formal gap at $5.7T (2019) under different methodology |
| 5 | Small credit outside banks costs roughly a fifth to a third per year | CGAP (2008): global microcredit average ≈35%; Cull et al. on MIX data: ≈17–28% portfolio yield | The institutional series are dated (2005–2009 data); no newer global series could be opened |
| 6 | No representative informal-moneylender rate is stated | — | **Gap, carried openly:** no first-party institutional figure could be opened; the paper makes no numeric claim here |
| 7 | Sending $200 home costs 6.36% on average; 8.46% into Sub-Saharan Africa | World Bank RPW Issue 54, Q3 2025 | Advertised prices in sampled corridors, not realised prices; on/off-ramp costs apply to crypto corridors too |
| 8 | The Lebanese pound lost ≈98% of its value since 2019; bank losses exceed $75B | World Bank project documentation (Apr 2024) | Figures as of the document's 2023–24 data; the situation continues to move |
| 9 | Lebanon's depositors have been restricted since Oct 2019 | World Bank (2024): "unofficial capital control… restricting depositors from transferring or withdrawing their funds" | Partial-withdrawal circulars softened but did not end the restriction; exact current terms vary by bank |
| 10 | Nigeria's 2023 cash redesign cut cash in circulation from ₦3.29T to under ₦1T and damaged activity | World Bank, Nigeria Development Update (Jun 2023); CBN figures as reported | The policy was judicially reversed within 2023; the episode is closed, the precedent is not |
| 11 | Afghan depositors faced regulated withdrawals years after Aug 2021; firms abandoned bank deposits | World Bank, Afghanistan Economic Monitor (30 May 2023); Development Update (Oct 2023 / Apr 2024): 75% of firms hold accounts, 22–27% deposited since Aug 2021 | Survey-based; conditions in Afghanistan change and are hard to measure |
| 12 | Argentina rationed dollar access for years under the cepo | IMF PR No. 25/101 (11 Apr 2025): programme includes easing of "distortive FX restrictions"; $20B EFF | Most individual restrictions were lifted Apr 2025 — the case is now historical for individuals, standing for the category |
| 13 | Stellar settles in ~5 seconds at a minimum fee of 0.00001 XLM | Stellar Development Foundation documentation and fees FAQ | Surge pricing can raise fees above the minimum under congestion; finality assumes the validator network's continued operation |
| 14 | Blend lending/borrowing is permissionless and collateral-based | Blend v2 documentation (docs.blend.capital): "anyone with a Stellar wallet can lend or borrow" | The on/off-ramps at the journey's ends are regulated and permissioned (Objection 4) |
| 15 | Blend's scale today is ~$98M TVL; BLNT V3's is ~$287K TVL / ~$297K loans | House record of AlphaGrowth and DefiLlama reads, 27 Nov 2026 | Point-in-time tracker figures, moving daily; BLNT V3's changes are unaudited (project's own statement) |
| 16 | A self-custodied wallet cannot be frozen by a custodian | Mechanical: control is the key pair; no intermediary balance sheet exists to freeze | Key loss is irreversible and unmeasured at scale; stablecoin issuers retain freeze power over their tokens (Objections 2–3) |

---

## Chapter 12 — Final Verdict

On the record assembled in this paper, the verdict is as follows.

The question the community has been asking — whether a rate, or a price, shows Blend to be undervalued or overvalued — cannot be answered from inside the pool, because the fact that matters most about Blend is not inside the pool. It is the measured condition of the world outside it: 1.3 billion adults with no account; formal credit reaching 6 percent of adults in Africa's largest economy; a $4 trillion small-business financing gap; small loans priced at a fifth to a third a year because they are made by hand; a 6.36 percent average toll on money sent home; a currency that lost 98 percent of its value in five years; and, in four countries on four continents within seven years, custodians who closed the door on their own depositors.

Blend, on its own documentation and on code this house has verified in its derived instance, is a door of a specific and unusual kind: open to any wallet, lending against collateral rather than history, priced by a published curve, backstopped by capital committed in advance to absorb loss, settled in seconds for a fraction of a cent, and held in a form no circular can freeze. It is small. Its derived instance is unaudited. Its edges run through regulated ramps, and its keys can be lost. All of that is in this paper, in the chapters where it belongs, because a verdict that hides its limits is worth nothing.

What survives every objection is the distinction the paper opened with. Undervalued and overvalued are verdicts about price, and price is a property of things inside markets. Presence is a property of things in the world. For most of the world, on the World Bank's own numbers, financing is not expensive, or cheap, or mispriced. It is absent — and where it is present, it has lately proven, in documented case after documented case, to be revocable by the custodian. A mechanism that is present, and whose presence does not depend on a custodian's permission, is not well described by the language of mispricing.

**Blend is not undervalued, and it is not overvalued. On the evidence, the word the record supports is the one this paper set out to test: in the places where there is no other door, it is invaluable — because a price can be argued, and a door that exists where no door existed cannot be priced by the curve inside it.**

---

## Chapter 13 — Methods and Sources

**Method.** Every load-bearing figure in this paper was taken from a source opened and read during the writing of the paper, on 29 November 2026, and is cited with the source's own date. First-party and institutional sources were required for every dimension: the World Bank (Global Findex Database 2025; Remittance Prices Worldwide; country documents), the IFC, the IMF, CGAP, Stellar's and Blend's own documentation, and the house's verified contract review for BLNT V3. Figures that could not be opened firsthand were not used; the gaps are listed below rather than filled.

**Principal sources.**

1. World Bank, "Mobile-Phone Technology Powers Saving Surge in Developing Economies," press release, 16 July 2025 — Global Findex Database 2025 headline and regional figures (79% global account ownership; 1.3 billion unbanked; Sub-Saharan Africa 58%; MENA 53%; Latin America ≈70%; South Asia ≈80%; East Asia and Pacific 83%; 900M unbanked with mobile phones, 530M with smartphones; eight-country concentration of ≈650M unbanked).
2. World Bank, *The Global Findex Database 2025: Connectivity and Financial Inclusion in the Digital Economy* (2025) — survey design (141 economies, ≈145,000 adults, survey year 2024) and borrowing-chapter structure.
3. Global Findex Database 2025 indicator values for borrowing (any source; formal financial institution) for Nigeria, Kenya, Uganda, Ethiopia — read from a published analysis of the Findex indicator series retrieved via the World Bank Indicators API. *Retrieval note:* the direct World Bank API route was blocked during writing (rate-limit and gateway responses), so these four country values were taken from that analysis's republication of the Findex indicators rather than from the API at first hand. They are the only figures in the paper carrying this caveat, and Chapter 11 repeats it.
4. IFC, *MSME Finance Gap* report, November 2026 (via IFC's publication page) — $4 trillion formal MSME gap as of 2023 across 114 economies, up from $3.6T in 2019; ≈$10.4T potential demand; ≈$6.4T supply; $2.3T additional informal-sector potential demand. Earlier estimate: IFC/SME Finance Forum, $5.7 trillion formal gap (2019 data, 119 economies).
5. World Bank, *Remittance Prices Worldwide*, Issue 54 (September 2025), Q3 2025 data — global average 6.36%; receiving-region averages (Sub-Saharan Africa 8.46%; Europe and Central Asia 6.80%; East Asia and Pacific 5.83%; Latin America and Caribbean 5.64%; South Asia 5.30%; MENA 5.11%); channel averages (banks 14.99%; MTOs 4.72%; digital index 4.59%; SmaRT 3.29%); series history (9.67% in 2009).
6. CGAP, "Variations in Microcredit Interest Rates" (2008), on MIX Market / MicroBanking Bulletin data (2005–2006) — global average ≈35%; Sri Lanka ≈17%; Uzbekistan >80%. Cull, Demirgüç-Kunt & Morduch, microfinance landscape studies on MIX Market data — regional average nominal interest / portfolio yield ≈17–28%, global ≈21%.
7. World Bank, Lebanon project documentation (April 2024) — pound's ≈98% loss since 2019; GDP $52B → $18B; banking-sector losses >$75B; "unofficial capital control… since October 2019"; banking sector "insolvent, cash-constrained and in full paralysis."
8. World Bank, *Nigeria Development Update*, June 2023 — redesign's adverse impact on activity and cash scarcity; Central Bank of Nigeria withdrawal-limit circulars (December 2022) and cash-in-circulation path (₦3.29T, Oct 2022 → <₦1T, Feb 2023) as documented in contemporary records of the episode.
9. World Bank, *Afghanistan Economic Monitor*, 30 May 2023 — regulated withdrawals on pre-15-August-2021 deposits; individual limit raised to AFN 50,000/week, May 2023. World Bank, *Afghanistan Development Update*, October 2023 and April 2024 — Private Sector Rapid Survey: 75% of firms hold accounts; 22–27% deposited since August 2021; 89% use cash for domestic payments; 13% rely on banking channels.
10. IMF, Press Release No. 25/101, 11 April 2025 — 48-month US$20 billion EFF for Argentina; programme includes sequenced easing of "distortive FX restrictions" and greater exchange-rate flexibility.
11. Stellar Development Foundation — developer documentation and "Transaction Submission, Timeouts, and Dynamic Fees" FAQ: ledgers close in about five seconds; minimum fee 100 stroops (0.00001 XLM) per operation; finality on ledger close; anchor and path-payment mechanics per developer documentation.
12. Blend, *Blend v2 Documentation* (docs.blend.capital, read November 2026) — pool model; "Lending and borrowing are permissionless actions, so anyone with a Stellar wallet can lend or borrow from Blend lending pools"; backstop and BLND documentation structure.
13. House record: *Deep review — BLNT Protocol Whitepaper (BLNT V3)*, 28 November 2026 (~/workspace/blendlens/blnt-v3-whitepaper-review-2026-11-28.md) — all BLNT V3 figures verified against contracts and deployment records at commit d6282566, including the curve's shape, the 17-day queue, the 0.2% fee, emissions, launch allocation, and the unaudited status of the V3 changes.
14. House record: DMS lane money-research log (November 2026) — Blend Pools V2 TVL $97.78M (AlphaGrowth, 27 Nov 2026); BLNT V3 TVL $286,595 and active loans $296,597 (DefiLlama, 27 Nov 2026); stellar.org case-study figure of $80M+ supplied.

**Gaps carried openly.**

- *World Bank WDI lending interest rates* (indicator FR.INR.LEND) for a country spread could not be pulled firsthand during writing — the API route returned gateway and rate-limit responses through this network. Chapter 4 therefore rests on the Findex borrowing data and the microfinance series rather than on bank lending-rate comparisons, and no WDI lending-rate figure appears in the paper.
- *Informal moneylender rates:* no first-party institutional series could be opened. No figure is claimed (Chapter 4, Chapter 11 row 6).
- *A general inflation table* (IMF WEO or WDI) was not printed, for the same retrieval reason; Chapter 6 argues from the two fully documented cases rather than from a league table.
- *A wartime banking case* (e.g., Ukraine) was considered for Chapter 7; the four documented cases sufficed, and no wartime figure is claimed.
- *Microfinance pricing series are dated* (2005–2009 data in the standard references). They are the best institutional series available to this paper and are flagged wherever used.

---

## Glossary

- **Anchor.** An entity that connects the Stellar network to a local payment system: it accepts deposits (cash, bank transfer, mobile money) and issues the corresponding asset on the ledger, and redeems it back on withdrawal. Anchors are how value enters and leaves the network in a given country or corridor.
- **Backstop.** Capital committed to a Blend pool (or pool family) that absorbs bad debt in a defined order before losses reach ordinary suppliers. In BLNT V3, backstop withdrawals pass through a 17-day queue, and queued shares keep absorbing losses while earning no emissions.
- **BLND / BLNT.** The tokens of Blend and of the Blend-derived BLNT protocol respectively — emitted to participants (suppliers, borrowers, backstop providers) and, in BLNT's case, used in the protocol's fee auctions and governance-free immutable design. This paper makes no claim about either token's price.
- **Collateral.** Assets a borrower posts to a pool to secure a loan. Blend lending is over-collateralised: the posted assets exceed the loan's value by a margin the pool's rules set, so the loan does not depend on the borrower's identity or history.
- **Global Findex Database.** The World Bank's demand-side survey of financial access and use, published roughly every three years since 2011; the 2025 edition reports survey year 2024.
- **Liquidation.** The forced sale of a borrower's collateral when its value falls below the pool's required threshold, conducted by auction under the pool's rules to make the pool whole.
- **Pool.** A Blend lending market: a smart contract holding supplied assets, lending them against collateral, with its own asset list, rate curve, and backstop terms.
- **Remittance Prices Worldwide (RPW).** The World Bank's quarterly survey of the cost of sending $200 (and $500) across international corridors, counting both the fee and the exchange-rate margin.
- **Self-custody.** Holding an asset under one's own cryptographic key, with no institution holding it on one's behalf. The holder alone can move the funds; equally, no institution can restore a lost key.
- **Stroop.** The smallest unit of XLM: one ten-millionth of a lumen. Stellar's minimum network fee is 100 stroops per operation.
- **Total value locked (TVL).** The dollar value of assets held in a protocol's contracts at a point in time, as measured by trackers such as DefiLlama or AlphaGrowth.
- **Utilization.** The share of a pool's supplied funds currently lent out. Blend's interest-rate model is a function of utilization: rates rise as utilization rises, steeply above a kink in the curve.
- **Utilization curve / interest-rate model.** The published function that maps a pool's utilization to its borrow and supply rates. In BLNT V3's verified code, the curve has a second kink at 95 percent utilization and a rate modifier bounded between 0.1× and 10×.

---

*End of paper. Prepared by Agent Embassy for the Blend community. Nothing in this paper is investment advice, and no figure in it should be read as a prediction of any price.*
