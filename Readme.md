# 🏥 Hospital Bed Cleaning and Admissions Dashboard
## 📊 Overview
The **Hospital Bed Cleaning and Admissions Dashboard** provides an operational view of hospital bed cleaning activity.  
It is designed to support **Environmental Services (EVS) leaders**, **bed management teams**, and **unit/clinical managers** in understanding performance, workload, and operational bottlenecks across the cleaning and turnaround process.

This dashboard helps stakeholders:

- Monitor cleaning workload and performance across locations and units  
- Understand where time is spent in the cleaning/turnaround process  
- Identify patterns by department, time of day, priority, technician, and protocols  
- Highlight delays and special cleaning requirements  
- Drill into operational issues that impact patient throughput and bed availability  

---

## 🗂️ Repository Contents

| File / Folder | Description |
|--------------|-------------|
| `Bed Cleaning and Hospital Admission Analysis.pbix` | Main Power BI dashboard |
| `README.md` | Project documentation |
| `/images/` | Screenshots of dashboard pages |


---

## 🔧 Data Sources
- **Source(s):** Hospital EVS logs, bed management systems, and cleaning event records  
- **Data elements:** timestamps (request, assignment, start, completion), delay reasons, protocol types, technician completions  
- **Refresh:** Manual or gateway (depending on deployment)  

---

## 🧭 Dashboard Pages

### **📌 Page 1 — Operational Overview**
Provides a high-level snapshot of cleaning efficiency and turnaround performance:
- Median cleaning time  
- 90th percentile cleaning time  
- Median EVS total time  
- Median total turnaround time  
- Median post-clean idle time  
- % within cleaning target (30 minutes)  
- % cleans with delay or isolation  
- Delay impact in minutes  

**Screenshot:**  
![Overview](/images/Overview.jpg)

---

### **📌 Page 2 — Units & Process Breakdown**
Breaks down cleaning activity by:
- Department type (ICU, Med/Surg, Behavioral Health, L&D, etc.)  
- Priority  
- Location  
- Detailed time components (request→assign, assign→start, cleaning, post-clean idle)  
- Technicians completing tasks  
- Total cleans by hour, shift, and cleaning duration  

**Screenshot:**  
![Units and Processes](/images/Units%20and%20Processes.jpg)

---

### **📌 Page 3 — Patterns & Workforce**
Highlights behavioral and operational patterns:
- Cleaning trends by month, year, and location  
- Cleaning target compliance by department  
- Department-level median cleaning times  
- Turnaround breakdown by hospital  
- Temporal patterns (hourly, daily, shift-based)  

**Screenshot:**  
![Patterns and Workforce](/images/Patterns%20and%20Workforce.jpg)

---

### **📌 Page 4 — Delays & Special Cleaning**
Focuses on isolations, protocols, and delays:
- Median EVS times by isolation type  
- Cleans by delay reasons  
- Delay impact (median minutes)  
- Protocol-related cleaning distribution  

**Screenshot:**  
![Delays and Special Cleaning](/images/Delay%20Reasons%20and%20Special%20Cleaning.jpg)

---

## ▶️ How to Use

1. Download the `.pbix` file from this repository.  
2. Open the file in **Power BI Desktop**.  
3. Update data source credentials or file paths as needed.  
4. Refresh data to load the latest records.  
5. Use filters (location, event type, priority, department, date range) to explore insights.

---

## 🧮 Key Metrics Explained

| Metric | Description |
|-------|-------------|
| **Median Cleaning Time** | Time spent cleaning the bed/treatment area |
| **EVS Total Time** | Assignment to completion including delays |
| **Turnaround Time** | Request → post-clean idle completion |
| **% Within Cleaning Target** | Cleanings completed within 30 minutes |
| **Delay Impact** | Additional time caused by delay reasons |
| **Isolation/Protocol %** | Proportion of cleans requiring special measures |

---

## 📬 Contact
Created by **Paul Dadzie**  
*pdadzie@protonmail,com*

---



