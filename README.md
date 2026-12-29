# Food Delivery Operations & Delay Analysis (Zomato Dataset)

## Project Overview
Is project mein maine **Zomato Delivery Dataset** (45,584 raw rows) ko clean aur analyze kiya hai taaki yeh samajh aaye ki food deliveries late kyun hoti hain aur kaunse factors (traffic, weather, peak hours, batching, festivals) sabse zyada delay create karte hain.

## Tools & Skills Used
- **Python** (Pandas, NumPy, Matplotlib, Seaborn)
- **Data Cleaning:** Handling missing values (median/mode imputation), parsing messy timestamps (`errors='coerce'`), removing invalid GPS coordinates
- **Feature Engineering:** Calculating delivery distance using the **Haversine formula**, extracting `Order_Hour` and `Prep_Time_min`
- **EDA & Visualization:** GroupBy aggregations, correlation analysis, bar charts, and scatter plots

## Key Findings (from 35,280 Cleaned Orders)
- **Peak Hours:** Sabse zyada orders shaam **5 PM se 10 PM** ke beech aate hain (~3,679–3,849 orders/hour), aur **9 PM (21:00)** sabse busiest ghanta hai (3,849 orders). Dopahar (12 PM–4 PM) mein demand sabse kam rehti hai.
- **Traffic Impact:** `Jam` traffic mein average delivery time **31.15 min** hai, jabki `Low` traffic mein sirf **21.24 min** (~10 min extra delay).
- **Weather Impact:** `Fog` (28.96 min) aur `Cloudy` (28.95 min) weather mein deliveries `Sunny` weather (21.87 min) se ~7 min zyada leti hain.
- **Multiple Deliveries:** `0` se `1` delivery batch karne pe time sirf ~4 min badhta hai (22.91 → 26.77 min), par **2 ya 3 deliveries** ek saath dene pe time double hokar **40.36 min** aur **47.87 min** pahunch jata hai.
- **Festival Surge:** Normal dino (25.96 min) ke comparison mein `Festival` days pe average delivery time **45.53 min** tak pahunch jata hai (~20 min extra).
- **Distance vs Time:** Correlation sirf **0.324** hai—matlab distance se zyada traffic, weather aur batching delivery time ko affect karte hain.
- **City & Vehicles:** `Semi-Urban` areas mein orders kam hain (136) par average time sabse zyada hai (49.66 min). `electric_scooter` (24.49 min) aur `scooter` (24.52 min) sabse fast hain, jabki `motorcycle` pe average time 27.65 min hai.

## Business Recommendations
1. **Shift Rebalancing:** 5 PM–10 PM peak window mein extra riders deploy karo aur afternoon slot (12 PM–4 PM) ke idle riders ko peak hours mein shift karo.
2. **Limit Order Batching:** Peak traffic ya bad weather ke dauran riders ko 2+ multiple deliveries assign karne pe cap lagao.
3. **Festival Planning:** Festival days ke liye advance rider incentives aur buffer ETAs set karo.

## Folder Structure
- `data/` — Raw and cleaned CSV datasets (`zomato_cleaned.csv`)
- `notebooks/` — Step-by-step Jupyter notebooks (`01_data_cleaning.ipynb`, `02_operational_analysis.ipynb`, `03_visualizations.ipynb`)
- `images/` — Saved charts for visualization

## Visualizations
### 1. Peak Hours (Order Demand by Hour)
![Peak Hours](images/peak_hours.png)

### 2. Traffic Density vs Delivery Time
![Traffic vs Time](images/traffic_vs_time.png)

### 3. Weather Conditions vs Delivery Time
![Weather vs Time](images/weather_vs_time.png)

### 4. Multiple Deliveries vs Delivery Time
![Multiple Deliveries vs Time](images/multiple_deliveries_vs_time.png)

### 5. Festival Impact on Delivery Time
![Festival vs Time](images/festival_vs_time.png)

### 6. Distance vs Delivery Time
![Distance vs Time](images/distance_vs_time.png)
