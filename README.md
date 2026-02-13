# 🌍 CarbonSense - Enterprise ESG & Carbon Intelligence Platform

**Production-ready Streamlit platform for carbon emission tracking, ESG compliance, and sustainability insights**

---

## 🎯 Overview

CarbonSense helps enterprises accurately track carbon emissions and comply with ESG regulations by solving the challenge of fragmented data and manual reporting. The platform provides:

- ✅ Real-time carbon emission tracking (Scope 1, 2, 3)
- ✅ Lifecycle-based emission assessment
- ✅ ESG compliance reporting (CSRD, SEC, TCFD)
- ✅ AI-powered sustainability insights

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Installation

1. **Navigate to the project directory:**
```bash
cd "c:\Users\vigne\OneDrive\Desktop\mgit hackathon\carbonsense"
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

3. **Run the application:**
```bash
streamlit run app.py
```

4. **Open your browser:**
The application will automatically open at `http://localhost:8501`

---

## 📁 Project Structure

```
carbonsense/
│
├── app.py                          # Main application entry point
│
├── pages/                          # Feature pages
│   ├── 1_Dashboard.py             # Real-time emission dashboard
│   ├── 2_Emission_Calculator.py   # GHG Protocol calculators
│   ├── 3_Lifecycle_Assessment.py  # Product lifecycle analysis
│   ├── 4_ESG_Compliance.py        # Compliance frameworks
│   ├── 5_Data_Upload.py           # Data validation & cleaning
│   └── 6_Insights_AI.py           # AI-powered analytics
│
├── utils/                          # Core utility modules
│   ├── emission_engine.py         # Emission calculations
│   ├── factor_database.py         # Emission factors database
│   ├── compliance_engine.py       # ESG compliance logic
│   └── data_validation.py         # Data quality checks
│
├── data/                           # Sample datasets
│   ├── sample_emissions.csv       # Sample emission data
│   └── emission_factors.csv       # Emission factors
│
└── requirements.txt                # Python dependencies
```

---

## 🎨 Features

### 1️⃣ Dashboard
- **KPI Metrics:** Total emissions by scope, carbon intensity, reduction progress
- **Interactive Visualizations:** Trend lines, donut charts, bar charts
- **Filters:** Filter by year, facility, department, scope
- **Reduction Tracking:** Visual progress towards emission reduction targets

### 2️⃣ Emission Calculator
- **Scope 1 (Direct):** Fuel combustion calculations (diesel, gasoline, natural gas, etc.)
- **Scope 2 (Electricity):** Grid-based electricity emissions (location/market-based)
- **Scope 3 (Value Chain):** Spend-based calculations for purchased goods, travel, transport
- **Audit Trail:** Full transparency with formulas, assumptions, and calculation IDs

### 3️⃣ Lifecycle Assessment
- **Complete LCA:** Analyze carbon footprint from raw materials to end-of-life
- **Visual Analytics:** Sankey diagrams, stage breakdowns, hotspot identification
- **Input Methods:** Manual entry, quick estimates, or CSV upload
- **Recommendations:** Targeted reduction strategies for each lifecycle stage

### 4️⃣ ESG Compliance
- **Frameworks:** CSRD, SEC Climate Disclosure, TCFD
- **Compliance Scoring:** Automated assessment with gap analysis
- **Requirements Checklist:** Detailed requirements for each framework
- **Report Generation:** Downloadable compliance reports

### 5️⃣ Data Upload
- **CSV Upload:** Drag-and-drop emission data upload
- **Validation:** Comprehensive data quality checks with scoring
- **Cleaning:** Outlier detection, missing value handling, unit normalization
- **Export:** Download cleaned datasets for analysis

### 6️⃣ AI Insights
- **Forecasting:** Predict future emissions using ML (Linear Regression, Random Forest)
- **Anomaly Detection:** Identify unusual emission patterns
- **Recommendations:** AI-generated reduction strategies
- **Risk Alerts:** Proactive compliance and target achievement warnings

---

## 📊 Data Format

### Input CSV Format

Your emission data should follow this structure:

```csv
year,facility,department,scope1,scope2,scope3,revenue,energy_consumption,renewable_pct
2023,Facility_A,Operations,1200.5,850.3,3400.2,18000000,2500000,35
2023,Facility_B,Manufacturing,1850.2,1100.5,4200.8,26000000,3500000,28
```

**Required Columns:**
- `year` - Reporting year
- `facility` - Facility name/ID
- `scope1` - Scope 1 emissions (tCO2e)
- `scope2` - Scope 2 emissions (tCO2e)
- `scope3` - Scope 3 emissions (tCO2e)

**Optional Columns:**
- `department` - Business unit
- `revenue` - Revenue for carbon intensity
- `energy_consumption` - Energy in kWh
- `renewable_pct` - Renewable energy percentage

---

## 🧮 Calculation Methodology

### GHG Protocol Standard

All calculations follow the GHG Protocol Corporate Accounting and Reporting Standard:

**Scope 1 (Direct Emissions):**
```
Emissions = Fuel Consumption × Emission Factor
```

**Scope 2 (Indirect - Electricity):**
```
Emissions = Electricity (kWh) × Grid Emission Factor
```

**Scope 3 (Value Chain):**
```
Emissions = Spend Amount × Industry Emission Factor
```

### Emission Factors Sources
- **Fuel:** EPA 2023, IPCC 2021
- **Electricity Grids:** EPA eGRID 2023, IEA 2023, EEA 2023
- **Scope 3:** EPA EEIO 2023, DEFRA 2023, GLEC Framework 2023

---

## 🎨 UI/UX Features

### Professional SaaS Design
- ✨ **Dark Theme:** Modern dark background with green (#00C853) accent
- 💎 **Glassmorphism:** Smooth gradients and soft shadows
- 🎯 **Interactive:** Hover effects and micro-animations
- 📱 **Responsive:** Optimized for all screen sizes
- 🎨 **Modern Typography:** Inter font family for clean readability

### Visualization Technologies
- **Plotly:** Interactive charts with hover details
- **Custom CSS:** Professional styling and animations
- **Card Layout:** Modern card-based information architecture

---

## 🔒 Enterprise Features

### Governance & Audit
- **Calculation IDs:** Unique identifier for every calculation
- **Assumptions Tracking:** All assumptions documented
- **Data Lineage:** Source attribution for emission factors
- **Audit Trail:** Complete calculation history

### Data Quality
- **Validation Scoring:** 0-100 quality score for uploaded data
- **Outlier Detection:** Statistical detection (IQR method)
- **Missing Value Analysis:** Comprehensive reporting
- **Unit Normalization:** Automatic unit conversions

---

## 📖 User Guide

### Getting Started

1. **Explore Dashboard:** View sample data and overall emission trends
2. **Calculate Emissions:** Use the Emission Calculator for specific scenarios
3. **Assess Compliance:** Check your ESG compliance status
4. **Upload Data:** Upload your emission data for analysis
5. **Get Insights:** Use AI to forecast and optimize emissions

### Best Practices

- **Data Quality:** Ensure complete data for accurate compliance scores
- **Regular Updates:** Update emission data quarterly or annually
- **Target Setting:** Set ambitious but achievable reduction targets
- **Action Planning:** Prioritize high-impact reduction opportunities

---

## 🛠️ Technical Stack

- **Framework:** Streamlit 1.31.0
- **Data Processing:** Pandas 2.1.4, NumPy 1.26.3
- **Visualization:** Plotly 5.18.0
- **Machine Learning:** Scikit-learn 1.4.0
- **Reporting:** ReportLab 4.0.9

---

## 📞 Support & Documentation

### Calculation Sources
- [GHG Protocol](https://ghgprotocol.org/)
- [EPA Emission Factors](https://www.epa.gov/climateleadership/ghg-emission-factors-hub)
- [IPCC Guidelines](https://www.ipcc-nggip.iges.or.jp/)

### Compliance Frameworks
- [CSRD (EU)](https://finance.ec.europa.eu/capital-markets-union-and-financial-markets/company-reporting-and-auditing/company-reporting/corporate-sustainability-reporting_en)
- [SEC Climate Disclosure](https://www.sec.gov/securities-topics/climate-esg)
- [TCFD](https://www.fsb-tcfd.org/)

---

## 🏆 Key Highlights

✅ **Production-Ready:** Enterprise-grade platform with full audit capabilities  
✅ **GHG Protocol Compliant:** Industry-standard emission calculations  
✅ **Multi-Framework:** Support for CSRD, SEC, TCFD compliance  
✅ **AI-Powered:** Machine learning for forecasting and insights  
✅ **Professional UI:** Modern SaaS aesthetics with dark theme  
✅ **Modular Architecture:** Scalable and maintainable codebase  

---

## 📄 License

© 2026 CarbonSense Enterprise ESG Intelligence. All emission factors from authoritative sources.

---

## 🌟 Version

**CarbonSense v1.0** - Built with Streamlit, Plotly, and modern ESG standards.

For questions or support, consult the in-app documentation and framework requirements pages.
#   c a r b o n s e n s e  
 #   c a r b o n s e n s e  
 