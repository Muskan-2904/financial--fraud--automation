Here is the complete final `README.md` code for your GitHub repository using your project name and screenshot files.

Copy everything below and paste it directly into your `README.md`.

# 🚨 Autonomous-Fraud-Detection-Using-n8n

A real-time financial fraud monitoring and alert system built using **n8n**, **JavaScript**, **Google Sheets**, and **Gmail Automation**.

---

# 📌 Project Overview

This project automates fraud detection in banking and financial transactions using workflow automation in n8n.

The system:

* Reads transaction records from Google Sheets
* Applies fraud detection logic using JavaScript
* Detects suspicious activities instantly
* Updates fraud status automatically
* Sends Gmail fraud alerts in real-time

---

# ⚡ Features

✅ Real-time fraud detection
✅ Automated Gmail alerts
✅ Google Sheets integration
✅ JavaScript fraud analysis
✅ Dynamic workflow automation
✅ Risk classification system
✅ Banking transaction monitoring

---

# 🛠️ Technologies Used

| Technology    | Purpose               |
| ------------- | --------------------- |
| n8n           | Workflow Automation   |
| JavaScript    | Fraud Detection Logic |
| Google Sheets | Dataset Storage       |
| Gmail API     | Fraud Alert Emails    |
| Node.js       | Backend Processing    |

---

# 📂 Project Structure

```bash
Autonomous-Fraud-Detection-Using-n8n/
│
├── assets/
│   ├── n8n-workflow.png
│   ├── google-sheet.png
│   └── fraud-alert.png
│
├── dataset/
│   └── fraud_dataset.xlsx
│
├── workflow/
│   └── fraud_workflow.json
│
├── src/
│   ├── index.js
│   ├── alerts.js
│   └── validation.js
│
├── package.json
└── README.md
```

---

# 🔄 Workflow Architecture

```bash
Execute Workflow
        ↓
Read Google Sheets Dataset
        ↓
JavaScript Fraud Detection
        ↓
IF Condition Logic
        ↓
Update Fraud Status
        ↓
Send Gmail Fraud Alert
```

---

# 💻 Fraud Detection Code

## `index.js`

```javascript
const transactions = items;

const HIGH_AMOUNT = 10000;
const CRITICAL_AMOUNT = 40000;

return transactions.map(item => {

    const data = item.json;

    let fraudScore = 0;
    let riskLevel = "LOW";

    // High Amount Check
    if (data.Transaction_Amount > HIGH_AMOUNT) {
        fraudScore += 40;
    }

    // Critical Amount Check
    if (data.Transaction_Amount > CRITICAL_AMOUNT) {
        fraudScore += 30;
    }

    // Location Risk Check
    if (data.Location_Risk === "High") {
        fraudScore += 20;
    }

    // Previous Fraud History
    if (data.Previous_Fraud === 1) {
        fraudScore += 25;
    }

    // Unknown Device Check
    if (data.Device_Type === "Unknown") {
        fraudScore += 15;
    }

    // Final Risk Classification
    if (fraudScore >= 70) {
        riskLevel = "CRITICAL";
    } else if (fraudScore >= 40) {
        riskLevel = "HIGH";
    } else if (fraudScore >= 20) {
        riskLevel = "MEDIUM";
    }

    data.Fraud_Score = fraudScore;
    data.Risk_Level = riskLevel;

    // Final Decision
    if (riskLevel === "HIGH" || riskLevel === "CRITICAL") {
        data.Status = "BLOCK_TRANSACTION";
    } else {
        data.Status = "ALLOW_TRANSACTION";
    }

    return {
        json: data
    };
});
```

---

# 📧 Gmail Alert Code

## `alerts.js`

```javascript
const data = item.json;

return {
  json: {

    to: "security-team@bank.com",

    subject: `🚨 Fraud Alert - ${data.Customer_ID}`,

    message: `
    Fraud Detection Alert

    Customer ID: ${data.Customer_ID}

    Transaction Amount: $${data.Transaction_Amount}

    Risk Level: ${data.Risk_Level}

    Fraud Score: ${data.Fraud_Score}

    Action Taken: ${data.Status}

    Please investigate immediately.
    `
  }
};
```

---

# 🔍 Validation Logic

## `validation.js`

```javascript
function validateTransaction(data) {

    if (!data.Customer_ID) {
        return false;
    }

    if (data.Transaction_Amount <= 0) {
        return false;
    }

    if (!data.Location_Risk) {
        return false;
    }

    return true;
}
```

---

# 📊 Sample Dataset

```json
[
  {
    "Customer_ID": "CUST001",
    "Transaction_Amount": 1521,
    "Location_Risk": "Low",
    "Previous_Fraud": 0,
    "Device_Type": "Mobile"
  },
  {
    "Customer_ID": "CUST002",
    "Transaction_Amount": 12153,
    "Location_Risk": "High",
    "Previous_Fraud": 1,
    "Device_Type": "Unknown"
  }
]
```

---

# 📸 Screenshots

## 🔹 n8n Workflow

![n8n Workflow](assets/n8n-workflow.png)

---

## 🔹 Google Sheet Dataset

![Google Sheet](assets/google-sheet.png)

---

## 🔹 Gmail Fraud Alert

![Fraud Alert](assets/fraud-alert.png)

---

# 🚀 Future Improvements

* AI/ML fraud prediction
* Real-time analytics dashboard
* SMS alert integration
* Banking API connectivity
* Cloud deployment support

---

# 📈 Business Impact

| Parameter              | Improvement |
| ---------------------- | ----------- |
| Fraud Detection Speed  | Real-time   |
| Human Effort           | Reduced     |
| Operational Efficiency | Improved    |
| Monitoring Accuracy    | High        |

---

# 👥 Team Members

* Muskan
* Kumkum
* Krish
* Jaideep
* Lakshay

---

# 🎓 Academic Project

Developed as part of MBA Applied Finance coursework focused on:

* Financial Risk Management
* Workflow Automation
* Fraud Monitoring Systems
* Real-Time Banking Security

---

# 📜 License

This project is developed for educational and academic purposes only.

---
