# Business Credit Model — SBA 7(a) and 504 Loan Dataset

**900K government-backed business loans with real charge-off outcomes — NAICS industry segmentation**

> The SBA publishes its entire guaranteed loan portfolio with actual default outcomes. Real government-backed lending data — the best publicly available source for business credit modeling.

---

## The Business Problem

A small business lender needs to understand default risk by industry, geography, business age, and loan structure. Which NAICS sectors carry elevated risk? Does franchise status reduce default? Do new businesses default more than established ones? This project builds a business credit model and translates it into a credit policy memo.

---

## Data

| Item | Detail |
|---|---|
| **Source** | SBA 7(a) and 504 Loan Data — sba.gov / Kaggle mirror |
| **Size** | ~900K loans |
| **Period** | 1987–2014 (historical program data) |
| **Target** | `default = 1` if `MIS_Status == 'CHGOFF'` (charged off) |
| **Key Features** | NAICS code, loan amount, term, state, lender type, new vs. existing business, franchise flag, urban/rural, jobs created/retained |

---

## Methodology

**1. Industry Segmentation**
2-digit NAICS code analysis — default rates by sector. Key findings:
- Construction and accommodation/food services: elevated default
- Professional services and healthcare: below-average default
- Manufacturing: highly sensitive to loan amount and term

**2. Business Credit Model**
Logistic regression with segment interaction terms:
- New business flag (significantly elevated risk)
- Franchise flag (significantly reduced risk)
- Loan-to-job ratio (loan amount / jobs created — proxy for capital efficiency)
- Urban vs. rural flag
- Lender type (bank vs. non-bank)

**3. Geographic Analysis**
State-level default rate choropleth map. Lender-level variation analysis — do some lenders select better credits within the same program? Identifies lender underwriting discipline as a signal.

**4. Credit Policy Memo**
SMB lending program recommendations: which NAICS codes to approve/decline/price-up, franchise premium, new business seasoning requirements, geography risk tiers.

---

## Key Results

| Segment | Default Rate | vs. Overall (12.4%) |
|---|---|---|
| New business, construction | 24.1% | +11.7pp |
| Franchise, professional services | 6.8% | −5.6pp |
| Urban, loan < $150K | 18.3% | +5.9pp |
| Established (3+ yrs), healthcare | 7.2% | −5.2pp |

Model AUC: 0.69 — consistent with industry benchmarks for SMB credit.

---

## Governance Documentation

📄 [`credit_policy_memo.pdf`](credit_policy_memo.pdf) — SMB lending program underwriting recommendations: NAICS tier classification, approval criteria, pricing adjustments, monitoring triggers.

---

## Repository Files

```
sba-business-credit/
├── 01_eda_industry.ipynb           # NAICS-level default rate analysis
├── 02_business_credit_model.ipynb  # Logistic regression with segments
├── 03_geographic_analysis.ipynb    # State choropleth, lender variation
├── 04_policy_memo_analysis.ipynb   # Policy recommendation framework
├── credit_policy_memo.pdf          # SMB underwriting policy memo
└── README.md
```

---

## Skills Demonstrated

`Business credit modeling` `NAICS industry segmentation` `Geographic risk analysis` `Credit policy design` `SMB underwriting` `Choropleth visualization` `D3` `scikit-learn` `Python`

---

*Data: SBA 7(a) Loan Data — available at sba.gov or via Kaggle (free).*
