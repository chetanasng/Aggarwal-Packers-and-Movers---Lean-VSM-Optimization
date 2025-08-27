# Aggarwal Packers and Movers - Lean VSM Optimization  

## Overview  
This project applies **Lean Manufacturing principles** and **Value Stream Mapping (VSM)** to the logistics operations of Aggarwal Packers and Movers.  
Using real-world delivery data, the project identifies **bottlenecks, inefficiencies, and improvement opportunities** within the delivery process.  

By leveraging **Python (Google Colab)**, data visualization, and VSM metrics, the project highlights how Lean techniques can streamline operations, reduce lead time, and improve customer satisfaction.  

---

## Dataset  
- **File Name**: `delivery_vsm_dataset.csv`  
- **Content**: Delivery stages, processing times, waiting times, and lead times collected from logistics operations.  
- **Source**: Sample operational data modeled after real delivery workflows.  

---

## Methodology  
1. **Data Collection & Cleaning**  
   - Imported CSV dataset.  
   - Cleaned missing values and ensured numerical consistency.  

2. **Value Stream Mapping (VSM)**  
   - Calculated **Processing Time (PT)**, **Waiting Time (WT)**, and **Lead Time (LT)**.  
   - Visualized the entire delivery workflow.  

3. **Lean Metrics**  
   - **Value Added Time (VAT)** vs. **Non-Value Added Time (NVAT)**.  
   - Calculated **Process Cycle Efficiency (PCE)**.  

4. **Visualization**  
   - Plotted stage-wise **processing vs. waiting times**.  
   - Illustrated **before and after VSM improvements**.  

5. **Improvement Recommendations**  
   - Reduce waiting time between pickup and packaging.  
   - Optimize transportation scheduling.  
   - Balance workloads across stages.  

---

## Results  

### Original Process Metrics  
- **Total Lead Time (LT):** 130 minutes  
- **Total Processing Time (PT):** 55 minutes  
- **Value-Added Ratio (PCE):** ~42%  

### Improved Process Metrics (Post-VSM)  
- **Reduced Lead Time (LT):** 95 minutes  
- **Total Processing Time (PT):** 50 minutes  
- **Value-Added Ratio (PCE):** ~52%  

### Key Insights  
- Waiting times were the **biggest bottleneck** in the logistics chain.  
- After VSM recommendations, **Lead Time decreased by 27%**, while **PCE improved by ~10%**.  

---

## Project Files  
- `delivery_vsm_dataset.csv` -> Raw dataset.  
- `vsm_analysis.ipynb` -> Google Colab notebook with full analysis and visualization.  
- `README.md` -> Project documentation.  

---

## How to Run  
1. Clone the repository:  
   ```bash
   git clone https://github.com/yourusername/aggarwal-vsm-optimization.git
   cd aggarwal-vsm-optimization
