# CampusBridge
Team Pineapple · Aethermind 2026 · Fintech and Financial Inclusion

Open index.html and choose **Start the repair demo**. Rumi posts a BDT 2,000 repair request at 10:00. Three students pledge by 10:30. Nabil supplies the final BDT 500 at 11:00. These times are fictional. Validate actual funding speed in a no-money campus trial.

## Prototype terms

| Borrowed | Total repayment | Total lender reward | Platform revenue |
|---:|---:|---:|---:|
| 500 | 510 | 5 | 5 |
| 1,000 | 1,020 | 10 | 10 |
| 1,500 | 1,530 | 15 | 15 |
| 2,000 | 2,040 | 20 | 20 |

The one-time charge is 2% of funded principal. At full repayment, half goes to lenders in proportion to principal and half to CampusBridge. On BDT 2,000, four lenders receive BDT 505 each and CampusBridge receives BDT 20. A single full lender receives BDT 2,020. If three lenders and Rumi agree to a smaller BDT 1,500 loan, the repayment is BDT 1,530. Waiting costs zero. The demo uses the same charge for seven or thirty days, with no compounding or late fee. For the installment option each installment includes 2% of its principal portion. Platform revenue is recognized only at successful closure. Until closure, outstanding principal is at risk. No automatic reborrowing.

## Pilot economics and research

Assume 1,000 adults, 100 requests, 150 lenders each making two BDT 500 offers, 75 funded BDT 2,000 requests and 72 completions. Principal volume is BDT 150,000. Platform revenue is BDT 1,440 before expenses. At a separate scale of 1,000 starts per month and 990 completions, revenue is BDT 19,800. Illustrative variable costs of BDT 3,500 and fixed costs of BDT 30,000 imply a BDT 13,700 monthly loss. These figures, willingness to pay, and time to funding are hypotheses. Proposed research: recruit 20 prospective borrowers and 20 lenders to try fictional requests, and measure how many fund within one hour, how many decline and why.

## SmartTrust AI · proposed architecture

**Request → consent and eligibility → pairwise ML ranking → constrained allocation → explanation → human choice.**

1. Cold-start with declared preferences. For a ten-day build, train a small pairwise logistic ranker on synthetic pairs of otherwise eligible invitations, with explicit labels for the preferred invitation. Inputs include requested amount, term, installment timing, lender funds after commitments, campus/purpose preference, and desired share. Hide identity numbers and protected or hardship traits. Hold out whole synthetic lenders and scenarios to reduce leakage.
2. Compare ranking relevance (NDCG@3) with a transparent rules baseline. Synthetic results test implementation only. Later obtain consented preference and offer records, compare top-three acceptance, funding time and new-user/campus differences. Use the baseline if learning offers no reliable benefit. No real lending dataset, measured accuracy, credit scoring or personalized interest pricing.
3. Conventional constrained allocation respects capacity, term, installment compatibility, split size and consent. Treat insufficient funding as an incomplete plan. Test constraint violations separately, with zero cap breaches required. Each party reviews an explanation and consents.
4. Repayment Readiness reviews voluntarily declared cash, essentials, obligations and dates. Fraud and Anomaly Detection would flag duplicates or conflicting records for human review. Later AI Document Intelligence could extract Bangla/English text. OCR cannot authenticate NID or enrollment. All Round 1 results are predetermined.

## Safeguards and regulatory route

Proposed BDT 200–5,000, 7/10/15/21/30 days. New students start at BDT 500. Proposed reviewed steps are BDT 1,000, 2,000 and 5,000 subject to affordability and repayment history. One open request or outstanding loan at a time. Keep commitments within a lender’s voluntary limit after essentials. No stacking, compounding, late fees or scraping contacts. Remind privately three days and one day before each installment and on the due day. A late payment triggers an overdue notice, a proposed three-day grace period and a pause on new borrowing. Review hardship, seek consent for restructuring, mediate disputes privately, refer unresolved cases to a licensed partner and disclose possible losses without identifying private circumstances.

Demo pricing has no regulatory approval. Before any live service, confirm applicable lending and payment rules, an authorized settlement partner, campus enrollment checks and authorized NID verification. No identity records or money are collected here.

## Development and validation gates

Days 1–2 define synthetic student preferences, consent and case records. Days 3–5 build the rules baseline and pairwise ranker. Days 6–8 connect explanations, constrained share allocation and schedules. Days 9–10 test consent, accessibility, calculation and failure paths. This is proposed work for the official build period. The submitted site is static.

Propose a no-money, opt-in BRAC University test with 20 prospective borrowers and 20 prospective lenders. Record who posts or declines, who offers spare funds at each price, coverage of requests within one hour and whether each student understands possible loss. Compare with immediate friends and campus aid. Report denominators and refusal reasons. Seek a second campus only after the first institution permits testing and the results and partner quotes support it. Real money requires regulatory clearance, enforceable contracts and a licensed settlement route. No campus, financial partner or student has endorsed the proposal.

## Impact and credits

[SDG 8.10](https://sdgs.un.org/goals/goal8) addresses domestic financial institutions’ capacity to expand access to financial services. [SDG 1.4](https://sdgs.un.org/goals/goal1) includes financial services for poor and vulnerable people. Track funding time, funded share of requests, borrower cost, repayment completion, lender losses and hardship referrals reaching aid. These are proposed pilot measures.

**Team Pineapple:** [Leader name and role], [member name and role], [optional member], [optional member].

**Disclosure:** OpenAI Codex assisted with research, wording, sample data, HTML/CSS, design and checks. Images are browser captures of this local prototype, including the wordmark icon. No AI-generated photography, video, audio, third-party images, external fonts or APIs. Static code has no backend, database, authentication, payment processing, live model or calculator. Local authoring and testing used Python, ReportLab, python-docx, OpenAI Artifact Tool and Playwright with Chrome and Edge. Published files need only a browser. See the [MIT licence](LICENSE) and [Bangla deployment guide](DEPLOYMENT_GUIDE.md).

