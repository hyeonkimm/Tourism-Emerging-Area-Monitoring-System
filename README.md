# Tourism Emerging Area Monitoring System
A data-driven service that **predicts emerging tourism areas and provides key information about those regions**, including trend keywords, news, and consumer characteristics.

The system helps tourism-related venture companies and local governments understand tourism trends and identify promising regions for business and policy planning.


## > Project Background
Unlike the past, consumption patterns have become increasingly diverse as consumers make more independent and personalized choices.

A survey revealed that tourism venture companies often rely on public tourism agencies to obtain trend information. However, they reported that information such as:

- tourism-related policies
- government support programs
- news
- consumer keywords
- consumer characteristics
- related trend keywords

is often insufficient or difficult to access.

To address this issue, this project aims to **predict emerging tourism areas and provide comprehensive information about those regions through a web-based service**.


## > Project Overview
The system predicts emerging tourism areas using **visitor trend data and time-series forecasting models**, then collects and analyzes related information about those regions.

For each detected region, the system provides:

- tourism trend keywords
- related news
- consumer characteristics
- visitor trend analysis

This enables tourism venture companies and local governments to better understand regional tourism trends and make data-driven decisions.


## > Key Features
- Predict emerging tourism areas using time-series forecasting
- Provide trend keywords through topic modeling
- Collect tourism-related blog and news data
- Analyze visitor and consumer characteristics
- Provide insights for tourism venture companies and policymakers

---

# Methodology
## 1. Time-Series Clustering (Initial Approach)
Initially, time-series clustering was used to group regions with similar visitor trends.

However, this approach had several limitations:
- clusters changed frequently depending on the clustering parameters
- additional qualitative analysis was required to interpret cluster patterns
- it was difficult to clearly determine whether a region was truly an emerging tourism area

Due to these limitations, clustering alone was not sufficient for identifying emerging tourism areas.


## 2. Emerging Area Detection Using Forecasting Models
To overcome these limitations, **ARIMA and Prophet models** were used to forecast visitor trends.

Emerging tourism areas were identified using the following process:

1. Exclude regions where tourism is already highly active
2. Remove holiday periods (e.g., national holidays) to reduce seasonal bias
3. Compare actual visitor data with predicted values and confidence intervals
4. Identify regions where actual values frequently exceed prediction ranges
5. Select regions detected by **both ARIMA and Prophet models (intersection)** as final emerging areas

This approach improves reliability by combining two forecasting models.


## 3. Alternative Modeling Attempts
Several deep learning approaches were also explored:
#### LSTM AutoEncoder
Used to detect abnormal patterns in visitor data.
However, anomalies did not necessarily indicate emerging tourism areas.

#### Multivariate LSTM
Attempted to incorporate multiple variables.
However, the dataset was too limited to effectively train the model.

Therefore, ARIMA and Prophet were selected as the final forecasting models.


# Information Extraction for Emerging Areas

After identifying emerging tourism regions, additional information about those regions was collected and analyzed.

### Blog Crawling

A customized search dictionary was constructed for each region.

Using this dictionary, tourism-related blog posts were collected from **Naver**.


### Topic Modeling

Topic modeling was applied to the collected blog data to extract **major tourism keywords and trends**.


### News Data Collection

Relevant news articles related to each region were collected to identify:

- tourism policies
- development projects
- regional tourism initiatives


### Consumer Data Visualization

Consumer data was analyzed to visualize characteristics such as:

- visitor demographics
- consumption behavior

This helps identify potential target customers for tourism businesses.

---

# System Architecture

```
Visitor Data
      │
      ▼
Time-Series Forecasting
(ARIMA / Prophet)
      │
      ▼
Emerging Tourism Area Detection
      │
      ▼
Region-Specific Data Collection
      │
      ├── Blog Crawling (Naver)
      ├── News Data Collection
      └── Consumer Data Analysis
      │
      ▼
Topic Modeling
      │
      ▼
Keyword Extraction
      │
      ▼
Web-based Monitoring Service
```

---

# Results

The system provides the following insights:

### For Venture Companies
- Identify promising tourism regions for new business opportunities
- Discover tourism trends through keywords and blog content
- Analyze visitor data to determine target customers

### For Local Governments

- Monitor tourism-related issues in each region
- Identify tourism development opportunities
- Support tourism policy planning and regional promotion strategies

---

# Future Improvements

- Integration of social media tourism data
- Real-time tourism trend monitoring
- Geographic visualization of emerging tourism areas
- Improved forecasting models using larger datasets

---

# Screenshot
<img width="565" height="538" alt="image" src="https://github.com/user-attachments/assets/d765851f-b5b2-4704-bece-bdf3d121c16b" />
<img width="565" height="538" alt="image" src="https://github.com/user-attachments/assets/4c07daad-1afb-4d37-8e58-c4a0a17f7dc4" />
