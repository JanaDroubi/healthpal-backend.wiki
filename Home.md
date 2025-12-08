# Welcome to the healthPal wiki!🩺
![Teal and White Modern Healthcare Presentation](https://github.com/user-attachments/assets/41400f84-2d98-4271-a955-2d9b828ee55f)
***
## Overview
**HealthPal** is a unified digital healthcare platform built to support Palestinians facing severe medical access challenges due to conflict, displacement, and the disruption of traditional healthcare systems.
The platform brings together **patients, doctors, donors, NGOs, medical volunteers, and humanitarian partners** into one secure ecosystem that ensures continuity of care—even in emergency or low-resource environments.

HealthPal focuses on making essential healthcare services reachable, transparent, and reliable.
It supports remote consultations, treatment sponsorships, medicine coordination, NGO missions, and AI-based medical assistance—while ensuring high privacy, safety, and data protection standards.

The platform is designed to adapt to real-life constraints in Palestine, including limited connectivity, damaged medical infrastructure, and shortages in medication and specialists. Through collaboration, smart automation, and accessible digital tools, HealthPal helps bridge critical gaps in healthcare delivery and strengthens community resilience.

## Core Features:

**1. Remote Medical Consultations**

HealthPal enables patients to access certified doctors online through video, audio, or chat—designed to work even in low-connectivity environments. Integrated translation support ensures smooth communication between local patients and international doctors.

**2. Medical Sponsorship System**

The platform connects donors with verified medical cases, allowing them to sponsor life-saving treatments with full transparency. Every donation is tracked through clear progress updates, invoices, and patient recovery reports.

**3. Medication & Equipment Coordination**

Users can request urgent medications or medical equipment, and NGOs, volunteers, and pharmacies can respond in real time. A shared inventory helps distribute scarce supplies efficiently during crises.

**4. Health Education & Public Health Alerts**

HealthPal provides accessible health guides tailored to local needs, empowering families with essential medical knowledge. Real-time alerts notify communities about outbreaks, environmental hazards, and urgent health risks.

**5. Mental Health & Trauma Support**

The platform offers trauma-focused counseling and safe spaces for individuals dealing with stress, grief, and conflict-related trauma. Anonymous chat options help users seek support without fear of stigma.

**6. Partnerships with NGOs & Medical Missions**

HealthPal collaborates with local and international NGOs to coordinate clinics, surgical missions, and emergency relief efforts. Verified organizations can manage missions, schedule appointments, and connect with volunteers directly through the platform.

## Additional Features:

**1. AI Medical Assistant (Gemini-Powered)**

HealthPal includes an intelligent AI assistant that analyzes symptoms, suggests possible conditions, and provides medication recommendations. This feature is powered by Google Gemini, offering fast, reliable, and safe medical guidance for users.

**2. Vaccination Tracking & Reminders**

The platform helps families track vaccination schedules for children and adults, ensuring no dose is missed. Users receive automated reminders based on age, vaccine type, and health guidelines.

**3. Real-Time Messaging System (Socket.io)**

HealthPal supports instant communication between patients, doctors, and volunteers through a real-time messaging engine built with Socket.io. This ensures fast, stable, and secure message delivery even during high-traffic emergencies.

**4. External API Integrations**


**OpenFDA API Integration**

**Base URL:** `https://api.fda.gov`

**API Type:** Public REST API

**Authentication**: None required (free, open access)

**Rate Limits:**

* 240 requests per minute
* 120,000 requests per day

**Why OpenFDA?**

The **FDA (U.S. Food and Drug Administration)** is a trusted, authoritative source for medical information. **OpenFDA** provides:

* ✅ Official vaccine data from the U.S. government
* ✅ Adverse event reporting from real-world usage
* ✅ No API key required - completely free
* ✅ Well-documented and reliable endpoints
* ✅ Updated regularly with latest information

**Endpoints Used**

**1. Drug Label Search**

`GET https://api.fda.gov/drug/label.json`

**Parameters:**

* search - Query string for vaccine name
* limit - Number of results to return

**Purpose:** Search for vaccine information including brand names, manufacturers, and indications.

**2. Adverse Events**

`GET https://api.fda.gov/drug/event.json`

**Parameters:**

* search - Vaccine name to search
* count - Field to count (reactions)
* limit - Number of results

**Purpose:** Get reported side effects and adverse reactions for specific vaccines.

**Integration Benefits**

* Real-time Data - Always up-to-date vaccine information
* Authoritative Source - FDA is the official U.S. health authority
* No Maintenance - External database maintained by government
* Enhanced Trust - Official data builds user confidence
* Educational Value - Helps users make informed decisions



HealthPal integrates with several third-party APIs to enhance medical services and provide more accurate, real-time information.
(Text to be added later.)

## Project Architecture:

The **HealthPal** Backend follows a **layered** architecture designed for scalability, maintainability, and clean separation of concerns.
The system is organized into clear, independent layers—each responsible for a specific technical role—while all modules connect to a unified authentication and user-management core.

_**Architecture Layers**_

* **Routes Layer**

Defines API endpoints and handles HTTP requests. Located in `/routes`.

* **Controllers Layer**

Processes requests, validates data, and triggers business logic. Located in `/controllers`.

* **Services Layer**

Contains reusable business logic and helper operations. Located in `/services`.

* **Middleware Layer**

Handles authentication, authorization, and request processing. Located in `/middleware`.

* **Data Layer**

MySQL connection, transactions, and queries. Located in `/config`.

_**Overall Flow**_

     Client → Routes → Middleware → Controllers → Services → Database → Response

This structure makes HealthPal **extensible, maintainable, and ready for production**, with each feature operating independently while sharing a unified core.

## Tools used in the project:


<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/d26a0f1c-2f31-4b57-aa1b-49eca767075d" /> 
   <img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/bd563622-cdad-49e2-ad3c-8ac4a39c4f4b" />
   <img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/9111e371-02fc-47dd-a916-32fef50e5884" />
   <img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/362715f2-a5b1-4f88-aa0f-25c3e86224d9" />


## Why Nodejs?

Nodejs was chosen for the HealthPal backend because it delivers **high performance**, **real-time communication**, and **excellent scalability**. Its non-blocking architecture allows the server to handle thousands of concurrent requests efficiently, which is essential for a multi-module healthcare platform.

Nodejs also provides a **rich ecosystem** (npm), **fast development**, **native JSON handling**, and **strong support for real-time** features such as consultation chat, therapy messaging, and notifications.
Its modular structure fits HealthPal’s architecture perfectly, making future expansion and maintenance clean and manageable.




## File Structure:

The following diagram provides an overview of the HealthPal backend file structure, showcasing how the project is organized into modules for configuration, routing, controllers, services, and utilities. This structure ensures clean code separation, scalability, and ease of maintenance.


     HEALTHPAL-BACKEND/
     │
     ├── config/           # Environment configurations and database setup
     ├── constants/        # Global constants used across the project
     ├── controllers/      # Route controllers handling API logic
     ├── messages/         # HTML message templates used for consultations
     ├── middleware/       # Authentication and request-handling middleware
     ├── routes/           # API route definitions
     ├── services/         # Business logic and reusable service functions
     ├── socket/           # Realtime communication (Socket.io) logic
     ├── utils/            # Helper utilities and common functions
     │
     ├── .env              # Environment variables
     ├── .env.example      # Sample environment configuration
     ├── .gitignore        # Git ignored files
     ├── package.json      # Project dependencies and scripts
     ├── package-lock.json # Locked dependency versions
     ├── README.md         # Project documentation
     └── server.js         # Application entry point



## API Documentation:

[APIs Documentation](https://docs.google.com/document/d/1Tovc-5J1Piis9skk8etRtDHxm1Ah-wjXX0mZMt1LAHU/edit?usp=sharing)

## Report for HealthPal Project:

## Demo:

You can explore a walkthrough of HealthPal’s main features through the demo link below.

[HEALTHPAL's DEMO](https://drive.google.com/drive/folders/13wu2GaxWr8ZKkp5FwVSc91UlvtNaHkxO)

## Project database UML:

For a clearer and high-quality view of the UML diagram, please download the PDF using the link:
[HealthPAL UML Diagram](https://drive.google.com/file/d/1mF1v_4XgHuVHDV_Kj9XopEWMAN-4sQl_/view?usp=sharing)

<img alt="Untitled (19)" src="https://github.com/user-attachments/assets/cecf5cb5-476a-4b68-be7a-950bf4ac9152" />
