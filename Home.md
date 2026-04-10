# 🚀 Page 1: Project Overview & Vision

### 1.1 Mission
To empower Indian farmers with **hyper-local, climate-resilient agricultural advisories** by synthesizing official ICAR-CRIDA contingency plans with real-time meteorological data through Retrieval-Augmented Generation (RAG).

### 1.2 The Problem
Agricultural advice in India is often too generic. While general weather forecasts exist, farmers lack actionable "if-then" strategies tailored to:
* **Hyper-locality:** Their specific district's soil and irrigation profile.
* **Climate Aberrations:** Specific responses to 2, 4, or 6-week monsoon delays.
* **Accessibility:** Scientific documents are often locked in dense PDFs (DACPs) that are difficult to access via mobile devices in the field.

### 1.3 The Solution: Weather-Aware RAG
This project digitizes 125+ District Agriculture Contingency Plans (DACPs) and connects them to a live intelligence layer.



**Key Features:**
* **Semantic Search:** Natural language queries are mapped to specific agronomic strategies for drought, floods, and pests.
* **Real-Time Context:** Integration with Open-Meteo API injects live rainfall and evapotranspiration (ET0) data into the AI's "inference window" before it generates an answer.
* **Multi-Interface Deployment:** Accessible via a Developer CLI and a mobile-friendly **Telegram Bot**.

### 1.4 Core Data Architecture
The system relies on the **ICAR-CRIDA District Agriculture Contingency Plans**, structured as:
* **Part A (District Profiles):** Historical rainfall averages, soil types (e.g., shallow black vs. loamy), and land-use patterns.
* **Part B (Contingency Strategies):** Matrix-based recommendations for different "What-If" scenarios (e.g., monsoon delay, mid-season dry spells, or terminal heat stress).

---

### 📅 Project Status: v0.5.0 (Weather-Aware & Mobile-Ready)
The system currently covers 5 pilot states (Bihar, Odisha, Maharashtra, Rajasthan, Andhra Pradesh) with active expansion underway for Punjab, Karnataka, and Tamil Nadu.