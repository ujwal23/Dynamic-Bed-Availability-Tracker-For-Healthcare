# 🏥 Dynamic Bed Availability Tracker for Healthcare

A real-time **hospital bed management and emergency response system** built using **queuing theory, geolocation services, and AI-based chatbot assistance**.  
This project dynamically tracks and allocates hospital beds to patients based on proximity, urgency, and real-time availability, enhancing coordination and reducing treatment delays in healthcare systems.

---

## 🚀 Features

- 🩺 **Real-Time Bed Availability Tracking** – Continuously monitors and updates hospital bed status using live databases.  
- 📍 **Geolocation-Based Hospital Recommendations** – Suggests the nearest hospital with available beds using **Geopy** and **Folium**.  
- ⚖️ **Queuing Model Integration** – Applies queuing theory for fair and efficient bed allocation during high-demand periods.  
- 💬 **AI-Powered Chatbot (Gemini API)** – Provides first-aid and preliminary triage advice based on patient symptoms.  
- 🧭 **Dual Interfaces** – 
  - **Patient Portal** – for bed search, booking, and chatbot access.  
  - **Hospital Admin Dashboard** – for managing bed occupancy and patient discharge.  
- ☁️ **Cloud-Based Storage** – Secure and scalable backend powered by **MongoDB** with real-time data synchronization.  
- 🔐 **Authentication and Validation** – Secure admin login with SHA-256 encryption and error-handled database operations.

---

## 🧩 System Architecture

The project is built as a modular, web-based platform using a layered architecture:

| Layer | Description |
|--------|--------------|
| **Frontend (UI)** | Built using **Streamlit**, providing an intuitive and responsive web interface for patients and admins. |
| **Backend Logic** | Python-based server managing booking logic, real-time updates, and API integration. |
| **Database Layer** | **MongoDB** stores hospital data, user records, and booking information. |
| **Mapping & Analytics** | **Geopy** computes distances, while **Folium** renders hospital and patient locations on an interactive map. |
| **AI Chatbot** | Integrated via **Google Gemini API**, with a fallback rule-based system for offline responses. |

---

## ⚙️ Technology Stack

| Component | Technology |
|------------|-------------|
| **Programming Language** | Python |
| **Web Framework** | Streamlit |
| **Database** | MongoDB (PyMongo) |
| **Mapping & Distance Calculation** | Folium, Geopy |
| **Chatbot / AI Integration** | Google Gemini API |
| **Security** | SHA-256, bcrypt (optional) |
| **Data Structures & Logic** | Queuing Theory Model for Bed Allocation |

---

## 🏗️ Functional Overview

### 🧑‍🤝‍🧑 Patient Interface
- Enter symptoms and location to find nearby hospitals.
- View live map of hospitals with available beds.
- Book beds instantly with real-time confirmation.
- Access AI chatbot for first-aid advice.

### 🏥 Hospital Admin Dashboard
- Update bed availability and discharge records.
- Manage bookings with live data synchronization.
- View patient queue and optimize resource allocation.

---

## 📊 Core Algorithms

| Module | Technique | Purpose |
|---------|------------|----------|
| **Bed Allocation** | Queuing Theory (Multi-Server Model) | Dynamically allocates beds based on patient inflow and hospital capacity. |
| **Distance Optimization** | Geodesic Distance (Geopy) | Calculates shortest path between patient and hospitals. |
| **AI Chatbot** | Gemini API + Rule-Based Fallback | Provides real-time medical advice and triage suggestions. |

---

## 🧠 Workflow Overview

1. **Patient Input** – User submits symptoms and location.  
2. **Backend Processing** – System fetches hospital data from MongoDB.  
3. **Queuing Logic** – Evaluates bed availability and proximity using queuing model.  
4. **Recommendation** – Displays nearest hospital with available bed on the map.  
5. **Booking Confirmation** – Updates database atomically to prevent overbooking.  
6. **Chatbot Assistance** – Provides immediate first-aid guidance via Gemini API.  
7. **Admin Panel Update** – Reflects bed status changes in real time.

---

## 🧩 System Design Components

- **Patient Class** – Stores patient ID, location, and symptoms.  
- **Hospital Class** – Maintains bed count, location, and availability status.  
- **Booking Class** – Handles bed allocation, booking ID generation, and record linkage.

---

## 📈 Key Outcomes

- Reduced patient wait times and improved hospital coordination.  
- Optimized bed usage during emergencies or peak admissions.  
- Enhanced accessibility to first-aid information through AI chatbot.  
- Demonstrated scalability and resilience for urban healthcare systems.  

---



