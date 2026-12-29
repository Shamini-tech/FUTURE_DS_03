# 📊 Marketing Funnel & Conversion Analysis

An analysis of a bank's direct marketing campaign to find where contacts drop off and which channels and months convert best. Completed as Task 3 of the Future Interns Data Science & Analytics program.

## 🎯 Objectives
- Measure conversion at each funnel stage (Visitors → Leads → Customers)
- Find where the biggest drop-off occurs
- Compare performance by contact channel and month
- Recommend ways to improve conversion

## 📂 Dataset
Bank Marketing dataset (UCI Machine Learning Repository), 41,188 records. The target column `y` shows whether the client subscribed to a term deposit.

## 🔄 Funnel Definition
| Stage | Definition | Count |
|---|---|---|
| Visitors | All contacted clients | 41,188 |
| Leads | Call duration above 0 | 41,184 |
| Customers | Subscribed (`y = yes`) | 4,640 |

Note: almost every contact has a call duration above 0, so the meaningful drop-off is from Lead to Customer.

## 📌 Key Metrics
- Visitor → Lead: 99.99%
- Lead → Customer: 11.3%

### Conversion by Channel
| Channel | Contacts | Conversion |
|---|---|---|
| Cellular | 26,144 | 14.7% |
| Telephone | 15,044 | 5.2% |

### Conversion by Month
- Highest: March (50.5%), December (48.9%), September (44.9%), October (43.9%)
- Lowest: May (6.4%), despite having the most contacts (13,769)

## 📊 Charts

![Marketing funnel](screenshots/funnel.png)

![Conversion rate by contact channel](screenshots/channel.png)

![Conversion rate by month](screenshots/month.png)

## 🚀 Recommendations
- Focus on improving the Lead → Customer stage
- Prefer cellular contact over telephone
- Test moving some campaign effort from May to higher-converting months
- Improve targeting to reduce low-interest contacts

The high-converting months had far fewer contacts, so test these changes on a small scale first.

## 🛠 Tools
Python, Pandas, Matplotlib, Google Colab

## 📁 Files
- `Marketing_Funnel_FS_Task_3.ipynb`: analysis
- `bank-additional-full.csv`: dataset
- `report_task_3.docx`: report
- `README.md`: documentation

## 👤 Author
Shamini S
