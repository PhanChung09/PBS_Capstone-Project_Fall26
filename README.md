# PBS Donor Prediction
## Business Problem 
PBS Utah relies on donor support to help fund its programming and community services, but fundraising resources are limited. Historically, the Corporation for Public Broadcasting (CPB) was a private non-profit established by the US Federal government to promote the growth and adoption of non-commercial broadcasting in the country. In January 2026, an executive order that US President Trump signed ceased funding for the corporation. This resulted in a severe shortfall for the PBS affiliates around the country as they received large sums of funding from the CPB. PBS Utah is one of the afflicted affiliates losing on average ~$230,000 in annual funding.

To offset an annual $230,000 revenue loss resulting from the termination of federal Corporation for Public Broadcasting (CPB) funding, PBS Utah must optimize its fundraising strategy. While the station maintains strong streams of small individual gifts and major donations ($25,000+) via its University of Utah partnership, it struggles to identify and engage mid-tier prospects . To bridge this critical gap, PBS Utah aims to leverage its historical constituent data including giving history, campaign participation, and engagement scoresto build a systematic prospect-prioritization framework.
## 2. Exploration Data Analysis Plan 
### Purpose
This plan describes the exploratory analysis for the synthetic PBS Utah donor prediction data. The goal is to understand data quality, table grain, donor behavior, recognition credit, campaign patterns, and cultivation assignments before building features or models.
The primary analytical unit is one constituent in one fiscal year. The source files must be explored at their native grain first so that payment rows, household links, and soft-credit duplicates are not mistaken for independent donors or gifts.

### [EDA notebook](https://github.com/PhanChung09/PBS_Capstone-Project_Fall26/blob/main/EDA_PhanC.ipynb)

## 3. Feature Engineering 
### Purpose 
The proposes a feature set for predicting whether a constituent will cross the synthetic
$1,200
annualgiving threshold in a future fiscal year. It is a feature specification, not a report of measured modelimportance. Because the release is synthetic, model effects should be interpreted as properties of the datagenerator rather than conclusions about PBS Utah donors.
Modeling unit and target
The recommended modeling row is one constituent in one fiscal year:
(constituent_id, observation_fiscal_year)
Features are calculated from information available on or before the observation cutoff. The target is calculatedfor the following fiscal year:
target_next_fy_1200 = 1 if recognition-credit giving in the next fiscal year >= 1200 0 otherwise
Recognition-credit giving includes:
positive direct payments where the constituent is the payer; and
positive soft credits assigned to the constituent.
Remove exact duplicate soft-credit rows before aggregation. Soft credits are recognition, not additionalrevenue: revenue features must use payments only. The recognition rule should remain configurable for lateruse with production data.
Feature timing
For an observation in fiscal year
Y
, use payment and soft-credit activity from fiscal years
<= Y
only. A practicalfeature window is:
Window
Suggested use
Prior fiscal year
Recent giving and recency
Trailing 2 fiscal years
Short-term retention and momentum
Trailing 3 fiscal years
Stability and repeat behavior
All available prior years
Lifetime history and first/last activity
feature_report.md 2026-10-03
1 / 5
Do not use the next fiscal year's payments, soft credits, campaign activity, or outcome-derived fields aspredictors. All joins and aggregations should be performed before the target year is attached.
Feature catalog
1. Direct payment behavior
Source:
unite_payments.csv
and linked legacy payments from
team_approach_legacy_payments.csv
.
Aggregate at constituent and fiscal-year grain before joining to the modeling table. Recommended featuresinclude:
Featurefamily
Example features
Notes
Annualamount
direct_amount_fy
,
direct_amount_1y
,
direct_amount_3y
Payments only; useful forrevenue analysis
Gift count
payment_count_1y
,
payment_count_3y
Count payment records, notdonor-year rows
Givingfrequency
active_giving_years_3y
,
active_giving_years_all_time
Number of years with positivegiving
Recency
months_since_last_payment
,
fiscal_years_since_last_gift
Calculated at the observationcutoff
Typical gift
mean_payment_amount
,
median_payment_amount
,
max_payment_amount
Use robust summaries whereoutliers matter
Trend
amount_change_vs_prior_fy
,
amount_slope_3y
Require sufficient history;retain missingness indicators
Gift pattern
recurring_payment_count
,
one_time_payment_count
,
payment_frequency_mode
Use Unite gift and paymentfields where available
Retention
gave_prior_fy
,
gave_2_of_prior_3_fy
Binary indicators for recentcontinuity
Recurring gifts create many payment rows. These features must not be used as if each payment rowrepresented an independent donor.
2. Recognition and soft-credit behavior
Source:
soft_credits.csv
, joined through
Soft Credit Constituent ID
.
Recommended features include:
soft_credit_amount_1y
,
soft_credit_amount_3y
, and lifetime soft-credit amount;
soft_credit_count_1y
and number of active soft-credit years;
has_soft_credit_history
; and
soft_credit_share_of_recognition_1y
, defined only when total recognition giving is positive.
feature_report.md 2026-10-03
2 / 5
Keep direct payment and soft-credit amounts separate as well as combined. This allows the model and lateranalysis to distinguish payer behavior from recognized organization-gift behavior.
Do not use
Hard Credit Org ID
as a constituent join key. In the synthetic release, unmatched recipients use
SYN-ORPHAN
; those rows should not become a constituent feature.
3. Campaign and solicitation behavior
Source:
campaign_codes.csv
, joined to Unite
marketing_code
or legacy
source_code
.
Create historical aggregates rather than passing high-cardinality raw codes directly to a small model.Candidate features include:
Feature family
Example features
Channel
Number and amount by
Communication Method
Solicitation
Solicitation count, response amount, and response rate
Campaign type
Counts or amounts by
Campaign Type
and
Gift Type
Activity
Counts by
Activity
and
Activity Type
Engagement
Number of distinct campaigns and active campaign years
Recent response
Amount from campaigns in the prior fiscal year
Campaign descriptors are lookup attributes, not evidence that a donor gave. Keep unmatched codes andrepresent missing lookup values explicitly.
4. Constituent attributes
Source:
constituents_w_memberships.csv
.
Candidate features include:
annual giving group and primary constituent type;
age, gender, marital status, and state;
PBS Utah major-donor class and sustainer status;
PBS Utah legacy-circle indicator;
lifetime University of Utah fundraising and previous-fiscal-year cash; and
constituent type indicators.
These fields are mostly current snapshots. Age, sustainer status, major-donor class, and similar fields must notautomatically be treated as historical values. For a model intended to reproduce a past decision, include onlyvalues that would have been known at that decision date. Blank nullable values mean unavailable, not zero.
University degree, employment, and university-wide legacy fields are not modeled in this synthetic release. Donot interpret their blanks as evidence that the attribute is absent.
5. Cultivation and portfolio features
Source:
cultivation.csv
and
officer_portfolios.csv
.
feature_report.md 2026-10-03
3 / 5
These fields describe the synthetic cultivation assignment at donor-year grain:
Feature
Use
selected
Whether the donor was selected for possible cultivation
contacted
Whether a selected donor was assigned contact rather than holdout
holdout
Whether a selected donor was withheld from contact
program_adopted
Whether the donor's portfolio had adopted the program
capacity
Annual selection capacity of the assigned portfolio
rollout_fy
Portfolio program rollout year
Use these as treatment or evaluation variables only when their timing matches the modeling question. Theyshould not be used as ordinary pre-treatment predictors when estimating the effect of cultivation. Inparticular,
contacted
and
holdout
are post-selection assignment fields.
Useful derived fields include
years_since_rollout
, portfolio utilization, and the interaction betweenprogram adoption and selection, provided they are constructed using information available at the observationcutoff.
Exclusions and leakage controls
Exclude or quarantine the following from a pre-outcome feature table:
next-fiscal-year payments, soft credits, campaign responses, or labels;
current snapshot fields used to describe an earlier historical year;
target_next_fy_1200
and any direct transformation of it;
post-selection treatment fields when the goal is propensity or response prediction;
raw identifiers such as
payment_id
,
ta_account_id
,
Credit ID
, and
officer_id
;
raw
Constituent ID
as a predictive numeric value; and
unpivoted legacy constituent IDs when that would duplicate one gift's amount.
Spouse Constituent ID
is useful for grouping records during validation, but it should not be treated as anumeric predictor. Keep spouses in the same train or test partition.
Missingness and transformations
Preserve missingness indicators for meaningful unavailable values.
Use zero only when zero means confirmed absence, such as no qualifying payment in a definedlookback window after the donor population has been established.
Log-transform or winsorize heavily skewed dollar features only after checking the effect oninterpretability.
Encode categorical values using a method appropriate to the model and fit encoders on training dataonly.
Standardize numeric features only when required by the chosen estimator.
Validation plan
feature_report.md 2026-10-03
4 / 5
Use a time-based split or a donor-grouped split. A donor's payment history and their spouse's history mustnot be distributed across train and test in a way that exposes future behavior. Never split individual paymentrows randomly.
Report performance by fiscal year and by useful subgroups such as prior giving status, soft-credit history, andcultivation assignment. Compare at least:
1.
a baseline using recent giving only;
2.
a behavior model adding payment, legacy, and soft-credit history;
3.
a full model adding constituent, campaign, and cultivation features.
Feature importance should be reported as model-specific association, not causal effect. The syntheticgenerator controls which predictors matter, and the release documentation warns that effect sizes are not PBSUtah's.
Reproducibility checklist
Record the observation fiscal year and cutoff date for every feature row.
Record row counts and amounts removed by each cleaning rule, by table and fiscal year.
Deduplicate exact soft-credit rows before recognition aggregation.
Preserve the original payment grain until gift-level aggregation is complete.
Keep the recognition-credit and revenue calculations separate.
Save the feature definitions, lookback windows, and split assignments with each model run.
featu
