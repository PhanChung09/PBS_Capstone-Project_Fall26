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
## 5. PBS Utah Donor Prediction Findings

### a. Business Context & Target Definition

• Objective: Offset an estimated $230,000 annual revenue loss (stemming from the January 2026 termination of federal CPB funding) by identifying mid-tier donor prospects.
• Modeling Unit & Target: One constituent per fiscal year (constituent_id, observation_fiscal_year). The target (target_next_fy_1200) flags whether a donor's next-year total recognition giving falls into the mid-tier band of $1,200 to <$25,000.
• Severe Class Imbalance: Across 161,432 eligible constituent-year observations (FY2021–FY2025), only 480 donor-years (~0.30%) crossed into the target band in the following year.

### b. Data Inventory, Quality & Join Audit

• Dataset Scale & Coverage: Seven source tables covering 196,167 constituents, 1.72M Unite payments (FY2021–FY2026), 1.20M legacy gifts (1983–2020), 4,145 soft credits, 29,249 campaign codes, 4,000 cultivation assignments (FY2022–FY2025), and 8 officer portfolios.
• Key Data Hygiene Findings:
	• Soft-Credit Duplicates: Identified 79 exact duplicate rows (all tied to SYN-ORPHAN), which are deduplicated and excluded from constituent-level aggregations.
	• Unmatched Keys: Found 33,733 Unite payment rows without matching constituent IDs, 1,225 unmatched Unite marketing codes, and 100% unmatched legacy source codes against campaign_codes.csv.
	• 100% Null Fields: Several UofU fields (UofU Degree Info, Latest UofU Degree Year, UofU Employment Status) and legacy columns (program, county, premium_1..6, constituent_id_3..7) are completely empty in the synthetic extract.
	• Domain Validity: Zero impossible values were found (all ages 0–120, no negative payment/soft-credit amounts, and all dates valid).

### c. Donor Giving & Engagement Patterns

• Extreme Right-Skew: Roughly 95% of transactions are under $100 with a consistent $6.00 median payment (and $60.00 median annual recognition), driven heavily by recurring monthly donors (~68%–78% recurring pattern rate, ~1.47M monthly payments vs. ~249k annual payments).
• Direct vs. Soft-Credit Split: Direct payments account for 92% ($19.65M) of combined recognition giving, while soft credits represent 8% ($1.80M) across 3,953 unique credits—making soft-credit recipients a high-signal subgroup for crossing the $1,200 threshold.
• Channel Performance: Legacy ($11.89M), Miscellaneous ($5.35M), and Digital ($2.06M) drive the highest payment volumes.
• Cultivation Distribution: Each of the 8 portfolios received 125 assignments per year (75% contacted, 25% holdout), with program adoption rolling out sequentially across portfolios from FY2023 to FY2025.

### d.Leakage Controls & Validation Design

• Strict Leakage Prevention: Quarantined current constituent snapshot fields (age, sustainer status, major-donor class), post-treatment cultivation flags (selected, contacted, holdout, program_adopted), raw IDs, and unpivoted household columns (constituent_id_1..7).
• Chronological & Household-Grouped Split: Trained on FY2021–FY2024 (128,458 rows; 53,996 donors) using 5-fold stratified group cross-validation that keeps spouses (Spouse Constituent ID) in the same fold, and held out FY2025 (32,974 rows; 119 positives) to evaluate FY2026 outcomes.

### e. Baseline Model Comparison & FY2025 Holdout Results

• 5-Fold CV Model Comparison:
	• Logistic Regression (Selected Best Model): Mean ROC AUC = 0.9543, Mean Average Precision = 0.3675, Brier Score = 0.0389.
	• Gradient Boosting: Mean ROC AUC = 0.9520, Mean Average Precision = 0.3652, Brier Score = 0.0022 (best probability calibration).
	• Random Forest: Mean ROC AUC = 0.9327, Mean Average Precision = 0.2815, Brier Score = 0.0129.
• FY2025 Holdout Performance (Logistic Regression):
	• Achieved 0.9490 ROC AUC and 0.3703 Average Precision.
	• At a 0.50 probability cutoff, the model captures 91.6% of true mid-tier prospects (Recall) with 3.5% Precision (flagging 3,119 donors out of 32,974), demonstrating strong ranking ability alongside a clear need for threshold tuning and probability calibration before outreach deployment.


