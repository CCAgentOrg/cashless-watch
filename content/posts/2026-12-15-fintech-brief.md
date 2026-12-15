---
title: "Fintech Brief — December 15, 2026"
date: 2026-12-15T08:00:00+05:30
draft: false
tags: ["Fintech", "Daily Brief", "India", "Kotak Mahindra Bank", "Outage", "Cloud", "Azure", "Cyber Security", "CERT-In", "NBFC", "IBA", "RBI", "Fibe", "IPO", "Razorpay", "PhonePe", "Funding", "UPI", "NPCI"]
categories: ["Daily Brief"]
description: "Kotak's UPI went dark for nineteen hours after suspicious activity in part of its cloud while Microsoft's Azure storage failure grounded 287 IndiGo flights the same day; the NBFC cyber-fraud bill that runs behind both; Fibe closes at 2.79x with retail at 58%; and the RBI fines three lenders for not calling a bad loan a bad loan."
---

# Fintech Brief — December 15, 2026

## Today's Top Stories

### Nineteen hours without a bank: Kotak's cloud scare arrived on the day Azure failed

**Kotak Mahindra Bank** stopped net banking, both mobile apps and **UPI** at about **22:30 on Sunday, December 13**, and restored the last of them — UPI — only after **17:30 on Monday, December 14**: roughly **nineteen hours** ([PTI via Rediff](https://m.rediff.com/business/report/kotak-mahindra-bank-outage-from-suspicious-cloud-activity/20261214.htm); [Economic Times](https://m.economictimes.com/industry/banking/finance/banking/kotak-mahindra-bank-suspends-banking-services-after-suspected-cyber-breach-restores-operations/articleshow/136730653.cms)). In a statement on Monday evening the bank said its security monitoring had flagged **"suspicious activity in parts of cloud infrastructure"**; it worked with a cloud service provider, suspended services "as a proactive precautionary measure", and has so far **not identified any customer data compromise or financial loss**. It named neither the provider nor the incident a cyber attack.

The same weekend, **Azure Storage** failed for about **eleven hours** — software managing storage servers, traced to **memory corruption in the Host Agent**, with no evidence of a cyberattack ([GeekWire](https://www.geekwire.com/2026/microsoft-restores-azure-storage-after-outage-disrupts-flights-school-software-and-business-apps); [TNW](https://thenextweb.com/news/indigo-flights-cancelled-microsoft-azure-outage)). **IndiGo cancelled 287 flights**, about 12% of its schedule, stranding more than 51,000 passengers. A direct link to the bank has not been established — but one vendor's storage layer took a bank's payments and an airline's check-in offline inside the same 24 hours, and only one of them involved a security scare.

The gap is what customers get. IndiGo passengers have a refund claim. A Kotak customer whose UPI was down for nineteen hours has, in Indian practice, **no compensation route** — the RBI's customer-protection framework covers failed transactions that leave an account debited, not a channel that is simply unavailable. The regulator's answer is procedural: report to CERT-In within **six hours** under its 2022 directions. SEBI's **December 3 circular** (HO/47/17/12(55)2026-MRD/POD4/I/27007/2026) went the other way and made resilience testable — exchanges and clearing corporations must now run **four-hour disaster-recovery drills** with an intraday switch to the DR site, by **March 1, 2027**, and harden primary data centres by **June 1, 2027** ([SEBI circular, via CorpLawUpdates](https://www.corplawupdates.in/updates/sebi-bcp-dr-mii-circular-2026-dr-drills-4-hours)). Banks have no equivalent public drill record. If your bank runs on someone else's servers, that is worth asking it in writing.

### The ₹300 crore bill behind the outage habit

Kotak's scare lands on a pattern the financial sector has been quietly absorbing. Fraudsters have taken an estimated **₹300 crore-plus** from non-banking lenders, with **150+ cyber-fraud complaints** nationally: **Hero FinCorp ₹12.84 crore**, **Spandana Sphoorty ₹7.8 crore**, **Keerthana Finserv ~₹7 crore**, **Vivifi India Finance ₹3.34 crore** ([Economic Times](https://m.economictimes.com/industry/banking/finance/banking/kotak-mahindra-bank-suspends-banking-services-after-suspected-cyber-breach-restores-operations/articleshow/136730653.cms)). **CERT-In** and the financial sector's **CSIRT-Fin** have issued repeated advisories since October warning about **third-party technology infrastructure** and criminals' use of AI.

The proposed fix is pointed: the **Indian Banks' Association** is discussing with the government and the RBI a **cybersecurity sandbox** where vendors submit **source code** for independent scrutiny. That admits the weakest link is not the bank but the stack of vendors the bank cannot audit. Until it exists, the check a borrower can run is boring: whether the app that took your KYC is the lender, or a "partner".

### Fibe closes at 2.79x — institutions in, retail out

**Fibe** (Social Worth Technologies) closed its **₹1,418.81 crore** IPO on Monday at **2.79 times** subscription: qualified institutions **7.37x**, non-institutional **2.09x**, and **retail just 58%** ([PTI via Rediff](https://money.rediff.com/news/market/fibe-ipo-subscribed-nearly-3-times-on-final-day/60024920261214)). The issue was ₹750.42 crore of fresh money plus an OFS of 3.73 crore shares; at the ₹179 upper band it values the lender at about **₹6,800 crore**, and it lists on **December 17**. Retail's cold feet after a year of tepid fintech debuts is rational. **Razorpay** has filed its updated DRHP — **₹2,700 crore fresh issue**, an OFS of up to **30.64 crore shares**, and ₹530 crore of the proceeds earmarked for cloud ([HinduBusinessLine](https://www.thehindubusinessline.com/markets/razorpay-files-updated-ipo-papers-with-sebi-proposes-2700-crore-fresh-issue/article71773822.ece)). **PhonePe** is expected to file a second updated prospectus for a **late-January listing at $12–15 billion**, on a first profitable half-year of **₹201.2 crore** ([Inc42](https://inc42.com/features/indian-startup-ipo-tracker-2026)). Every one of those prospectuses lists the UPI **30% cap** as a risk factor. Sixteen days before its deadline, that cap is still being extended.

## Quick takes

- **Three lenders fined for not calling a bad loan a bad loan.** The RBI penalised **SRG Housing Finance** (₹4.50 lakh) and **Globe Fincap** (₹4.50 lakh) for failing to classify loans overdue more than 90 days as NPAs, and **Consolidated Finvest and Holdings** (₹6.00 lakh) for a management change without prior permission ([RBI](https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=64181)). Small cheques, real signal: misclassification hides stress and keeps the lending going.
- **$390.47 million across 28 startups** in the week to December 12, up 87% from $208.81 million the week before, according to Entrackr — a week carried by a handful of large cheques rather than by breadth.
- **NPCI's 30% cap expires December 31.** Reports point to a third extension; no enforcement guidelines have been issued.

Sources: RBI, SEBI, NPCI, CERT-In advisories as reported, PTI, Economic Times, HinduBusinessLine, Inc42, Entrackr, GeekWire, TNW; figures as reported.
