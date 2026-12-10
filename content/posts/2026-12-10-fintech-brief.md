---
title: "Fintech Brief — December 10, 2026"
date: 2026-12-10T08:00:00+05:30
draft: false
tags: ["Fintech", "Daily Brief", "India", "RBI", "Quantum", "Post-Quantum Cryptography", "PQC", "Q-SAFE", "UPI", "NPCI", "Disputes", "SEBI", "Oolka", "Funding"]
categories: ["Daily Brief"]
description: "The RBI wants banks to inventory their encryption and move to quantum-safe cryptography by 2029; NPCI quietly recodes UPI disputes and routes merchant disputes to the payee bank; SEBI gives merchant bankers six more months; and Oolka raises $45 million to sell AI as the new front door to credit."
---

# Fintech Brief — December 10, 2026

## Today's Top Stories

### The RBI tells banks to start preparing for the quantum attack that has not happened yet

On **December 9** the RBI published the report of its **Q-SAFE committee** (Quantum Secure and Adaptive Financial Ecosystem), constituted on **May 25, 2026** and submitted on **December 7** ([RBI](https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx); [Reuters](https://finance.yahoo.com/technology/ai/articles/indian-central-bank-panel-proposes-082235051.html); [CNBC-TV18](https://www.cnbctv18.com/economy/rbi-panel-sets-2029-target-for-quantum-safe-transition-in-financial-sector-flags-preparedness-gaps-at-banks-20051530.htm)). Its 21 recommendations sit under an eight-pillar framework called **SETU**, and the roadmap is: foundational preparedness by **December 2027**, migration of high-priority systems by **December 2028**, full adoption of post-quantum cryptography across BFSI by **December 2029** ([Business Standard](https://www.business-standard.com/finance/news/rbi-panel-calls-for-quantum-ready-banking-system-by-2029-board-oversight-126120901095_1.html); [Inc42](https://inc42.com/buzz/rbi-panel-submits-report-to-make-indias-financial-sector-quantum-safe)).

The consumer-facing part is the "harvest now, decrypt later" risk: data that passes through UPI, authentication and loan communications today can be stored by an adversary and opened once a cryptographically relevant quantum computer exists. The operational demands are less glamorous and more revealing — a board-approved quantum policy, a named senior executive, and a **Cryptographic Bill of Materials (CBOM)**, meaning banks must first answer a question most have never had to ask: where, exactly, is our encryption? The committee found gaps in that inventory and in how institutions vet third-party technology providers, whose products they rent rather than build ([Economic Times](https://m.economictimes.com/news/economy/policy/rbi-panel-proposes-quantum-safe-cybersecurity-framework-for-banks-targets-full-adoption-by-2029/articleshow/136591432.cms)).

For consumers the leverage is disclosure. A CBOM is an asset register; public feedback closes **December 22, 2026**, and it is worth asking that the transition plan — and who audits the vendor readiness claims — be visible to customers, not just boards. It also proposes shared testing standards, a common lab, and a dedicated quantum fund that includes transition support for smaller regulated entities, the institutions most likely to buy whatever the vendor sells.

### UPI's dispute rules got a quiet rewrite, and that helps you get money back

NPCI's revised dispute-management rules took effect on **25 November 2026**, with one remaining change due on **23 December** ([myFinance Wisdom](https://www.myfinancewisdom.com/debt-rights/upi-dispute-rules-changed-today-money-back-faster); NPCI circular coverage). The most consumer-relevant changes: **Wrong Credit Chargeback** is renamed **"Wrong Payment – Reversal Request"**; eligible fraud chargebacks and reversal requests are now allowed *after* Transaction Credit Confirmation (TCC) updates, closing the window where a reversal became impossible once the merchant had been credited; Reason Code 1063 for duplicates is widened; and FIR, NCRP and customer-complaint records are recognised as fraud documentation. From 23 December, applicable P2M disputes route to the **payee PSP bank**.

That last one is the change to watch. Wrong-payment disputes have historically bounced between the remitter's bank and the merchant's bank with nobody owning the case. Routing merchant disputes to the payee side makes the beneficiary bank the responsible party — good for patients, potentially burdensome for payee banks flooded with disputes. The same week, a Primus Partners report argued that the proposed 0.4% UPI MDR, capped at ₹300 on transactions above ₹2,000, would charge roughly ₹40 on a ₹10,000 payment against an estimated ₹1-2 processing cost, and recommended exempting merchants with turnover under ₹40 lakh ([Mint](https://www.livemint.com/technology/upi-merchant-fee-risks-wiping-out-2-000-crore-subsidy-saving-report-primus-partners-cuts-international-mdr-gst-npci-11796717432306.html); [Business Today](https://www.businesstoday.in/amp/latest/economy/story/rs-2-to-process-rs-40-in-charges-is-the-proposed-upi-fee-disproportionately-high-571790-2026-12-08)).

### SEBI gives merchant bankers six more months on the separate-business-unit rule

On **December 9** SEBI extended, from **December 31, 2026** to **June 30, 2027**, the deadline for registered merchant bankers to set up separate business units for activities the regulator does not oversee, following industry representations about implementation difficulties ([ANI/Tribune](https://www.tribuneindia.com/news/business/sebi-extends-deadline-for-merchant-bankers-to-implement-separate-business-units-till-june-2027)). The same extension covers the half-yearly report in the revised format, which has not yet been integrated into SEBI's portal. It is a narrow relief, but it is about where IPO advisors put their unregulated work, not a consumer cost change.

### Oolka raises $45 million to be your AI credit intermediary

Bengaluru-based **Oolka** raised **$45 million** led by **Bessemer Venture Partners**, with **Prosus** and existing investors Accel, Lightspeed and Z47, at a reported valuation of about **$200 million** ([Livemint](https://www.livemint.com/companies/oolka-raises-45-mn-led-by-bessemer-prosus-to-expand-ai-led-financial-services-11796806389237.html); [YourStory](https://yourstory.com/2026/12/oolka-raises-45-million-series-b-led-by-bessemer-venture-partners)). Its product is **Dhruva**, an AI assistant at ₹99 a month that the company says can fight a credit-report correction or push for a lower home-loan rate on your behalf. It claims **1.5 crore+ registered users** and **30+ lending partners**, and plans to cut the subscription price next year, betting cross-sell revenue makes up the difference.

That's the business model worth reading closely: a discount-priced AI that earns by placing you with a lender is an adviser paid by the counterparty. The question to ask Oolka — and the other credit-assistant apps following it — is whether users can see who pays, and whether the "lower rate" it negotiates is measured against an independent baseline. The bigger prize is the credit-report correction flow, where the assistant acts on a heavy, error-prone process most consumers abandon.

## Quick takes

- RBI extended restrictions on **Gujarat Rajya Karmachari Co-op. Bank** until **March 11, 2027** under Press Release 2026-2027/1675, dated December 9 ([CaNSAAR](https://www.casansaar.com/news-rbi-updates/rbi-extends-restrictions-on-gujarat-rajya-karmachari-co-op-bank-until-march-11-2027/15161.html)).
- RBI permitted **NRIs and OCIs** to buy any FPI-eligible debt instrument, on a repatriation basis and without FPI registration or limits, with immediate effect.
- The finance ministry reiterated that ministries should enable **RuPay credit card on UPI** on their payment portals, with NPCI proposing it for GSTN, CBDT, Passport Seva, Railways and NHAI portals ([ET](https://m.economictimes.com/wealth/save/bill-payments-through-upi-linked-rupay-credit-card-government-wants-ministry-and-department-portals-to-offer-this-payment-facility/articleshow/136587449.cms)).

Sources: RBI, NPCI, SEBI, Livemint, Business Standard, CNBC-TV18, Moneycontrol, Economic Times, YourStory.
