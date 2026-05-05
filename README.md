# saas-spend-analytics-engine
Analyzes SaaS usage data to identify underutilization, detect redundancies, and quantify cost-saving opportunities for enterprise IT spend optimization.

SaaS Spend Optimisation Tool
Problem Statement

Organizations increasingly rely on multiple SaaS applications across departments, often leading to fragmented procurement and limited visibility into actual usage. As a result, companies incur significant unnecessary costs due to underutilized licenses and redundant tools performing overlapping functions.

Industry research indicates that 30–50% of SaaS licenses remain unused, leading to substantial financial waste. However, many organizations lack a structured, data-driven approach to identify and eliminate this inefficiency.

This project addresses that gap by providing an analytical solution to detect underutilization, quantify financial waste, and support informed decision-making for SaaS portfolio optimization.

Solution Overview

The SaaS Spend Optimisation Tool analyzes a company’s SaaS inventory and delivers actionable insights to improve cost efficiency.

The solution:

Identifies underutilized tools based on usage thresholds
Detects functional redundancies across tool categories
Quantifies monthly and annual wasted spend
Generates visual insights for quick interpretation
Produces a structured Excel report for business stakeholders
Key Results (Representative Enterprise Dataset)
Metric	Value
Tools Analysed	20
Departments Covered	7
Underutilised Tools Identified	12
Redundant Tool Categories	5
Total Monthly Spend	₹7,23,000
Total Monthly Waste	₹3,94,381
Total Annual Waste	₹47,32,571
Waste Percentage	54.5%

Interpretation:
The analysis indicates that more than half of the SaaS expenditure is potentially avoidable. A focused optimization strategy targeting high-waste tools and redundant categories can significantly reduce overall spend.

Key Business Insights
A small subset of tools contributes disproportionately to total waste, indicating clear prioritization opportunities
Multiple categories contain overlapping tools, suggesting consolidation potential
Underutilization is consistent across departments, pointing to systemic inefficiencies rather than isolated cases

These insights enable IT, Finance, and Procurement teams to make data-driven decisions regarding license optimization, vendor consolidation, and renewal planning.

Methodology
Data Inputs

The tool operates on structured SaaS inventory data, including:

Tool name and category
Monthly cost
Licenses purchased vs. active users
Department ownership
Contract renewal timelines
Core Calculations
Cost per active user
Usage rate per tool
Monthly wasted spend
Annual projected waste
Analytical Logic
Underutilization flagged for tools below a defined usage threshold
Redundancy identified where multiple tools exist within the same functional category
Outputs
Analytical dataset with computed metrics
Three visualizations:
Wasted spend by tool
Usage rate distribution
Department-wise spend allocation
Automated Excel report containing:
Full analysis
Underutilized tools
Redundant tools
Executive summary
Tools and Technologies
Python (Pandas, NumPy)
Matplotlib, Seaborn (data visualization)
OpenPyXL (Excel report generation)
Jupyter Notebook
Business Relevance

This solution is directly applicable to organizations seeking to improve operational efficiency and reduce software expenditure. It supports:

Cost optimization initiatives
Vendor rationalization strategies
Budget planning and forecasting
Renewal decision support

A mid-sized organization implementing such an approach can potentially reduce SaaS costs by 20–40% through targeted optimization.

How to Use
Input SaaS inventory data in the prescribed format
Run the analysis notebook
Review generated outputs (charts and Excel report)
Identify optimization opportunities and take action

The tool is designed to work with internal company data or publicly available datasets structured in a similar format.

Limitations and Future Scope

Current Limitations

Does not account for seasonal or cyclical usage variations
Does not capture untracked (shadow IT) applications
Does not incorporate contractual constraints such as lock-in periods

Planned Enhancements

Renewal alert system based on contract timelines
Integration with identity and access management systems for real-time usage tracking
Interactive dashboard for business users
Advanced optimization recommendations using predictive modeling
Data Disclaimer

This project uses representative data modeled on publicly available SaaS pricing and industry benchmarks. No proprietary or confidential company data has been used.
