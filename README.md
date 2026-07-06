# Strategic Product Placement Analysis - Unveiling Sales Impact with Tableau Visualization

🚀 **Live Demo:**  
👉 https://strategic-product-placement-analysis-wbnl.onrender.com/

## Quick Start Guide

### What This Project Does
Analyzes how strategic product placement impacts sales performance and consumer behavior using data visualization and web integration.

### Quick Setup (5 minutes)

#### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

#### 2. Prepare Data

```bash
python scripts/data_preparation.py
```

#### 3. Run Web Application

```bash
cd flask_app
python app.py
```

Open your browser and visit:

```
http://localhost:5000
```

---

## Project Deliverables

- ✅ Data Collection: 30 products with 23 attributes
- ✅ Data Preparation: 7 calculated fields
- ✅ Visualizations: 8+ unique charts and graphs
- ✅ Dashboard: Interactive Tableau dashboard
- ✅ Story: 8-scene narrative analysis
- ✅ Web Integration: Flask application with API
- ✅ Documentation: Complete project guide
- ✅ Live Deployment: Render

---

## Key Features

- Interactive Filters
- Real-time Analytics
- Responsive Design
- API Endpoints

---

## File Structure

```text
├── raw_data/
├── data/
├── scripts/
├── flask_app/
├── documentation/
├── tableau_workbooks/
└── requirements.txt
```

---

## Tableau Integration

1. Open Tableau Desktop.
2. Connect to `data/prepared_data.csv`.
3. Create the required visualizations.
4. Publish to Tableau Public.
5. Embed the dashboard into the Flask application.

---

## API Endpoints

### Summary

```
GET /api/summary
```

### Top Products

```
GET /api/top-products
```

---

## Troubleshooting

- Run `data_preparation.py` if data is missing.
- Ensure dependencies are installed.
- Verify Tableau embed URLs if dashboards do not appear.

---

## Documentation

See:

```
documentation/PROJECT_DOCUMENTATION.md
```

for complete project documentation.

---

**Status:** ✅ Complete  
**Version:** 1.0