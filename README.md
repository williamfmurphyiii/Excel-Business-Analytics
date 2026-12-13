
# Excel Business Analytics

## Project Overview

This repository contains a growing collection of Microsoft Excel projects demonstrating applied business analytics, statistical modeling, mathematical optimization, dashboard development, and quantitative decision-making.

The projects address practical business problems across manufacturing, sales, operations management, workforce scheduling, and market analysis. Each workbook demonstrates the application of Excel's analytical capabilities to transform data into meaningful insights and support evidence-based business decisions.

## Project Portfolio

| Project | Primary Focus | Key Excel Skills |
|---|---|---|
| Manufacturing Sales Analytics Dashboard | Sales performance and business intelligence | PivotTables, PivotCharts, slicers, interactive dashboards |
| Production, Inventory, and Workforce Optimization | Operations research and cost optimization | Solver, SUMPRODUCT, SEQUENCE, mathematical programming |
| Pickup Truck Pricing Statistical Analysis | Statistical modeling and market analysis | Regression, ANOVA, hypothesis testing, descriptive statistics |

## 1. Manufacturing Sales Analytics Dashboard

**Workbook:** `Manufacturing-Sales-Analytics-Dashboard.xlsx`

### Overview

An interactive Excel dashboard developed to evaluate manufacturing sales performance across geographic divisions, customer categories, markets, product lines, and reporting periods.

The workbook transforms detailed sales records into aggregated reports and visualizations that support business performance analysis.

### Dashboard Overview

![Manufacturing Sales Analytics Dashboard](screenshots/manufacturing_sales_dashboard.png)

The dashboard consolidates multiple sales performance metrics and visualizations into a centralized reporting interface, enabling users to explore business performance across multiple dimensions.

### Interactive Filtering

![Filtered Manufacturing Sales Dashboard](screenshots/manufacturing_sales_filtered.png)

The dashboard incorporates slicers and interactive filtering, allowing users to dynamically adjust reporting selections and investigate specific segments of the underlying sales data.

### Analytical Objectives

- Evaluate sales revenue across geographic divisions.
- Identify high-performing markets and customer categories.
- Analyze revenue trends across reporting periods.
- Compare product line performance.
- Investigate differences in regional sales performance.
- Consolidate multiple analytical perspectives into an interactive dashboard.
- Enable dynamic exploration through interactive filtering.

### Excel Skills Demonstrated

- PivotTables
- PivotCharts
- Interactive dashboard development
- Slicers and data filtering
- Time-based data aggregation
- Sales performance analysis
- Geographic segmentation
- Product and market analysis
- Data visualization
- Business intelligence

### Business Applications

The analytical techniques demonstrated in this project can support sales strategy, performance reporting, market segmentation, product portfolio evaluation, and management decision-making.

---

## 2. Production, Inventory, and Workforce Optimization

**Workbook:** `Production-Inventory-and-Workforce-Optimization.xlsx`

### Overview

A collection of mathematical optimization models developed using Microsoft Excel Solver to address operational planning, resource allocation, production scheduling, inventory management, and workforce scheduling problems.

The models translate business requirements into mathematical objective functions, decision variables, and constraints to identify solutions under specified operational conditions.

### Optimization Scenarios

| Scenario | Analytical Objective |
|---|---|
| Product Mix Optimization | Determine a production mix that maximizes profitability subject to resource constraints |
| Production and Inventory Planning | Balance customer demand, regular production, overtime production, subcontracting, and inventory considerations |
| Resource Allocation | Determine an appropriate product mix given limited resource availability |
| Full-Time Workforce Scheduling | Minimize staffing costs while meeting hourly staffing requirements using full-time employees |
| Mixed Workforce Scheduling | Evaluate staffing costs and requirements using a combination of full-time and part-time employees |

### Product Mix Optimization

![Product Mix Optimization](screenshots/product_mix_optimization.png)

This model demonstrates the formulation of a profit maximization problem using decision variables, resource constraints, and an objective function.

Excel Solver determines an appropriate production mix based on the specified business requirements and available resources.

### Production and Inventory Planning

![Production and Inventory Optimization](screenshots/production_inventory_optimization.png)

This model evaluates production and inventory decisions across a six-week planning horizon.

The optimization incorporates multiple operational considerations, including production capacity, customer demand, inventory levels, and production-related costs.

The model demonstrates how mathematical programming can support coordinated operational planning across multiple reporting periods.

### Resource Allocation and Sensitivity Analysis

![Optimization Sensitivity Analysis](screenshots/optimization_sensitivity_analysis.png)

The resource allocation model demonstrates how limited resources can be allocated among competing production requirements.

Sensitivity analysis provides additional insight into the optimization results, including how changes in model parameters or resource availability may influence the optimal solution.

The analysis demonstrates the interpretation of optimization outputs beyond the initial objective function value.

### Excel Solver Configuration

![Excel Solver Configuration](screenshots/solver_configuration.png)

The Solver Parameters window demonstrates the configuration of a mathematical optimization model within Microsoft Excel.

The configuration illustrates several fundamental components of spreadsheet-based optimization:

- Objective function
- Optimization direction
- Decision variable cells
- Operational constraints
- Mathematical solving method

This demonstrates the implementation of mathematical programming models rather than solely the presentation of calculated results.

### Workforce Scheduling

The workbook also includes workforce scheduling models designed to minimize labor costs while satisfying hourly staffing requirements.

Separate scenarios evaluate staffing arrangements involving full-time employees and combinations of full-time and part-time employees.

These models demonstrate the application of mathematical optimization to staffing decisions, labor cost management, and operational resource allocation.

### Analytical Methodology

1. Define the business problem and optimization objective.
2. Identify the relevant decision variables.
3. Translate operational requirements into mathematical constraints.
4. Develop spreadsheet-based objective functions and constraint calculations.
5. Configure and execute Excel Solver.
6. Evaluate model outputs against business requirements.
7. Compare alternative operational scenarios.
8. Interpret sensitivity analysis results where applicable.

### Excel Skills Demonstrated

- Microsoft Excel Solver
- Linear programming
- Integer programming
- Mathematical optimization
- Sensitivity analysis
- SUMPRODUCT
- SEQUENCE
- Dynamic array formulas
- Absolute and relative cell references
- Constraint modeling
- Objective function development
- Scenario analysis
- Cost minimization
- Profit maximization
- Multi-period planning

### Business Applications

These models demonstrate quantitative techniques applicable to:

- Supply chain management
- Manufacturing
- Production planning
- Inventory management
- Workforce management
- Operations research
- Resource allocation
- Business process optimization
- Operational cost reduction

---

## 3. Pickup Truck Pricing Statistical Analysis

**Workbook:** `Pickup-Truck-Pricing-Statistical-Analysis.xlsx`

### Overview

A statistical analysis of pickup truck asking prices, examining relationships between vehicle characteristics and market pricing.

The project applies descriptive and inferential statistical methods to investigate price differences across vehicle models and evaluate factors associated with vehicle asking prices.

### Price Distribution Analysis

![Vehicle Pricing Distribution](screenshots/vehicle_pricing_distribution.png)

Histogram analysis was used to examine the distribution of vehicle asking prices.

Distribution analysis provides an initial understanding of the underlying data, including price variability, concentration, and potential distributional characteristics relevant to subsequent statistical analysis.

### Regression Analysis

![Vehicle Pricing Regression Analysis](screenshots/vehicle_pricing_regression.png)

Regression analysis was performed to investigate the relationship between vehicle mileage and asking price.

The statistical output includes regression performance metrics, estimated coefficients, statistical significance measures, and confidence intervals.

The regression model achieved an R-squared value of approximately 0.553, indicating that the model accounted for approximately 55.3% of the observed variation in asking prices within the analyzed dataset.

### Analysis of Variance (ANOVA)

![Vehicle Pricing ANOVA](screenshots/vehicle_pricing_anova.png)

Analysis of variance was conducted to evaluate whether differences in average asking prices across pickup truck models were statistically significant.

The analysis demonstrates the application of inferential statistics to comparative market research and pricing analysis.

### Analytical Objectives

- Evaluate the distribution of vehicle asking prices.
- Compare pricing across pickup truck models.
- Investigate relationships between mileage and asking prices.
- Determine whether observed price differences are statistically significant.
- Develop a regression model to explain variation in vehicle pricing.
- Evaluate statistical significance and uncertainty.
- Communicate statistical findings through structured analytical outputs.

### Statistical Methods

| Method | Purpose |
|---|---|
| Descriptive Statistics | Summarize central tendency, variability, and price distributions |
| Histogram Analysis | Visualize the distribution of asking prices |
| Analysis of Variance (ANOVA) | Evaluate differences in mean prices across vehicle models |
| Regression Analysis | Investigate relationships between vehicle mileage and asking prices |
| Two-Sample t-Test | Evaluate differences in average prices between selected vehicle models |
| Confidence Intervals | Assess uncertainty surrounding statistical estimates |

### Excel Skills Demonstrated

- Excel Analysis ToolPak
- Regression analysis
- Analysis of variance (ANOVA)
- Hypothesis testing
- Two-sample t-tests
- Descriptive statistics
- Confidence intervals
- Histogram development
- Statistical interpretation
- Quantitative market analysis

### Business Applications

The statistical techniques demonstrated in this project can be applied to market research, pricing strategy, financial analysis, product evaluation, forecasting, and evidence-based business decision-making.

The findings should not be interpreted as causal conclusions or current vehicle pricing estimates.

---

## Technical Skills Demonstrated

### Microsoft Excel

- Spreadsheet formulas and calculations
- PivotTables and PivotCharts
- Interactive dashboards
- Slicers and filtering
- Dynamic array formulas
- SUMPRODUCT
- SEQUENCE
- Excel Solver
- Excel Analysis ToolPak
- Data aggregation
- Spreadsheet-based analytical modeling
- Data visualization

### Statistical Analysis

- Descriptive statistics
- Inferential statistics
- Regression analysis
- Analysis of variance
- Hypothesis testing
- Confidence intervals
- Distribution analysis
- Statistical significance testing
- Statistical interpretation

### Business Analytics

- Sales analytics
- Market analysis
- Performance reporting
- Business intelligence
- Geographic segmentation
- Pricing analysis
- Quantitative decision-making
- Scenario analysis
- Data storytelling

### Operations Research

- Linear programming
- Integer programming
- Resource allocation
- Production planning
- Inventory management
- Workforce scheduling
- Cost optimization
- Profit optimization
- Mathematical modeling
- Sensitivity analysis

## Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Spreadsheet modeling and business analytics |
| Excel Solver | Mathematical optimization and decision modeling |
| Excel Analysis ToolPak | Statistical analysis and hypothesis testing |
| PivotTables | Data aggregation and multidimensional reporting |
| PivotCharts | Interactive data visualization |
| Excel Slicers | Dynamic filtering and dashboard exploration |
| Excel Formulas | Automated calculations and analytical modeling |

## Repository Structure

    Excel-Business-Analytics/
    |
    |-- README.md
    |
    |-- Manufacturing-Sales-Analytics-Dashboard.xlsx
    |-- Production-Inventory-and-Workforce-Optimization.xlsx
    |-- Pickup-Truck-Pricing-Statistical-Analysis.xlsx
    |
    |-- screenshots/
        |-- manufacturing_sales_dashboard.png
        |-- manufacturing_sales_filtered.png
        |-- product_mix_optimization.png
        |-- production_inventory_optimization.png
        |-- optimization_sensitivity_analysis.png
        |-- solver_configuration.png
        |-- vehicle_pricing_anova.png
        |-- vehicle_pricing_regression.png
        |-- vehicle_pricing_distribution.png

Additional Excel projects will be incorporated as the portfolio expands.

## Getting Started

### Viewing the Portfolio

No additional software is required to review the screenshots and project descriptions embedded in this README.

Microsoft Excel is recommended for exploring the original workbooks, reviewing formulas, interacting with dashboards, and reproducing analytical models.

### Requirements

Some projects utilize Excel-specific features, including:

- Microsoft Excel Solver
- Excel Analysis ToolPak
- PivotTables and PivotCharts
- Slicers
- Dynamic array formulas

Alternative spreadsheet applications may not fully support all workbook functionality.

### Downloading the Repository

Clone the repository using:

    git clone https://github.com/williamfmurphyiii/Excel-Business-Analytics.git

Alternatively, download the individual workbooks directly from GitHub.

### Enabling Excel Add-Ins

Some analytical models use the Solver and Analysis ToolPak add-ins.

To enable these add-ins in Microsoft Excel for Windows:

1. Navigate to File > Options > Add-ins.
2. Select Excel Add-ins from the Manage dropdown.
3. Select Go.
4. Enable Solver Add-in and Analysis ToolPak.
5. Select OK.

Both tools should then be available through the Data ribbon.

### Reviewing the Projects

Each workbook contains worksheets corresponding to its underlying data, calculations, analytical models, statistical outputs, or visualizations.

#### Manufacturing Sales Analytics

Begin with the dashboard worksheet and explore the available slicers, charts, and supporting PivotTables.

#### Production, Inventory, and Workforce Optimization

Review the individual problem worksheets, including their decision variables, constraints, objective functions, calculated results, and sensitivity reports where available.

The Solver add-in can be used to inspect model configurations and evaluate alternative inputs.

#### Pickup Truck Pricing Statistical Analysis

Review the underlying dataset and associated statistical analysis worksheets, including regression outputs, ANOVA results, hypothesis tests, and descriptive statistics.

## Portfolio Development

This repository is maintained as an expanding portfolio of Excel-based analytical projects.

Potential areas of future expansion include:

- Financial statement analysis
- Financial modeling
- Financial ratio analysis
- XLOOKUP and VLOOKUP
- Advanced lookup and reference functions
- Data cleaning and reconciliation
- Forecasting
- Scenario and sensitivity analysis
- Additional business intelligence dashboards
- Advanced spreadsheet modeling

These areas represent potential portfolio additions rather than functionality currently demonstrated by the included workbooks.

## Academic Context

The initial projects in this repository were completed during the Artificial Intelligence and Business Analytics undergraduate program at the University of South Florida.

The projects demonstrate the practical application of statistical analysis, business intelligence, operations research, and quantitative modeling techniques to business decision-making.

## Limitations

The initial workbooks were developed for academic and analytical purposes.

Optimization results depend on the assumptions, constraints, and input values specified within each model. Statistical findings are subject to the limitations of their underlying datasets and analytical assumptions.

The screenshots embedded in this README provide static previews of the original Excel workbooks. Interactive functionality, underlying formulas, and analytical model configurations can be explored by downloading the corresponding workbooks.

The projects are intended to demonstrate analytical methodology and technical proficiency rather than provide commercial, financial, or operational recommendations.

