# 🌍 GDP Data Analysis (IMF Estimates)

This project extracts **GDP (nominal)** data from an archived Wikipedia page, cleans and transforms it, and outputs the **Top 10 countries by GDP** based on **IMF estimates**.  
The final results are saved as a CSV file for further analysis.  

---

## 📊 Features
- Extracts GDP data directly from [Wikipedia (archived)](https://web.archive.org/web/20230902185326/https://en.wikipedia.org/wiki/List_of_countries_by_GDP_%28nominal%29)  
- Focuses on **IMF estimates**  
- Cleans and converts GDP values from **millions → billions USD**  
- Rounds values to **2 decimal places**  
- Selects **Top 10 countries** by GDP  
- Exports results to **CSV**  

---

## 🛠️ Requirements
- Python 3.8+
- [pandas](https://pandas.pydata.org/)  
- (Optional) Jupyter Notebook if you want to experiment interactively  

Install dependencies:
```bash
pip install pandas
