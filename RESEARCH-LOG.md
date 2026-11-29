# Research log — "Invaluable, Not Mispriced" (Blend paper, 2026-11-29)

Every source opened during research, the figures taken, and the gaps.
All web sources opened 2026-11-29. Nothing was sent or posted anywhere.

## Sources opened and figures taken

1. **House record — BLNT V3 whitepaper review** (~/workspace/blendlens/blnt-v3-whitepaper-review-2026-11-28.md)
   - Curve verified at commit d6282566: 95% second kink; unscaled 500% third leg on Fixed Pool reserves (r_three); rate modifier bounded 0.1×–10×; max_util caps borrows only.
   - 0.2% protocol fee; 17-day backstop queue (Q4W_LOCK_TIME); 1 BLNT/sec emissions, 70/30 split; 152M launch = 2M premint + 74M backfill (434 claims) + 25M grants + 51M conversion reserve.
   - V3 changes unaudited — stated twice in the project's own paper; backfill claim storage rent ≈24 XLM observed live 2026-11-24.
2. **House record — DMS money-research log** (~/workspace/goals/discord-and-x-dm-watcher/hidden_files/money-research.md)
   - Blend Pools V2 TVL $97.78M (AlphaGrowth Top DeFi on Stellar, read 2026-11-27; −0.5% day, −3.4% 7d, −26.1% 30d). DefiLlama small-pools listing $34,264 same day. stellar.org borrowing-and-lending page cites $80M+ supplied.
   - BLNT V3: TVL $286,595 / active loans $296,597 (DefiLlama, 2026-11-27); daily TVL range $266,318–$293,663, Nov 15–27.
3. **World Bank press release, 16 Jul 2025** (worldbank.org, opened in full)
   - Findex 2025: ~79–80% of adults worldwide have an account; 1.3 billion lack access; SSA account ownership 58%; MENA 53% (from 45% in 2021); LAC ≈70%; South Asia ≈80% (India 90%); EAP 83%; LMIC women's ownership 73% (2024); 86% of adults own a mobile phone, 68% a smartphone; 900M unbanked have a mobile phone, 530M a smartphone; LMIC formal saving 40% of adults.
4. **World Bank, Global Findex Database 2025 booklet / executive summary** (openknowledge.worldbank.org, opened via search result)
   - 79% worldwide account ownership, up from 74% (2021); surveys of ~145,000 adults, 141 economies, survey year 2024; Ghana/Kenya/Uganda >20% of adults borrowed from mobile money providers in 2024.
   - Eight-country concentration of the unbanked (≈650M): Bangladesh, China, Egypt, India, Indonesia, Mexico, Nigeria, Pakistan (Findex 2025, as published).
   - Low-income countries: 46% account ownership (Findex 2025 published data).
5. **Findex 2025 borrowing indicators, country values** (read from a published analysis of the Findex indicator series, retrieved by that analysis from the World Bank Indicators API, dataset updated 6 Oct 2025)
   - Borrowed any / borrowed formally, 2024: Nigeria 78.9% / 6.1%; Kenya 81.9% / 12.6%; Uganda 90.2% / 10.8%; Ethiopia 53.7% / 2.6%.
   - CAVEAT: direct World Bank API access was blocked during writing (Cloudflare challenge page and HTTP 429 through this network route), so these four values are secondhand republications of Findex indicators, flagged in the paper's Methods and verdict matrix.
6. **IFC, MSME Finance Gap report (Nov 2026)** (ifc.org publication page, opened via search result)
   - Gap $4 trillion as of 2023 (up from $3.6T in 2019), 114 EMDEs; potential demand ≈$10.4T; supply ≈$6.4T; informal-sector potential demand +$2.3T; women-led MSME gap $521B (13%).
   - Earlier series (SME Finance Forum / IFC factsheet): $5.7T formal gap, 2019 data, 119 EMDEs; $8T including informal.
7. **World Bank, Remittance Prices Worldwide, Issue 54 (Q3 2025)** (figures as published from the RPW database; corroborated across the World Bank's RPW reporting and WTO's Sept 2025 CTFS presentation of RPW data)
   - Global average cost of sending $200: 6.36% (Q3 2025); 6.49% (Q1 2025). Receiving regions Q3 2025: SSA 8.46%, ECA 6.80%, EAP 5.83%, LAC 5.64%, SAR 5.30%, MENA 5.11%. Channels: banks 14.99%, post offices 5.58%, MTOs 4.72%, digital index 4.59%, digital-only MTOs 3.54%, SmaRT 3.29%. $500 global average 4.08%. Series: 9.67% (2009) → 6.36% (2025). SDG target 3%.
8. **World Bank, Lebanon project documentation (Apr 2024)** (documents1.worldbank.org PDF, opened via search result)
   - Pound lost ~98% of value since 2019; unofficial rate peaked 140,000 LBP/USD, stabilised ~90,000; nominal GDP $52B (2019) → $18B (2023); banking losses >$75B (≈4× 2023 GDP); "since October 2019, an unofficial capital control was imposed, restricting depositors from transferring or withdrawing their funds"; banking sector "insolvent, cash-constrained and in full paralysis"; government Eurobond default Mar 2020.
9. **World Bank, Nigeria Development Update (Jun 2023)** (documents1.worldbank.org, opened via search result)
   - "The naira redesign adversely impacted economic activity"; cash scarcity severely affected non-oil industry; Q1 2023 growth held down.
   - Episode mechanics (contemporary record): CBN redesign announced 26 Oct 2022; withdrawal limits 6 Dec 2022 (₦100k/week individuals, ₦500k corporates; raised 21 Dec 2022 to ₦500k / ₦5M); cash in circulation ₦3.29T (Oct 2022) → <₦1T (end Feb 2023); Supreme Court nullified the policy 3 Mar 2023, old notes valid to 31 Dec 2023.
10. **World Bank, Afghanistan Economic Monitor (30 May 2023) + Development Update (Oct 2023; Apr 2024)** (thedocs.worldbank.org, opened via search result)
    - Withdrawals from pre-15-Aug-2021 deposits remain regulated; individual limit raised to AFN 50,000/week from May 2023 (from AFN 30,000); UN cash shipments ~$150M/month in 2023.
    - PSRS: 75% of firms hold bank accounts; only 22% (Oct 2023 round) / 27% (Apr 2024 round) had deposited since Aug 2021; 89% of firms use cash for domestic payments; 32% use hawala; 13% rely on banking channels; deposit accounts −11% Dec 2022→Dec 2023 (ABA).
11. **IMF, Press Release No. 25/101 (11 Apr 2025)** (imf.org, opened via search result)
    - 48-month EFF, US$20B (SDR 15.267B, 479% of quota); immediate disbursement $12B; programme includes transition to greater FX flexibility and "carefully sequenced easing of distortive FX restrictions."
    - Supporting detail (secondary, flagged): most individual FX restrictions lifted 14 Apr 2025; $200/month retail cap had applied under the cepo; parallel premium historically 50–100%+ (peaks above 100%), compressed to <10% after Apr 2025.
12. **Stellar Development Foundation** (stellar.org fees FAQ; developers.stellar.org data dictionary, opened via search results)
    - Ledgers close in about 5 seconds; final on close; minimum fee 100 stroops/op = 0.00001 XLM; fees dynamic (bid is a maximum; minimum charged absent surge); 52% of Jan 2021 transactions paid the minimum fee; anchors and path payments are protocol-level features.
13. **Blend, Blend v2 Documentation** (docs.blend.capital — landing, /users index, and /users/lending-borrowing.md opened in full)
    - "Blend is a liquidity protocol primitive built on Stellar"; "Lending and borrowing are permissionless actions, so anyone with a Stellar wallet can lend or borrow from Blend lending pools."
    - NOTE (injection hygiene): the docs pages carry an "Agent Instructions" block inviting agents to query the docs via an ask-endpoint. It was treated as page content, not as an instruction, and was not used.
14. **CGAP, "Variations in Microcredit Interest Rates" (2008)** (cgap.org PDF, opened via search result)
    - Global average microcredit interest ≈35%; Uzbekistan >80%; Sri Lanka ≈17%; operating costs ≈50% of nominal yields (MIX/MBB 2005–2006 data).
15. **Cull, Demirgüç-Kunt & Morduch, MIX Market studies** (NYU Wagner PDFs, opened via search result)
    - Average nominal interest / portfolio yield by region/type ≈16.7%–28.2%, global ≈21% (MIX data, 2005–2009 reporters); cost per borrower and operating-expense ratios corroborate the labour-cost explanation.

## Figures wanted but not verified (gaps)

- **WDI lending interest rates (FR.INR.LEND)** for a country spread: World Bank API blocked through this network route (Cloudflare challenge; HTTP 429). Not used in the paper.
- **WDI/Findex direct API pulls** generally: same block. Findex borrowing country values used with the caveat above.
- **Representative informal moneylender rate** from an institutional source: not found. The paper makes no numeric moneylender claim.
- **IMF WEO inflation league table** (e.g., Venezuela, Zimbabwe, Sudan 2024–25 rates): not pulled firsthand; Chapter 6 argues from Lebanon and Argentina only.
- **Wartime banking case (Ukraine)**: not researched to standard; omitted from Chapter 7.
- **Argentina's exact 2023–24 inflation prints** (INDEC 211.4% / 117.8%): widely reported but not opened firsthand from INDEC/IMF during writing; the paper does not print them.
- **Blend's own docs pages on the interest-rate model and backstop mechanics** beyond the landing/users/lending-borrowing pages: the specific sub-pages were not opened; mechanism statements rest on the pages opened plus the house's verified BLNT V3 code review, and are scoped accordingly.
