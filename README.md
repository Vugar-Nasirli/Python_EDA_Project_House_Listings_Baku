### 🏠 **House Listings EDA Project**
*by Vugar Nasirli*

---

#### 🚀 **Project Overview**
This project approaches a residential real estate dataset from a comprehensive data analytics perspective. The workflow begins by leveraging **Data Engineering** techniques to preprocess and prepare the raw data for analysis. Subsequently, we apply **Statistical Analysis** to derive critical insights that provide significant direction for data-driven decision-making. The project concludes with a strategic presentation of these results using optimized **Data Visualizations**.

**🎯 Core Objective**
The primary focus of this project is to utilize **Python** as a powerful analytical tool, demonstrating a professional synergy between data engineering, mathematical and statistical modeling, and the art of **Data Storytelling**.

**🛠️ Technical Stack**
*   **NumPy:** Numerical computing and array manipulation.
*   **Pandas:** Data manipulation and structured analysis.
*   **Matplotlib:** Foundational data visualization.
*   **Seaborn:** Advanced statistical graphics.
*   **IPYwidgets:** Interactive statistical graphics.

---

#### 🧹 **Data Cleaning and Preprocessing**
The objectives for this phase include importing and systematically storing the acquired dataset, converting features into appropriate structural data types, and removing redundant or disruptive elements. Additionally, it involves deconstructing existing variables to generate new data points and handling missing values or correcting anomalies.

##### **1. Import Modules**
##### **2. Data Ingestion and Storage**
Data is ingested using the Pandas library. Initial assessments indicate several numeric columns are formatted as strings, and a pattern of NULL values suggests entirely empty rows. The `url` column serves as a unique identifier, while `Repair` and `Mortgage` columns show critical data sparsity.

##### **3. Data Type Conversion**
Non-numeric characters like spaces and 'AZN' are stripped from **price** and **price_1m2** before being converted to numerical formats.

##### **4. Unit of Measurement Removal**
The 'm²' symbol is removed from the **area** column, which is then converted to a float format.

##### **5. String Splitting and Parsing**
The **floor** column is parsed based on a '/' delimiter to generate **current_floor** and **total_floors**.

##### **6. Handling Missing Values**
Metadata analysis revealed 37 completely empty rows which were removed. In the **repair** feature, NULL values are imputed with 'yoxdur' (none) because absence suggests no renovation or user omission. For the **mortgage** feature, NULLs are also replaced with 'yoxdur' as the system only captured positive indicators.

---

#### 📊 **Descriptive Statistics**
Exploratory analysis establishes baseline expectations using central tendency, variability, and frequency analysis. Statistical outlier detection is implemented to isolate anomalies.

##### **1. Measures of Central Tendency**
The **Mode ($135,000)** identifies the primary price clustering node, while the **Median ($192,000)** provides a robust midpoint for over 35,000 properties. The **Mean ($237,000)** establishes a baseline valuation, though a high **Skewness (7.26)** indicates a market stretched by premium luxury properties.

##### **2. Measures of Variability**
The **IQR (700 AZN)** proves that the middle half of the market operates within a tight price variance per square meter. However, the gulf between the average (~2,200 AZN) and the maximum (**21,000 AZN**) signals severe outliers.

##### **3. Categorical Grouping and Comparative Analysis**
New constructions (*Yeni tikili*) show an upward shift in **area** compared to older properties (*Köhnə tikili*), reflecting a "Volumetric Shift" where rooms are expanded in size rather than number.

##### **4. Frequency Analysis**
Approximately **80% of the market** consists of renovated properties, establishing "turnkey" units as the baseline standard. **77% of listings** possess official ownership documentation (*çıxarış/kupça*), which is a prerequisite for mortgage accessibility. **66% of the market** is dominated by fully liquid, renovated, and documented assets.

##### **5. Correlation Coefficients**
Strong positive linear relationships exist between **area** and **price (PCC = 0.82)**, and **room_number** and **area (PCC = 0.78)**. These high inter-correlations highlight **multicollinearity**, making them candidates for feature engineering.

##### **6. Anomaly (Outlier) Detection**
Using the **IQR Method**, 1,930 properties (5.44%) were identified as outliers. The **Z-Score Method** identified only 472 properties (1.33%). 

**Summary of Methodological Mechanics**:
| Metric | Z-Score Method | IQR Method |
| ------ | ------ | ------ |
| **Mathematical Basis** | Mean and Std Dev | Quartiles and Median |
| **Distribution Assumption** | Strictly Normal | Non-parametric |
| **Reaction to Skewness** | Fences expand; hides outliers | Fences stable; isolates outliers |

The **IQR method is mathematically superior** for skewed real estate data as Z-scores are manipulated by the anomalies they aim to catch.

---

#### 🖼️ **Data Visualizations and Final Analytical Insights**

##### **1. Histogram and Density (Distribution)** 📊
The raw price distribution is highly severe right-skewed.

![Raw Price Distribution](img/output_77_0.png)

Applying **Log Scaling** stabilizes the variance for a more symmetrical distribution.

![Log Scaling](img/output_79_0.png)

Interactive filtering allows adjusting outlier multipliers to observe the core market.

![Filtered Histogram](img/output_81_0.png)

![Dynamic Histogram](img/Histogram.gif)

##### **Final Insights** 
*   **Skewness Analysis:** The raw price distribution is **highly severe right (positive) skewed**, driven by extreme luxury values in the upper tail.
*   **Variance Stabilization:** Applying **Log Scaling** successfully stabilizes variance, transforming the skewed data into an approximately normal distribution.
*   **Dynamic Filtering:** Using an interactive outlier multiplier (e.g., Tukey fences at 1.5x IQR) allows for real-time data truncation to focus on core market behavior.



##### **2. Categorical Outlier Analysis (Box Plot)** 📦
Raw visualizations are distorted by extreme outliers.

![Box Plot Raw](img/output_86_0.png)

Scaling and filtering provide a clearer view of the core segments.

![Box Plot Log](img/output_88_0.png)

![Box Plot Filtered](img/output_89_0.png)

A **Strip Plot** is used to better expose individual data density.

![Strip Plot](img/output_90_0.png)

##### **Final Insights**
*   **Visual Distortion:** Extreme outliers heavily distort the variance in standard box plots, masking the core distribution.
*   **Optimization Strategy:** To improve readability, implementing **mathematical scaling** or switching to a **Strip Plot** is essential to expose individual data density across categories.


##### **3. Bivariate Dispersion Analysis (Scatter Plot)** 📈
Most listings cluster up to 600 m² and 200,000 AZN, showing a positive linear relationship.

![Scatter Plot Raw](img/output_92_0.png)

##### **Final Insights**
*   **Core Market Cluster:** The majority of listings are concentrated within a boundary of **up to 600 m² and 200,000 AZN**.
*   **Linear Relationship:** There is a direct, positive linear relationship between surface area and price, although severe outliers create wide dispersion at the coordinate edges.


##### **4. Segmented Dispersion Analysis (Scatter Plot with Hue)** 🎨
High-value outliers overwhelmingly possess ownership documentation.

![Scatter Hue Raw](img/output_95_0.png)

Removing anomalies uncovers the true underlying market pricing mechanism.

![Scatter Hue Cleaned](img/output_97_0.png)

An interactive dashboard allows users to adjust outlier multipliers and regression lines.

![Interactive Scatter](img/Scatter_plot.gif)

##### **Final Insights**
*   **Title Deed Impact:** Properties lacking ownership certificates are a minority and typically stay within standard price ranges.
*   **Premium Standard:** High-value luxury outliers and exceptionally large properties overwhelmingly possess **official title deeds**, marking them as a standard requirement for the premium segment.
*   **Cleaned Correlation:** Removing anomalies uncovers the true underlying pricing mechanism: property valuation scales proportionally with spatial dimensions.


##### **5. Correlation Matrix (Heatmap)** 🔥
Highlights a **Core Tri-Variable Causation Loop** between price, area, and room number.

![Heatmap](img/output_103_0.png)

##### **Final Insights**
*   **Causation Loop:** A strong positive correlation exists between **price, area, and room_number**, driven by physical size dictating both layout and value.
*   **Architectural Trends:** A moderate correlation between vertical floor counts and surface area reflects modern high-rise development trends in new constructions.
*   **Independence:** Most other feature pairs exhibit coefficients near 0, indicating they change independently of one another.


##### **6. Inter-Group Comparison (Bar Plot)** ⚖️
Renovated properties command higher average prices per square meter with lower variance.

![Bar Plot](img/output_106_0.png)

##### **Final Insights**
*   **Renovation Premium:** Renovated properties command a higher average price per square meter with **lower variance** (narrower error bars), indicating more predictable pricing.
*   **Unrenovated Volatility:** Unrenovated properties show lower average prices but significantly **higher volatility and spread**.


##### **7. Density Distribution Analysis (KDE Plot)** 🌊
Data density for both construction categories is concentrated around the 100 m² threshold.

![KDE Raw](img/output_109_0.png)

![KDE Log](img/output_112_0.png)

![KDE Cleaned](img/output_113_0.png)

##### **Final Insights**
*   **Density Concentration:** Despite different upper limits (200 m² for old vs. 400 m² for new), both housing categories see their **highest data density concentrated around 100 m²**.
*   **Outlier Distortion:** Extreme surface area outliers heavily distort raw density curves, requiring scaling for clear segment contrast.


##### **8. Multivariate Matrix Visualization (Pair Plot)** 🕸️
A comprehensive grid mapping univariate distributions and pairwise bivariate relationships.

![Pair Plot](img/output_115_0.png)

##### **Final Insights** 
*   **Market Boundaries:** The inventory is primarily 2–4 room properties, with prices mostly below 500,000 AZN and areas up to 500 m².
*   **Variable Dependencies:** Total price correlates with all analyzed features, whereas **price per square meter remains constant** regardless of changes in the room count.


##### **9. Structural Density and Distribution Analysis (Violin & Strip Plots)** 🎻

New constructions demonstrate a median height of ~17-18 floors, while older developments cluster around 5 and 10 floors.

![Violin Plot](img/output_118_0.png)

![Strip Plot Floors](img/output_120_0.png)

##### **Final Insights**
*   **Vertical Scaling:** Old constructions cluster at 5 and 10 floors (median 5), while new developments shift sharply higher toward the **20-floor threshold** (median 17–18).
*   **Market Share:** Visual density confirms that **new construction listings dominate** the current market share compared to secondary market listings.