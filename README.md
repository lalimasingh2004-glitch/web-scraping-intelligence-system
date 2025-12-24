# Multi-Source Web Scraping & Price Intelligence System 

![Python](https://img.shields.io/badge/Python-3.12+-blue.svg)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-Web%20Scraping-green.svg)
![Selenium](https://img.shields.io/badge/Selenium-Automation-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow.svg)

**Comprehensive web scraping platform combining static data extraction and real-time price monitoring with automated email alerts and data analytics.**

---

## Project Overview

This project demonstrates end-to-end web scraping capabilities by integrating two complementary systems:
1. **Fortune 100 Scraper** - Extracts company data from Wikipedia
2. **Amazon Price Tracker** - Monitors product prices with automated alerts
3. **Data Analytics Engine** - Generates insights through 6 visualizations

### Key Achievements
-  **100 companies scraped** from Wikipedia (Fortune 100 list)
-  **5 products tracked** with price monitoring
-  **Automated email alerts** when prices drop below thresholds
-  **6 interactive visualizations** revealing market insights
-  **Historical price logging** with CSV storage

---

## Visualizations & Insights

### 1. Top 10 US Companies by Revenue
![Top Companies](visualizations/viz_top_10_companies.png)

**Key Insight:** Walmart leads with $681B revenue, followed by Amazon ($638B). Top 10 companies represent **$4.1 trillion** in combined revenue, dominated by retail and healthcare sectors.

---

### 2. Industry Distribution - Fortune 100
![Industry Distribution](visualizations/viz_industry_distribution.png)

**Key Insight:** Financials dominate with **21.9%** of Fortune 100 companies, followed by Retail and Technology (12.3% each). Healthcare and Pharmaceutical industries combined represent **19.2%**, highlighting America's health-focused economy.

---

### 3. Revenue vs Employee Count
![Revenue vs Employees](visualizations/viz_revenue_vs_employees.png)

**Key Insight:** Walmart and Amazon are outliers with **2.1M and 1.5M employees** respectively. Clear correlation between workforce size and revenue, though tech companies (Apple, Alphabet) achieve higher revenue-per-employee ratios (~$2.4M/employee vs retail's ~$324K/employee).

---

### 4. Amazon Product Price Trends
![Price Trends](visualizations/viz_price_trends.png)

**Key Insight:** Price volatility varies by category. Sony WH-1000XM4 headphones show **highest price fluctuation** ($4,400+ peak), while budget items (USB cables, keyboards) maintain stable pricing around **$400-2,500**.

---

### 5. Current Price vs Target Price
![Price Comparison](visualizations/viz_price_comparison.png)

**Key Insight:** Sony headphones significantly exceed target ($4,400 current vs $280 target), presenting **opportunity for price alerts**. Budget electronics (USB-C cable, Data Minded T-shirt) remain near targets, indicating stable market pricing.

---

### 6. Price Alert Frequency by Product
![Alert Frequency](visualizations/viz_alert_frequency.png)

**Key Insight:** Three products triggered alerts: Data Minded T-Shirt, Anker USB-C Hub Adapter, and Amazon Basics Cable. Alert system successfully identified **price drops below thresholds**, enabling potential savings.

---

##  Technologies Used

| Category | Tools |
|----------|-------|
| **Web Scraping** | BeautifulSoup4, Selenium, Requests |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn |
| **Automation** | SMTP (Email Alerts), ChromeDriver |
| **Development** | Python 3.12, Jupyter Notebook |

---

##  Project Structure

```
web-scraping-intelligence-system/
│
├── notebooks/
│   ├── 01_wikipedia_scraper.ipynb    # Fortune 100 scraper
│   ├── 02_amazon_tracker.ipynb       # Price monitoring system
│   └── 03_data_analysis.ipynb        # Analytics & visualizations
│
├── data/
│   ├── fortune_100_companies.csv     # 100 companies, 7 attributes
│   └── amazon_price_log.csv          # 30 price entries across 5 days
│
├── visualizations/
│   ├── viz_top_10_companies.png
│   ├── viz_industry_distribution.png
│   ├── viz_revenue_vs_employees.png
│   ├── viz_price_trends.png
│   ├── viz_price_comparison.png
│   └── viz_alert_frequency.png
│
├── requirements.txt
└── README.md
```

---

##  Quick Start

### Prerequisites
- Python 3.8+
- Chrome browser (for Selenium)

### Installation

```bash
# Clone repository
git clone https://github.com/lalimasingh2004-glitch/web-scraping-intelligence-system.git
cd web-scraping-intelligence-system

# Install dependencies
pip install beautifulsoup4 requests pandas matplotlib seaborn selenium webdriver-manager

# Run notebooks in order
jupyter notebook
```

### Configuration

**Email Alerts (02_amazon_tracker.ipynb):**
```python
EMAIL = "your-email@gmail.com"
PASSWORD = "your-gmail-app-password"  # Generate at: myaccount.google.com/apppasswords
```

---

##  Key Findings

### Fortune 100 Analysis
- **Total Revenue:** $9.2 trillion across 100 companies
- **Average Revenue:** $92B per company
- **Largest Employer:** Walmart (2.1M employees)
- **Most Efficient:** Apple ($2.4M revenue per employee)
- **Top Industry:** Financials (21.9% of companies)

### Amazon Price Tracking
- **Products Monitored:** 5 across Electronics and Apparel
- **Price Checks:** 30 entries over 5 days
- **Alerts Triggered:** 3 products dropped below target
- **Potential Savings:** Identified through automated monitoring
- **Volatility:** Premium electronics show higher price fluctuation

### Cross-Dataset Insight
**Amazon (Rank #2, $638B revenue)** appears in both datasets—as Fortune 100 company and as the e-commerce platform being monitored. This demonstrates the interconnected nature of modern retail ecosystems.

---

## Business Applications

### For Retailers
- Competitive pricing intelligence through automated monitoring
- Market positioning insights from Fortune 100 revenue distribution
- Employee efficiency benchmarks (revenue per employee)

### For Consumers
- Automated price drop alerts for desired products
- Historical price trend analysis for best-time-to-buy decisions
- Savings opportunities through threshold-based notifications

### For Investors
- Industry concentration risk assessment (Financials = 21.9%)
- Revenue growth tracking across Fortune 100 companies
- Employee productivity metrics for valuation models

---

##  Technical Highlights

### Web Scraping Techniques
 **HTML Parsing:** BeautifulSoup4 for Wikipedia table extraction  
 **Dynamic Content:** Selenium for JavaScript-rendered Amazon pages  
 **Bot Detection Bypass:** Rotating user agents, random delays  
 **Data Validation:** Duplicate removal, null handling  

### Data Processing
 **ETL Pipeline:** Raw scraping → cleaning → standardization → storage  
 **CSV Logging:** Timestamped price history for trend analysis  
 **Data Quality:** 100% successful Wikipedia scrape (100/100 companies)  

### Automation Features
 **Email Alerts:** SMTP integration with Gmail  
 **Threshold Monitoring:** Customizable price targets per product  
 **Scheduled Execution:** Compatible with cron/Task Scheduler  

---

##  Known Limitations

### Amazon Scraping Challenges
Amazon employs aggressive bot detection (CAPTCHA). Current implementation:
-  Successfully demonstrates system architecture
-  Uses sample data for consistent visualizations
-  Real-time scraping may encounter CAPTCHA challenges

**Production Solutions:**
- Amazon Product Advertising API (official, paid)
- Proxy rotation services (ScraperAPI, Oxylabs)
- Increased request delays (5-10 seconds between products)

### Ethical Considerations
- Respects `robots.txt` guidelines
- Implements rate limiting (3-7 second delays)
- Educational/portfolio use only
- No commercial data reselling

---

## Future Enhancements

- [ ] **Expand product tracking** to 50+ items across categories
- [ ] **Add Walmart/eBay scrapers** for price comparison
- [ ] **Build Streamlit dashboard** for interactive exploration
- [ ] **Implement ML price predictions** using historical data
- [ ] **Add SMS alerts** via Twilio integration
- [ ] **Create scheduled automation** (daily Wikipedia updates, hourly price checks)
- [ ] **Integrate Fortune 100 with Amazon** (track products from top companies)

---

## Sample Data

**Fortune 100 Companies (Top 5):**
| Rank | Company | Revenue | Employees | Industry |
|------|---------|---------|-----------|----------|
| 1 | Walmart | $681B | 2.1M | Retail |
| 2 | Amazon | $638B | 1.5M | Retail |
| 3 | UnitedHealth Group | $400B | 400K | Healthcare |
| 4 | Apple | $391B | 164K | Technology |
| 5 | CVS Health | $373B | 259K | Healthcare |

**Amazon Price Log (Sample):**
| Product | Current Price | Target | Alert |
|---------|--------------|--------|-------|
| Data Minded T-Shirt | $28.50 | $30.00 | Yes |
| Sony WH-1000XM4 | $4,400 | $280.00 | No |
| USB-C Cable | $7.99 | $8.00 | Yes |

---

## Contributing

Contributions welcome! Areas for improvement:
- Additional e-commerce site scrapers
- Enhanced bot detection bypass
- Machine learning price predictions
- Dashboard development

## Author

**Lalima Singh**

Email: lalimasingh2004@gmail.com  
LinkedIn: [Lalima Singh](https://linkedin.com/in/yourprofile)  
GitHub: [@lalimasingh2004-glitch](https://github.com/lalimasingh2004-glitch)

---

##  Acknowledgments

- Wikipedia for openly accessible Fortune 100 data
- BeautifulSoup and Selenium developer communities
- Python data science ecosystem (Pandas, Matplotlib, Seaborn)

**Last Updated:** December 2024  
**Version:** 1.0.0