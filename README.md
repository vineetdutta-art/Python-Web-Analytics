🧭 Website Data Analysis
📘 Overview

This project focuses on analyzing website performance data to help businesses understand user behavior, optimize engagement, and improve marketing strategies.
Using Python, the project performs data cleaning, exploratory data analysis (EDA), and visualization to uncover actionable insights from web traffic data.

🧰 Tools & Technologies

Programming Language: Python

Libraries Used:

NumPy – numerical computation

Pandas – data manipulation and cleaning

Matplotlib – data visualization

Seaborn – advanced statistical plotting

📊 Dataset Description

The dataset Website Data.csv contains hourly website analytics with the following fields:

Column	Description
Channel Group	Marketing channel (Direct, Organic, Referral, etc.)
DateHour	Date and hour of the session (YYYYMMDDHH)
Users	Number of users
Sessions	Number of sessions
Engaged Sessions	Number of sessions with engagement
Average engagement time per session	Time spent per engaged session
Engaged sessions per user	Ratio of engaged sessions to users
Events per session	Number of interactions per session
Engagement rate	Percentage of engaged sessions
Event count	Total number of events
Hour	Extracted hour from DateHour
🧹 Data Cleaning & Transformation

Load and inspect raw CSV data using pandas.read_csv()

Fix column headers by replacing unnamed columns with proper labels

Convert data types:

DateHour → datetime

All numeric columns → float or int

Add derived column:

Hour extracted from DateHour

Handle missing and invalid values using pandas.to_numeric(errors='coerce')

📈 Exploratory Data Analysis (EDA)
1️⃣ Sessions and Users Over Time

Strong daily traffic cycles observed

Stable traffic trend between April–May

Higher activity during certain hours of the day

2️⃣ Users by Marketing Channel

Organic Social brings the highest traffic (~50,000 users)

Indicates strong social media content performance

3️⃣ Average Engagement Time by Channel

Organic Video users show the highest engagement

Suggests effective video content strategy

4️⃣ Engagement Rate by Channel

Paid Search has the highest engagement (~1.0)

Email shows lowest engagement (~0.3–0.4)

5️⃣ Engaged vs Non-Engaged Sessions

Organic Social leads both engaged and non-engaged sessions

Direct traffic has higher non-engaged sessions

6️⃣ Traffic by Hour and Channel (Heatmap)

Peak hours between 12 PM – 9 PM across most channels

Organic Social and Video peak in evening hours

7️⃣ Correlation Between Traffic and Engagement

No strong correlation between sessions and engagement rate

High traffic does not guarantee higher engagement

🧠 Key Insights

Organic Social and Video are top-performing channels.

Paid Search yields high engagement — consider scaling campaigns.

Direct and Email traffic need improved engagement strategies.

Consistent traffic patterns indicate stable website performance.

🚀 Future Enhancements

Automate data collection via API (Google Analytics, YouTube, etc.)

Build interactive dashboards using Power BI / Streamlit

Implement Machine Learning models for predicting engagement trends

📎 How to Run the Project

Clone the repository or download project files

Install dependencies:

pip install numpy pandas matplotlib seaborn


Place the dataset Website Data.csv in the project folder

Run the Python script:

python website_analysis.py


Visualizations and insights will appear in plots and terminal outputs.

🧩 Project Structure
Website_Data_Analysis/
│
├── Website Data.csv
├── Website Data Analysis.ipynb
├── README.md
└── requirements.txt

📚 Author

Vineet Kumar Dutta
Data Analyst | Python & Power BI Enthusiast
