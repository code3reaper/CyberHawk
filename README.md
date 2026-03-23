<div align="center">
  <img src="https://img.icons8.com/color/96/000000/hawk.png" alt="CyberHawk Logo" width="100"/>
  <h1>🦅 CyberHawk</h1>
  <p><strong>Comprehensive Cyber Threat Intelligence & Mapping Dashboard</strong></p>
  
  ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
  ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
  ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
  ![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
  ![VirusTotal API](https://img.shields.io/badge/VirusTotal-394EFF?style=for-the-badge&logo=virustotal&logoColor=white)
</div>

---

## 📖 Overview

**CyberHawk** is an advanced and interactive Cyber Threat Intelligence system originally designed for SIH 2024 (Smart India Hackathon). It aggregates cyber news, analyzes Indicators of Compromise (IOCs), visualizes cybercrime trends, and provides a portal for reporting cyber incidents directly to authorities.

## ✨ Features

- 📰 **Cyber News Feed**: Real-time aggregation of cyber threat intelligence from multiple sources.
- 📊 **Interactive Visualizations**: Powerful charts and dashboards mapping cybercrime data by sector, domain, severity, and location using Plotly and Power BI.
- 🕵️ **Threat Intelligence (VirusTotal Integration)**: Deep analysis of URLs, IPs, Hashes, and Domains. Displays threat labels, file metadata, and reputation scores.
- 🚨 **Automated Incident Reporting**: Users can seamlessly report cyber incidents (Malware, Data Breach, Phishing, etc.), which securely emails reports to predefined law enforcement channels (e.g., CyberDost).
- 🌐 **Web Scrapers**: Built-in scrapers for platforms like Reddit, Instagram, and News sources to harvest threat intel continuously.

## 🛠️ Technology Stack

- **Backend**: Python, Flask, PyMongo
- **Frontend / Dashboard**: Streamlit, HTML/CSS
- **Data Visualization**: Plotly, Power BI
- **APIs**: VirusTotal API for threat analysis
- **Automation**: `smtplib` for automated email reporting

## 🚀 Setup & Installation

### Prerequisites
- Python 3.8+
- MongoDB installed and running locally on port `27017`
- VirusTotal API Key

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/code3reaper/CyberHawk.git
   cd CyberHawk
   ```

2. **Install dependencies**
   *(Ensure you have `pip` installed. Install required packages manually if no `requirements.txt` is present.)*
   ```bash
   pip install streamlit flask pymongo pandas plotly requests python-dotenv matplotlib numpy
   ```

3. **Set up Environment Variables**
   Create a `.env` file in the root directory and add your credentials:
   ```env
   VIRUSTOTAL_API_KEY=your_virus_total_api_key_here
   SENDER_PASSWORD=your_email_app_password
   ```

4. **Run the Application**
   - For the **Streamlit Dashboard**:
     ```bash
     streamlit run news_stream.py
     ```
   - For the **Flask API**:
     ```bash
     python app.py
     ```

## 🖥️ Usage

1. **Dashboard Navigation**: Use the sidebar to navigate between *Feed*, *Visualization*, *Cyber Mapping*, *Cyber Intelligence*, and *Report Incident*.
2. **Analyze Threats**: Go to "Cyber Intelligence", paste a suspicious URL, Hash, or IP, and hit **Analyze**.
3. **Report Incidents**: Fill out the necessary details in the "Report Incident" tab to systematically log an event.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📄 License

This project is licensed under the terms of the **MIT License**.

---
<div align="center">
  <i>Built with ❤️ by the CyberHawk Team for SIH 2024.</i>
</div>
