# PBS Donor Prediction
## Business Problem 
PBS Utah relies on donor support to help fund its programming and community services, but fundraising resources are limited. Historically, the Corporation for Public Broadcasting (CPB) was a private non-profit established by the US Federal government to promote the growth and adoption of non-commercial broadcasting in the country. In January 2026, an executive order that US President Trump signed ceased funding for the corporation. This resulted in a severe shortfall for the PBS affiliates around the country as they received large sums of funding from the CPB. PBS Utah is one of the afflicted affiliates losing on average ~$230,000 in annual funding.

To offset an annual $230,000 revenue loss resulting from the termination of federal Corporation for Public Broadcasting (CPB) funding, PBS Utah must optimize its fundraising strategy. While the station maintains strong streams of small individual gifts and major donations ($25,000+) via its University of Utah partnership, it struggles to identify and engage mid-tier prospects . To bridge this critical gap, PBS Utah aims to leverage its historical constituent data including giving history, campaign participation, and engagement scoresto build a systematic prospect-prioritization framework.
## 2. Exploration Data AnalysisPlan 
### Purpose
This plan describes the exploratory analysis for the synthetic PBS Utah donor prediction data. The goal is to understand data quality, table grain, donor behavior, recognition credit, campaign patterns, and cultivation assignments before building features or models.
The primary analytical unit is one constituent in one fiscal year. The source files must be explored at their native grain first so that payment rows, household links, and soft-credit duplicates are not mistaken for independent donors or gifts.
Questions to answer
What is the row grain and coverage period of each table?
Are identifiers unique where the dictionaries say they should be?
How complete are the documented joins between constituents, payments, campaigns, soft credits, and cultivation assignments?
How are giving amount, frequency, recency, and recurring behavior distributed across donors and fiscal years?
How much recognition giving comes from direct payments versus soft credits?
Which campaign and solicitation channels are associated with payment activity?
How are selection, contact, holdout, and program adoption distributed across portfolios and fiscal years?
Which fields are snapshots, post-treatment variables, or otherwise unsafe as historical predictors?
Are there patterns that could create target leakage or double counting?

### EDA notebook 
