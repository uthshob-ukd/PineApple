# CampusBridge

### Students Supporting Students

**Team Pineapple | Aethermind 2026**

**Category:** Fintech and Financial Inclusion  
**UN SDG Target:** 8.10  
**University:** BRAC University, Bangladesh

---

## Live Demo

[Explore CampusBridge](https://ampusbridge-1zrz-sa4w.netlify.app/)

The frontend prototype is hosted on Netlify.

> Competition Prototype: All accounts, verification results, loan requests, AI recommendations and financial transactions are simulated. No real financial services are provided.

---

## About CampusBridge

CampusBridge is a proposed AI-powered peer-to-peer micro-lending platform designed to help university students overcome short-term financial difficulties.

University students often face unexpected expenses before receiving their family allowance, tutoring income or other financial support. Their immediate friends may not always have enough money to help.

CampusBridge connects students who need temporary financial assistance with verified fellow students who are willing to lend.

Instead of asking multiple friends individually, a student can post a single borrowing request and receive funding offers from the student community.

---

## The Problem

University students may experience unexpected financial needs, including:

- Laptop and electronic device repairs.
- Transportation expenses.
- Academic expenses.
- Food and essential living costs.
- Emergency personal expenses.

Limited access to suitable financial services and dependence on informal borrowing can make these situations difficult.

CampusBridge aims to bridge this temporary financial gap through a verified student community.

---

## How CampusBridge Works

1. A student completes the proposed identity and university enrollment verification process.
2. The student posts a borrowing request specifying the amount, purpose and repayment period.
3. Eligible verified students receive notifications according to their preferences.
4. One student can fund the entire request, or multiple students can contribute smaller amounts.
5. Borrowers and lenders review the proposed repayment terms and digital agreement.
6. Funding would be processed through an authorized financial and payment partner.
7. The borrower receives repayment reminders before the due date.
8. Following successful repayment, lenders receive their principal and agreed net interest, while CampusBridge receives its applicable platform commission.

All these stages are represented using simulated frontend demonstration states.

---

## Key Features

### For Borrowers

- Emergency borrowing requests.
- Proposed maximum borrowing limit of BDT 5,000.
- Proposed repayment periods of up to 30 days.
- Full or partial funding options.
- Transparent borrowing costs.
- Weekly, biweekly and monthly repayment options where applicable.
- Repayment reminders.
- Extension requests.
- Private complaint and support system.

### For Lenders

- Verified student marketplace.
- New borrowing request notifications.
- Full or partial funding opportunities.
- Transparent repayment terms.
- Proposed interest income.
- Lending history.
- Repayment tracking.
- Private dispute reporting.
- Clearly disclosed financial risks.

### Split Funding

Multiple lenders can collectively fund a single borrowing request.

For example, four students may contribute BDT 500 each to fulfill a BDT 2,000 borrowing request.

This reduces individual financial exposure but does not eliminate default risk.

---

## Illustrative Business Model

CampusBridge proposes a transaction-based revenue model.

The platform would earn a commission or legally permitted service fee from successfully repaid loans.

### Video Pitch Demonstration Scenario

A fictional university student, Rumi, needs BDT 2,000 to repair her laptop. Her tutoring income arrives seven days later.

Four students contribute BDT 500 each.

| Transaction | Amount (BDT) |
|---|---:|
| Loan principal | 2,000 |
| Illustrative repayment period | 7 days |
| Total additional charge | 40 |
| Total borrower repayment | 2,040 |
| Total lender interest | 20 |
| CampusBridge gross revenue | 20 |
| Total amount returned to lenders | 2,020 |

Each lender contributes BDT 500 and receives BDT 505 if the borrower successfully repays in full.

The platform receives BDT 20 before operating expenses.

### Current Frontend Pricing Demonstration

The current frontend also illustrates a separate proposed 30-day pricing scenario.

In this scenario, the lender reward is 2% of principal and the platform fee is 1% of principal.

| Principal (BDT) | Lender Interest | Platform Fee | Total Repayment |
|---:|---:|---:|---:|
| 500 | 10 | 5 | 515 |
| 1,000 | 20 | 10 | 1,030 |
| 1,500 | 30 | 15 | 1,545 |
| 2,000 | 40 | 20 | 2,060 |
| 5,000 | 100 | 50 | 5,150 |

These are separate hypothetical pricing demonstrations, not finalized commercial lending rates.

The seven-day video scenario illustrates a 2% total borrowing charge, equivalent to approximately 104.3% simple annualized cost. The affordability and legal permissibility of this pricing require further assessment.

All proposed interest rates and platform fees are subject to market validation, affordability assessment, applicable financial regulations and regulatory approval.

Lenders may lose some or all of their principal. Returns and repayment are not guaranteed.

### Business Sustainability

Potential revenue opportunities include:

- Transaction-based platform commissions.
- Authorized financial institution technology partnerships.
- University financial assistance management services.
- Sponsored financial inclusion initiatives.

Operating costs may include identity verification, payment processing, infrastructure, customer support, security and regulatory compliance.

Commercial profitability has not yet been established. The proposed pilot will help evaluate lender participation, borrower affordability, operating costs and financial sustainability.

---

## SmartTrust AI

SmartTrust AI is the proposed intelligent matching system behind CampusBridge.

Its objective is to connect borrowing requests with relevant and willing student lenders.

### Proposed Matching Factors

- Available lending funds.
- Preferred contribution amount.
- Preferred repayment duration.
- Existing lending commitments.
- Notification preferences.
- Student consent.
- Relevant historical interactions, where legally available.

### Proposed Architecture

Request
→ Eligibility and Consent
→ AI-Based Preference Ranking
→ Funding Allocation
→ Explainable Recommendations
→ Human Decision

The proposed machine learning model would rank relevant opportunities, while conventional allocation methods would identify suitable funding combinations.

Supporting future AI capabilities may include:

- AI-assisted document information extraction.
- Fraud and anomaly detection.
- Repayment readiness assistance.

No functional AI model is implemented in the Round 1 prototype.

All AI recommendations displayed in the frontend are predetermined demonstration examples.

Future development would compare the proposed AI approach with a rules-based baseline using clearly labelled synthetic data and appropriately consented pilot data.

---

## Security, Trust and Privacy

The proposed verification system includes:

- University student ID verification.
- University enrollment verification.
- Mobile number verification.
- Authorized National Identity Card verification.
- AI-assisted document information extraction.
- Human review where necessary.

CampusBridge does not currently have access to any government identity verification database.

Identity verification does not guarantee repayment.

The marketplace is designed to protect sensitive borrower information. Personal information would only be disclosed where necessary, authorized and consented to.

Raw NID documents, private contact details and sensitive financial information must not be publicly exposed.

---

## Repayment and Dispute Management

The proposed repayment management system includes:

- Upcoming payment reminders.
- Repayment status tracking.
- Extension requests.
- A proposed three-day grace period.
- Private complaint submission.
- Human review of agreements and payment evidence.
- Hardship assistance.
- Consensual repayment restructuring.
- Restrictions on additional borrowing where appropriate.
- Referral to authorized financial partners or qualified legal professionals when necessary.

CampusBridge does not guarantee debt recovery.

No harassment, public shaming, unauthorized disclosure or coercive collection practices are supported.

---

## Technology Stack

The Round 1 frontend prototype uses:

- HTML5
- CSS3
- Presentation-only JavaScript
- Local visual assets

Development and testing tools:

- OpenAI Codex
- Playwright
- Google Chrome
- Microsoft Edge

The prototype does not require a backend server, database connection or external API to demonstrate the product concept.

---

## Try the Prototype

Open `index.html` directly in Google Chrome or Microsoft Edge.

No installation or build process is required.

### Borrower Journey

Sign Up
→ Fictional Verification
→ Login
→ Request Loan
→ Pricing Preview
→ Agreement Preview
→ Post Request
→ Funding Progress
→ Simulated Funding
→ Repayment Preview

### Lender Journey

Login
→ Marketplace Feed
→ Borrowing Request
→ Full or Partial Funding
→ Consent
→ Limited Profile Preview
→ Simulated Payment
→ Lending History
→ Repayment Preview

The prototype uses fictional accounts and predetermined demonstration data.

The current frontend contains complete sample pricing for the 30-day scenario. Shorter-term pricing remains subject to further validation.

No real credentials, identity documents or payment information should be entered.

---

## UN Sustainable Development Goal

### SDG 8 — Decent Work and Economic Growth

**Target 8.10**

Strengthen the capacity of domestic financial institutions to encourage and expand access to banking, insurance and financial services for all.

CampusBridge proposes to support financial inclusion by helping university students access responsible short-term financial assistance through authorized financial arrangements.

Proposed impact measurements include:

- Number of students receiving financial assistance.
- Average time required to obtain funding.
- Average borrowing cost.
- Successful repayment rate.
- Lender losses.
- Access to emergency and hardship assistance.

---

## Proposed Pilot and Future Roadmap

CampusBridge proposes an initial simulated, no-money pilot at BRAC University.

The proposed pilot will evaluate:

- Student demand.
- Lender willingness to participate.
- Borrower affordability.
- Matching effectiveness.
- Repayment readiness.
- User experience.
- Operating costs.
- Potential financial risks.

Future development may include:

- Secure backend infrastructure.
- Database integration.
- Authorized identity verification.
- Functional SmartTrust AI matching.
- Approved payment integrations.
- Automated repayment management.
- Expansion to other universities.

Real financial operations would require applicable regulatory approvals and agreements with authorized financial and payment partners.

No university partnership, regulatory approval or financial institution agreement is currently claimed.

---

## Aethermind 2026 — Round 1 Compliance

This repository contains a static frontend demonstration prepared for Aethermind 2026 Round 1.

The prototype is intended to demonstrate the proposed CampusBridge user experience through fictional data and presentation-only interactions.

It does not provide:

- Functional backend services.
- Database or database schemas.
- Real authentication.
- Real identity verification.
- Live payment processing.
- Real financial transactions.
- External API integrations.
- Functional AI or machine learning models.

Backend, database, API and functional AI development belong to the official development phase beginning December 11, 2026, at 12:00 PM Bangladesh time.

All future development must comply with the official competition rulebook.

---

## AI Usage and Disclosure

OpenAI Codex was used to assist with:

- Frontend interface development.
- Code generation and refinement.
- Documentation and written content.
- Fictional demonstration records.
- Quality assurance assistance.

AI-assisted visual content is used in selected demonstration materials. The AI-generated limited-profile portrait is identified within the interface.

Playwright, Google Chrome and Microsoft Edge were used as browser testing tools.

SmartTrust AI is a proposed product feature and is separate from the AI tools used to prepare this submission.

No functional SmartTrust AI model is implemented in this Round 1 prototype.

---

## Research and References

1. [Financial Conditions and Borrowing Behavior of University Students during COVID-19 Pandemic: Evidence from Bangladesh](https://doi.org/10.3390/su151914123)

2. Bangladesh Bureau of Educational Information and Statistics (BANBEIS), Bangladesh Education Statistics 2023.

3. [bKash Loan — Official FAQ](https://www.bkash.com/en/page/bkash-loan-faq)

4. [DANNOY-DHAR](https://dannoy-dhar.org/faq)

5. [The Money-Lenders Act, 1940 — Bangladesh Laws](https://bdlaws.minlaw.gov.bd/act-186.html)

6. [United Nations — Sustainable Development Goal 8](https://sdgs.un.org/goals/goal8)

Historical research is used as background evidence and does not establish current national student borrowing demand.

No survey results, customer participation figures or model performance results have been fabricated.

---

## Deployment

### Netlify

1. Download or clone this repository.
2. Open the Netlify dashboard.
3. Import the repository or upload the static frontend directory.
4. Ensure `index.html` is located in the published directory.
5. Deploy the website.

No backend server or build command is required for the static prototype.

### GitHub Pages

1. Open the public GitHub repository.
2. Navigate to Settings.
3. Select Pages.
4. Choose Deploy from a branch.
5. Select the main branch and root directory.
6. Save the configuration and obtain the published website URL.

---

## Meet Team Pineapple

**BRAC University, Bangladesh**

| Name | Role |
|---|---|
| Utshob Kumar Debnath | Team Leader |
| Tasfiqul Islam Tarif | Team Member |
| Alif Elham | Team Member |
| Hasin Hamid Uddin | Team Member |

---

## License

This project is released under the MIT License.

See the `LICENSE` file for details.

---

## Disclaimer

CampusBridge is a competition prototype and not an operational or licensed financial service.

All displayed identities, transactions, lending agreements, verification results and AI recommendations are fictional or simulated.

Proposed interest rates, fees and financial arrangements are hypothetical and subject to market validation, qualified legal review and applicable regulatory approval.

---

### CampusBridge — Student-er pashe Student.

Developed by Team Pineapple for Aethermind 2026.
