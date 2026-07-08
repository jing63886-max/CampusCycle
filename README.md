# CampusCycle - Campus Second-hand AI Trading & Traceability System

A campus second-hand trading platform designed for Shanghai University's three campuses (Baoshan, Jiading, Yanchang), integrating multiple AI features to enhance trading efficiency and trust.

## AI Core Features

- **AI Smart Pricing** — Dynamic pricing based on item condition, market supply/demand, seasonality, and credit score
- **AI Bargaining Assistant** — Intelligent price negotiation suggestions based on historical transaction data and item condition
- **AI Smart Recommendations** — Personalized product recommendations using TF-IDF keyword matching
- **AI Risk Warning** — Alerts for abnormal prices and suspicious transactions
- **AI Demand Matching** — Automated matching analysis between buyers' requests and sellers' listings

## Technical Architecture

### Implemented (Frontend Prototype)

- **Frontend**: High-fidelity prototype built with pure HTML / CSS / JavaScript
- **Data Persistence**: localStorage for client-side data storage
- **Cross-platform**: Mobile-responsive design, works in any modern browser

### Planned Architecture (Design Phase)

- **Frontend**: uni-app cross-platform framework
- **Backend**: Spring Boot + MyBatis
- **Database**: MySQL + Redis caching
- **AI Service**: Python Flask (independent microservice)

## File Structure

```
CampusCycle/
├── prototype/
│   └── index.html              # High-fidelity frontend prototype (open in browser to try)
├── CampusCycle报告Final.docx    # Full project report
├── CampusCycle_答辩问答准备.docx # Q&A preparation document
├── CampusCycle_答辩PPT.pptx     # Presentation slides
└── README.md                   # This file
```

## Quick Start

Open `prototype/index.html` in any modern browser to experience the full prototype. No dependencies required — it's a pure HTML/CSS/JS single-page application with mobile support.

## Project Highlights

- Zero-dependency high-fidelity frontend prototype
- Complete campus second-hand trading workflow (browse, post, chat, AI pricing, order management)
- Five AI-powered features with interactive UI demonstrations
- Mobile-responsive design with glassmorphism UI
- localStorage-based data persistence
