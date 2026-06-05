# AI-SNAP-System

Below is a practical application plan for an **AI-assisted SNAP eligibility confirmation system**.

## 1. Product framing

Build this as a **SNAP eligibility screening and caseworker decision-support system**, not as a fully automated approval or denial engine.

SNAP eligibility is state-administered: applicants must apply in the state where they live, and state agencies determine eligibility and issue benefits. USDA also notes that income and resource limits are updated annually, with the current federal eligibility page covering **Oct. 1, 2025 through Sept. 30, 2026**. ([USDA Food and Nutrition Service][1])

Because this affects access to food assistance, the system should follow high-risk AI safeguards: human review, clear explanations, appeals support, privacy protection, and bias monitoring. NIST’s AI Risk Management Framework emphasizes trustworthy AI characteristics such as validity, reliability, safety, accountability, transparency, explainability, privacy, and fairness. ([NIST][2])

## 2. Core goal

Help users and caseworkers determine whether a household is **likely eligible, needs more information, or likely ineligible** for SNAP based on:

Household size, state of residence, income, resources, allowable deductions, elderly or disabled household members, student/work-status rules, citizenship or eligible immigration status, and uploaded verification documents.

The system should generate a **recommendation with reasons**, not a final irreversible decision.

## 3. Main users

**Applicants:** complete eligibility questionnaire, upload documents, see missing items, receive plain-language explanations.

**Caseworkers:** review AI-assisted eligibility summary, verify documents, override recommendations, request more information, approve or deny according to official rules.

**Administrators:** manage state-specific rules, audit decisions, monitor model quality, update policy logic.

## 4. Key modules

### A. Guided intake

Collect:

* State and county
* Household members
* Ages, disability, elderly status
* Income sources and frequency
* Rent, mortgage, utilities, childcare, child support, medical expenses
* Bank accounts and countable resources where applicable
* Student status
* Work status and exemptions
* Immigration/citizenship eligibility indicators
* Existing benefits such as SSI, TANF, Medicaid, or housing assistance

The app should use dynamic questioning. For example, if a household includes someone age 60+ or disabled, ask the special deduction and resource questions that apply to those households.

### B. Rules engine

Use a deterministic rules engine for eligibility calculations.

Do **not** let a machine-learning model invent eligibility logic. SNAP rules are policy-driven and state-specific. The AI can help interpret documents and guide users, but the eligibility decision should come from a versioned rules engine tied to official federal and state policy.

Recommended approach:

* `FederalRuleset`
* `StateRuleset`
* `HouseholdProfile`
* `IncomeCalculator`
* `DeductionCalculator`
* `ResourceTest`
* `WorkRequirementEvaluator`
* `EligibilityDecision`
* `BenefitEstimate`

Every rule should have:

* Rule name
* Jurisdiction
* Effective date
* Expiration date
* Source citation
* Test cases
* Change history

### C. Document AI

Use AI for document handling:

* OCR for pay stubs, rent receipts, utility bills, IDs, medical bills
* Document classification
* Field extraction
* Pay frequency detection
* Income normalization
* Missing document detection
* Fraud or inconsistency flags for human review

Example outputs:

* “Uploaded pay stub appears to show gross pay of $520 weekly.”
* “Rent amount could not be read confidently.”
* “Utility bill is older than 90 days.”
* “Income entered by user differs from document by more than threshold.”

The system should never say “fraud confirmed.” It should say “requires review.”

### D. Eligibility explanation engine

Generate plain-language explanations:

* “Your household may qualify because your reported income appears below the limit for your household size.”
* “More information is needed because your rent document is unreadable.”
* “You may have special rules because your household includes a disabled member.”
* “This is not a final decision. Your state SNAP agency makes the official determination.”

USDA says applicants must contact their local SNAP office to apply and for case-specific questions; FNS does not process applications. ([USDA Food and Nutrition Service][3])

## 5. AI components

Use AI in limited, auditable ways:

| AI feature                     |                                                   Purpose | Risk level |        Human review required? |
| ------------------------------ | --------------------------------------------------------: | ---------: | ----------------------------: |
| Chat assistant                 |          Explain questions and help users complete intake |     Medium | For case-specific conclusions |
| OCR/document extraction        |                                   Read uploaded documents |       High |                           Yes |
| Policy Q&A                     | Retrieve official rules from state/federal policy manuals |       High |                           Yes |
| Inconsistency detection        |          Flag mismatches between user input and documents |       High |                           Yes |
| Eligibility summary generation |                           Summarize facts for caseworkers |       High |                           Yes |
| Final eligibility decision     |           Should be deterministic rules + human authority |  Very high |                           Yes |

## 6. Recommended workflow

1. User creates account and chooses state.

2. System explains privacy, consent, and that this is not a final approval.

3. User completes guided questionnaire.

4. User uploads verification documents.

5. Document AI extracts fields with confidence scores.

6. Rules engine calculates likely eligibility.

7. System shows one of three statuses:

   **Likely eligible**
   **More information needed**
   **Likely not eligible based on current inputs**

8. Caseworker reviews all inputs, documents, AI flags, and rule explanation.

9. Caseworker makes final determination or requests more information.

10. User receives notice, explanation, and next steps.

11. System stores full audit trail.

## 7. System architecture

**Frontend**

* Applicant web/mobile app
* Caseworker dashboard
* Admin rules-management console

**Backend services**

* Identity and access management
* Intake API
* Document upload service
* OCR/document AI service
* Eligibility rules engine
* Explanation service
* Notification service
* Audit logging service
* Reporting and quality-control service

**Data stores**

* Applicant profile database
* Document metadata store
* Encrypted document storage
* Rules database
* Decision/audit log database
* Model monitoring database

**AI layer**

* OCR model
* Document classifier
* Field extraction model
* Retrieval-augmented policy assistant
* Risk/inconsistency scoring model
* Explanation generator

**Important:** keep rules and AI separate. The rules engine should be authoritative; AI should assist.

## 8. Data model sketch

Core entities:

```text
User
Household
HouseholdMember
IncomeSource
Expense
Resource
Document
ExtractedDocumentField
EligibilityCase
EligibilityRule
RuleEvaluation
EligibilityRecommendation
CaseworkerReview
Notice
AuditLog
```

Example `EligibilityRecommendation`:

```json
{
  "status": "MORE_INFORMATION_NEEDED",
  "confidence": "MEDIUM",
  "reasons": [
    "Reported income requires verification",
    "Rent document was uploaded but amount could not be extracted confidently"
  ],
  "missing_items": [
    "Most recent pay stub",
    "Readable rent statement"
  ],
  "human_review_required": true
}
```

## 9. Safeguards and compliance controls

This system should include:

* Human review before denial or termination
* Clear notice that AI is being used
* Plain-language explanations
* Appeal and correction path
* Manual alternative for users who cannot or do not want to use AI
* Bias testing across race, ethnicity, age, disability, language, household size, and geography
* Accessibility support, including WCAG compliance and multilingual intake
* Data minimization
* Encryption at rest and in transit
* Role-based access control
* Immutable audit logs
* Retention and deletion policies
* Regular policy updates when USDA or state rules change

The White House AI Bill of Rights framework identifies principles relevant here: safe and effective systems, algorithmic discrimination protections, data privacy, notice and explanation, and human alternatives. ([Workforce Bulletin][4])

## 10. MVP scope

For the first version, build:

1. State selection
2. Household intake questionnaire
3. Income and expense calculator
4. Document upload
5. OCR extraction for pay stubs, rent, utility bills, and IDs
6. Rules engine for one pilot state
7. “Likely eligible / more info needed / likely ineligible” recommendation
8. Caseworker dashboard
9. Explanation report
10. Audit logs

Avoid launching with all 50 states. Start with one state, validate, then expand.

## 11. Roadmap

**Phase 1: Discovery and policy mapping**

* Select pilot state
* Map SNAP rules
* Interview applicants and caseworkers
* Define decision boundaries
* Create test household scenarios

**Phase 2: MVP build**

* Intake flow
* Rules engine
* Document upload
* Basic OCR
* Caseworker review dashboard
* Audit trail

**Phase 3: AI enhancement**

* Better document extraction
* Policy assistant for caseworkers
* Missing-document detection
* Multilingual support
* Explainability improvements

**Phase 4: Governance and scaling**

* Bias audits
* State-by-state rules expansion
* Monitoring dashboard
* Appeals workflow
* Integration with state eligibility systems

## 12. Success metrics

Track:

* Application completion rate
* Average time to submit complete application
* Percentage of cases needing follow-up
* OCR extraction accuracy
* Rule calculation accuracy
* Caseworker override rate
* False “likely ineligible” rate
* Appeal rate
* Applicant satisfaction
* Disparity metrics across protected and vulnerable groups
* Time from submission to determination

## 13. Critical design rule

The safest architecture is:

```text
User input + documents
        ↓
AI extraction and assistance
        ↓
Deterministic SNAP rules engine
        ↓
Explainable recommendation
        ↓
Human caseworker review
        ↓
Official eligibility decision
```

Do **not** design the AI as the final authority. Design it as a **screening, verification, and explanation layer** that helps people apply correctly and helps caseworkers review cases faster.

[1]: https://www.fns.usda.gov/snap/recipient/eligibility?utm_source=chatgpt.com "SNAP Eligibility"
[2]: https://www.nist.gov/itl/ai-risk-management-framework?utm_source=chatgpt.com "AI Risk Management Framework | NIST"
[3]: https://www.fns.usda.gov/snap/applicant-participant?utm_source=chatgpt.com "Applicant/Participant"
[4]: https://www.workforcebulletin.com/the-white-house-releases-blueprint-for-an-ai-bill-of-rights-making-automated-systems-work-for-the-american-people?utm_source=chatgpt.com "The White House Releases “Blueprint for an AI Bill of Rights"
