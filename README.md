# PBS Donor Prediction
## 1. Business Problem 
PBS Utah relies on donor support to help fund its programming and community services, but fundraising resources are limited. Historically, the Corporation for Public Broadcasting (CPB) was a private non-profit established by the US Federal government to promote the growth and adoption of non-commercial broadcasting in the country. In January 2026, an executive order that US President Trump signed ceased funding for the corporation. This resulted in a severe shortfall for the PBS affiliates around the country as they received large sums of funding from the CPB. PBS Utah is one of the afflicted affiliates losing on average ~$230,000 in annual funding.

To offset an annual $230,000 revenue loss resulting from the termination of federal Corporation for Public Broadcasting (CPB) funding, PBS Utah must optimize its fundraising strategy. While the station maintains strong streams of small individual gifts and major donations ($25,000+) via its University of Utah partnership, it struggles to identify and engage mid-tier prospects . To bridge this critical gap, PBS Utah aims to leverage its historical constituent data including giving history, campaign participation, and engagement scoresto build a systematic prospect-prioritization framework.
## 2. Exploration Data Analysis Plan 
### Purpose
This plan describes the exploratory analysis for the synthetic PBS Utah donor prediction data. The goal is to understand data quality, table grain, donor behavior, recognition credit, campaign patterns, and cultivation assignments before building features or models.
The primary analytical unit is one constituent in one fiscal year. The source files must be explored at their native grain first so that payment rows, household links, and soft-credit duplicates are not mistaken for independent donors or gifts.

### [EDA notebook](https://github.com/PhanChung09/PBS_Capstone-Project_Fall26/blob/main/EDA_PhanC.ipynb)

## 3. Feature Engineering 

Feature Engineering Plan Summary: Donor Prediction ($1,200 Threshold)

**1. Modeling Grain & Target Definition**

• Modeling Unit: One row per constituent per observation fiscal year: (constituent_id, observation_fiscal_year).
• Target Variable (target_next_fy_1200): Binary indicator (1 if total recognition-credit giving in fiscal year Y+1 ≥ $1,200, 0 otherwise).
• Recognition vs. Revenue Rule: Recognition-credit giving combines positive direct payments (where the constituent is the payer) and deduplicated positive soft credits. Revenue features strictly use direct payments only.
• Point-in-Time Cutoff: All features are engineered strictly using historical activity available on or before fiscal year Y (≤ Y).

**2. Lookback Windows**

Features are aggregated across four temporal horizons to capture different behavioral signals:
• Prior Fiscal Year (1y): Recent giving and recency.
• Trailing 2 Fiscal Years (2y): Short-term retention and giving momentum.
• Trailing 3 Fiscal Years (3y): Giving stability and repeat behavior.
• All Prior Years (Lifetime): Historical tenure and first/last gift activity.

**3. Core Feature Families**

• Direct Payment Behavior (unite_payments.csv, team_approach_legacy_payments.csv):
	• Volume & Frequency: Annual/multi-year direct amounts (direct_amount_1y, 3y), payment counts, and active giving years.
	• Recency & Distribution: Months/fiscal years since last gift, alongside mean, median, and max gift amounts.
	• Trends & Continuity: Year-over-year amount changes, 3-year slopes, recurring vs. one-time payment counts, and binary retention flags (gave_prior_fy, gave_2_of_prior_3_fy).
• Recognition & Soft-Credit Behavior (soft_credits.csv):
	• Separate soft-credit totals (soft_credit_amount_1y, 3y, lifetime), active soft-credit years, historical indicator flags, and soft-credit share of total recognition giving.
• Campaign & Solicitation History (campaign_codes.csv):
	• Historical aggregates replacing high-cardinality raw codes: solicitation counts, response rates/amounts by communication channel, campaign/gift types, activity types, and distinct campaign counts.
• Constituent Attributes (constituents_w_memberships.csv):
	• Demographics (age, gender, marital status, state), giving groups, donor class, sustainer/legacy-circle status, and lifetime fundraising metrics—filtered strictly to values known at the historical decision cutoff.
• Cultivation & Portfolio Context (cultivation.csv, officer_portfolios.csv):
	• Pre-treatment program context including portfolio capacity, years_since_rollout, portfolio utilization, and selection/program-adoption interactions (quarantining post-selection fields like contacted and holdout during propensity modeling).

**4. Data Hygiene, Leakage Controls & Preprocessing** 

• Strict Leakage Prevention: Exclude all Y+1 transactions/outcomes, raw IDs (payment_id, officer_id, raw Constituent ID), SYN-ORPHAN hard-credit placeholders, and current-snapshot fields applied retroactively to past years.
• Missingness & Transformations: Retain explicit missingness flags for unavailable values (reserving 0 only for confirmed absence within an active window). Evaluate log-transformations or winsorization on skewed dollar features, and fit all categorical encoders and numeric scalers strictly on training folds.
• Validation Grouping: Use time-based or donor-grouped splits keeping spouses (Spouse Constituent ID) in the same partition to prevent cross-split leakage.
Would you like me to adapt this summary into GitHub Markdown (matching the a, b, c bullet style you used for your Ames Housing project), a slide deck outline, or SQL/Python feature pipeline templates?

