<p align="center">
  <img src="Images/logo.png" width="120" alt="AgriEase logo">
</p>

<h1 align="center">🌱 AgriEase</h1>

<p align="center"><strong>Growing Smarter</strong></p>

<p align="center">
  AI-Powered Smart Agriculture &amp; Integrated Farm Management Platform
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-17-informational?logo=openjdk&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-4-success?logo=spring">
  <img alt="React" src="https://img.shields.io/badge/React-18-blue?logo=react">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-7-purple?logo=vite">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-lightgrey?logo=flask">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-red?logo=pytorch">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-blue?logo=postgresql">
  <img alt="Razorpay" src="https://img.shields.io/badge/Razorpay-Payments-007CFF?logo=razorpay">
</p>

<p align="center">
  <img src="Screenshots/Landing Page.png" width="90%" alt="AgriEase Landing Page">
</p>

---

## 📑 Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Solution](#solution)
- [Key Features](#key-features)
- [User Roles](#user-roles)
- [System Architecture](#system-architecture)
- [Application Workflows](#application-workflows)
- [AI Plant Disease Detection](#ai-plant-disease-detection)
- [AI Crop Advisor](#ai-crop-advisor)
- [Agricultural Marketplace](#agricultural-marketplace)
- [Equipment Rental](#equipment-rental)
- [GPS Land Measurement](#gps-land-measurement)
- [Weekly Crop Scheduling](#weekly-crop-scheduling)
- [Order & Delivery Management](#order--delivery-management)
- [Payment System](#payment-system)
- [Screenshots](#screenshots)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Database](#database)
- [Authentication & Security](#authentication--security)
- [Configuration](#configuration)
- [Getting Started](#getting-started)
- [Running the Application](#running-the-application)
- [API Overview](#api-overview)
- [Testing](#testing)
- [Limitations](#limitations)
- [Future Scope](#future-scope)
- [Engineering Highlights](#engineering-highlights)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)


---

## 🌱 Overview

AgriEase is a full-stack smart agriculture platform that connects **farmers**, **suppliers**, and **delivery agents** through a unified web application. It integrates agricultural commerce, equipment rental, AI-assisted crop and disease management, GPS-based land measurement, weekly scheduling, payment processing, and end-to-end delivery tracking.

The platform is built with a **Java Spring Boot** backend, a **React + Vite** frontend, and a **Python Flask** AI microservice for plant disease detection using a PyTorch CNN model trained on 39 crop-disease classes.

---

## 🎯 Problem Statement

Modern farming requires coordination across multiple domains — crop advisory, input procurement, equipment access, payments, and delivery logistics. Existing tools are often siloed: a farmer might use one app to check weather, another to buy supplies, and have no digital way to get AI-assisted disease diagnosis or coordinate deliveries. This fragmentation increases overhead, delays decisions, and leaves small-scale farmers underserved.

## 💡 Solution

AgriEase brings these capabilities together in one platform:

- **Marketplace** — browse, search, filter, and purchase agricultural products from verified suppliers.
- **Equipment rental** — rent farming equipment with booking workflows and status tracking.
- **AI disease detection** — upload a leaf image and receive disease diagnosis, confidence score, description, prevention steps, and supplement recommendations.
- **Crop advisory** — weather-aware crop suitability recommendations with AI-generated insights.
- **GPS land measurement** — map-based field boundary recording with area calculation.
- **Weekly crop scheduling** — structured task plans for crop management across growing periods.
- **Payment processing** — Razorpay integration for online payments, plus UPI and COD support.
- **Delivery management** — full order lifecycle from supplier confirmation through agent pickup, out-for-delivery, proof upload, and completion.
- **Role-based access** — secure JWT authentication for farmers, suppliers, and delivery agents.

---

## ✨ Key Features

| 🌾 Smart Agriculture | 🛒 Marketplace |
|---|---|
| AI crop advice with weather-driven recommendations | Product browsing with search and category filters |
| Leaf image disease detection (39 classes, PyTorch CNN) | Shopping cart with quantity management |
| GPS-based land measurement with area calculation | Checkout with Razorpay, UPI, and COD |
| Weekly crop scheduling with task breakdowns | Supplier-specific product listings |

| 🚜 Equipment | 📦 Delivery |
|---|---|
| Equipment rental listings by suppliers | Delivery agent dashboard with assigned orders |
| Rental booking with date selection | Delivery lifecycle: accept → pickup → out-for-delivery → delivered |
| Booking status tracking | Proof of delivery upload via Cloudinary |
| Equipment CRUD for suppliers | COD payment collection by agents |

| 🤖 AI & Chatbot | 👤 Profile & Account |
|---|---|
| Plant disease detection with supplement links | Multi-role user profiles (farmer, supplier, agent) |
| AI-powered crop advisory insights (Groq/xAI) | Role switching between farmer and supplier |
| AI chatbot for farming questions | Profile photo upload via Cloudinary |
| Fallback responses when AI keys are not configured | Account deletion |

---

## 👥 User Roles

| Role | Capabilities |
|---|---|
| **Farmer** | Browse marketplace, add to cart, checkout with multiple payment methods, book equipment, upload leaf images for disease detection, get crop recommendations, measure land via GPS, generate weekly schedules, track orders, cancel orders, manage profile |
| **Supplier** | List and manage products, list and manage rental equipment, view and manage incoming orders, confirm/reject orders, assign delivery agents, update order status, manage profile |
| **Delivery Agent** | View assigned deliveries, accept/reject delivery assignments, mark pickup, mark out-for-delivery, mark delivered, upload proof of delivery, collect COD payments, manage profile |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
  FE[React / Vite Frontend<br/>Port 5173] --> BE[Spring Boot Backend<br/>Port 8080]
  BE --> DB[PostgreSQL]
  BE --> AI[Flask AI Service<br/>Port 5000]
  AI --> PT[PyTorch CNN Model<br/>39 Disease Classes]
  BE --> CL[Cloudinary<br/>Image Uploads]
  BE --> WX[WeatherAPI<br/>Weather Data]
  BE --> RP[Razorpay<br/>Payment Gateway]
  FE --> GROQ[Groq / xAI API<br/>AI Chatbot]
```

### How the components connect

1. **Frontend → Backend**: React calls Spring Boot REST APIs via Axios. All authenticated requests include a JWT `Bearer` token.
2. **Backend → Database**: Spring Data JPA manages PostgreSQL with Hibernate `ddl-auto=update` for schema generation.
3. **Backend → Flask AI**: Disease diagnosis is forwarded from Spring Boot to Flask via `POST /predict-by-path` with the saved image path.
4. **Backend → External Services**: Razorpay for payment order creation/verification, WeatherAPI for crop advisor data, Cloudinary for delivery proof uploads.
5. **Frontend → AI Chatbot**: The React chatbot component calls Groq or xAI APIs directly from the browser for conversational AI features.

---

## 🔄 Application Workflows

### 1. Farmer Order Workflow

```mermaid
flowchart LR
  U[Farmer UI] -->|Create order| O[POST /farmer/orders]
  O --> P[Payment flow]
  P -->|Razorpay / UPI / COD| RP[Payment Processing]
  O --> S[Supplier confirmation]
  S --> A[Assign delivery agent]
  A --> T[Delivery lifecycle]
```

### 2. AI Disease Detection Workflow

```mermaid
flowchart LR
  F[Farmer uploads image] -->|POST /farmer/disease/analyze| BE[Spring Boot]
  BE -->|Saves image locally| FS[uploads/plant-images/]
  BE -->|POST /predict-by-path| AI[Flask AI Service]
  AI -->|Loads model| PT[PyTorch CNN]
  PT -->|Returns prediction| AI
  AI -->|disease + confidence + metadata| BE
  BE -->|Saves report to DB| DB[PostgreSQL]
  BE -->|Response with results| F
```

### 3. Delivery Workflow

```mermaid
flowchart LR
  SUP[Supplier confirms order] -->|POST /api/orders/{id}/confirm| BE[Backend]
  BE -->|Assign agent| AG[Delivery Agent]
  AG -->|Accept| ACCEPT[PUT /api/delivery/{id}/accept]
  ACCEPT -->|Pickup| PICK[PUT /api/delivery/{id}/pickup]
  PICK -->|Out for delivery| OFD[PUT /api/delivery/{id}/out-for-delivery]
  OFD -->|Delivered| DEL[PUT /api/delivery/{id}/delivered]
  DEL -->|Upload proof| PROOF[POST /api/delivery/{id}/upload-proof]
  PROOF --> CL[Cloudinary]
```

### 4. Crop Recommendation Workflow

```mermaid
flowchart LR
  F[Farmer asks for crop advice] -->|POST /farmer/smart/crop-advisor/recommendations| BE[Spring Boot]
  BE -->|Fetches weather data| WX[WeatherAPI]
  BE -->|Generates recommendations| SA[CropAdvisorService]
  SA --> DB[PostgreSQL]
  SA -->|Returns crop suggestions| BE
  BE -->|Response| F
```

---

## 🤖 AI Plant Disease Detection

The AI pipeline is implemented in `Agriease/Agriease/ai-backend/Flask Deployed App/`.

**How it works:**

1. Farmer uploads a leaf image through the React frontend.
2. Spring Boot saves the image to `uploads/plant-images/` on the backend server.
3. Spring Boot sends the saved image path to Flask via `POST /predict-by-path`.
4. Flask loads the PyTorch CNN model (`plant_disease_model_1_latest.pt`) and runs inference.
5. The model classifies the image into one of **39 disease classes** covering crops including Apple, Corn, Grape, Tomato, Potato, Pepper, Cherry, Peach, Strawberry, and more.
6. Flask looks up disease metadata from `disease_info.csv` and supplement data from `supplement_info.csv`.
7. The response includes: disease name, confidence percentage, description, prevention steps, supplement recommendation, and buy link.

**Key AI files:**

| File | Purpose |
|---|---|
| `app.py` | Flask application with `/predict`, `/predict-by-path`, and `/submit` endpoints |
| `CNN.py` | PyTorch CNN architecture (4 conv blocks → 39-class classifier) |
| `plant_disease_model_1_latest.pt` | Trained model weights (~200 MB, git-ignored) |
| `disease_info.csv` | Disease names, descriptions, and prevention steps |
| `supplement_info.csv` | Supplement names, images, and purchase links |

> **Note:** The model file is excluded from Git via `.gitignore` due to its size. It must be obtained separately.

---

## 🌾 AI Crop Advisor

The crop advisor uses weather data and location input to generate crop suitability recommendations.

- Backend exposes the smart agriculture APIs under `/farmer/smart/*`.
- `CropAdvisorService` fetches weather data via `WeatherGatewayService` and generates suitability scores.
- The frontend optionally enhances recommendations with AI-generated insights via Groq or xAI API calls (`geminiService.js`).
- Recommendations are persisted to PostgreSQL for history tracking.

---

## 🛒 Agricultural Marketplace

The marketplace supports:

- Product browsing with search and category filters.
- Product cards with pricing, category labels, and supplier information.
- A shopping cart with quantity management.
- Order summary and checkout with shipping address.
- Three payment methods: Razorpay (online), UPI, and Cash on Delivery.

---

## 🚜 Equipment Rental

- Suppliers can list equipment with name, description, daily rate, and availability.
- Farmers can browse available equipment and create bookings with date selection.
- Equipment CRUD operations (create, read, update, delete) are available to suppliers.
- Booking status tracking is available to farmers.

---

## 📍 GPS Land Measurement

Land measurement is implemented with a map-based tool (Leaflet) that:

- Records GPS boundary points on an interactive map.
- Calculates area in square meters and acres.
- Saves measurements with a field label for future reference.
- Displays measurement history.

---

## 📅 Weekly Crop Scheduling

- Generates structured weekly task plans for crop management.
- Supports multiple schedule strategies and crop types.
- Each week includes focus areas, tasks, guidance, and input types.
- Schedules are saved to PostgreSQL and viewable in history.
- Optional AI-generated plan summaries with optimization tips.

---

## 📦 Order & Delivery Management

AgriEase features an end-to-end multi-role delivery pipeline connecting **Farmers**, **Suppliers**, and **Delivery Agents**.

### Order Status Lifecycle

```
PENDING ──► CONFIRMED ──► ASSIGNED ──► PICKED_UP ──► OUT_FOR_DELIVERY ──► DELIVERED
   │                                                                      ├──► FAILED_DELIVERY
   └──► CANCELLED                                                         └──► RETURNED
```

### Role Responsibilities in Delivery

| Role | Actions & Permissions |
|---|---|
| **Farmer** | Place orders, track real-time delivery status timeline (`/api/orders/{id}/tracking`), cancel pending orders, view order history |
| **Supplier** | Confirm incoming orders (`/api/orders/{id}/confirm`), view available delivery agents (`/api/orders/delivery-agents/available`), assign agent to order (`/api/orders/{id}/assign-agent/{agentId}`) |
| **Delivery Agent** | View assigned deliveries (`/api/agent/orders`), accept/reject assignments (`/api/delivery/{id}/accept`), update status to pickup / out-for-delivery / delivered, upload proof of delivery photo to Cloudinary (`/api/delivery/{id}/upload-proof`), collect Cash-on-Delivery payments (`/api/delivery/{id}/collect-payment`) |

### Key Features
- **Auto-Sequenced Order Numbers**: Orders assigned formatted display numbers per farmer for easier user tracking.
- **Proof of Delivery**: Delivery agents upload a photo signature/image upon delivery, stored securely on Cloudinary.
- **COD Settlement**: Agents mark payments collected upon successful physical delivery.
- **Real-Time Tracking Timeline**: Visual milestone tracking available to both farmers and suppliers.


---

## 💳 Payment System

Three payment methods are supported:

| Method | Flow |
|---|---|
| **Razorpay (Online)** | Backend creates a Razorpay order → Frontend opens Razorpay checkout → Backend verifies payment signature |
| **UPI** | Order created → Farmer submits UPI transaction ID → Backend confirms payment |
| **Cash on Delivery** | Order created → Delivery agent collects payment on delivery |

Backend payment endpoints:

- `POST /payment/create-order` — create Razorpay order
- `POST /payment/verify` — verify Razorpay payment signature
- `POST /payment/confirm-upi` — confirm UPI payment
- `GET /payment/config` — retrieve Razorpay public key for frontend

---

## 📸 Screenshots

### Landing and Authentication
<p align="center">
  <img src="Screenshots/Landing Page.png" width="88%" alt="Landing Page">
</p>

<p align="center">
  <img src="Screenshots/Login.png" width="45%" alt="Login Screen">
  <img src="Screenshots/Register.png" width="45%" alt="Register Screen">
</p>

### Farmer Experience
<p align="center">
  <img src="Screenshots/Farmer dashboard.png" width="45%" alt="Farmer Dashboard">
  <img src="Screenshots/crop advisior.png" width="45%" alt="AI Crop Advisor">
</p>

### Marketplace and Cart
<p align="center">
  <img src="Screenshots/market.png" width="45%" alt="Marketplace">
  <img src="Screenshots/cart.png" width="45%" alt="Shopping Cart">
</p>

### AI Detection and Field Tools
<p align="center">
  <img src="Screenshots/Disease detection.png" width="45%" alt="AI Disease Detection">
  <img src="Screenshots/gps.png" width="45%" alt="GPS Land Measurement">
</p>

### Delivery and Order Tracking
<p align="center">
  <img src="Screenshots/agent 1.png" width="45%" alt="Delivery Agent Dashboard">
  <img src="Screenshots/order.png" width="45%" alt="Order Tracking">
</p>

### Additional Screenshots
<p align="center">
  <img src="Screenshots/shedule.png" width="45%" alt="Weekly Schedule">
  <img src="Screenshots/tool.png" width="45%" alt="Equipment / Tools">
</p>

<p align="center">
  <img src="Screenshots/crop.png" width="45%" alt="Crop Management">
  <img src="Screenshots/agent2.png" width="45%" alt="Delivery Agent View">
</p>

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| **Backend** | Java 17, Spring Boot 4, Spring Security, Spring Data JPA, JWT (jjwt 0.11.5), Lombok, RestTemplate |
| **Database** | PostgreSQL (primary), H2 (testing profile) |
| **Frontend** | React 18, Vite 7, Axios, React Router 7, Framer Motion, React Toastify, Leaflet, React-Leaflet, Recharts, jsPDF |
| **AI Service** | Python, Flask, PyTorch, Torchvision, Pillow, Pandas, Flask-CORS |
| **AI Chatbot** | Groq API (LLaMA 3.3 70B) or xAI API (Grok) — called from frontend |
| **Payment** | Razorpay (test mode) |
| **Cloud / Uploads** | Cloudinary (delivery proof, profile photos) |
| **Weather** | WeatherAPI (weatherapi.com) |
| **Build Tools** | Maven (backend), npm (frontend), pip (AI service) |

---

## 📂 Project Structure

```
Agriease/                          ← repository root
├── README.md                      ← this file
├── Images/                        ← logo and product/equipment images
│   ├── logo.png
│   ├── product/                   ← marketplace product images
│   └── Equimpent/                 ← equipment listing images
├── Screenshots/                   ← UI screenshots for documentation
├── database/                      ← SQL schema and migration scripts
│   ├── schema.sql
│   ├── manual_migration.sql
│   ├── add_supplier_products.sql
│   └── ...
├── docs/                          ← setup guides and documentation
├── scripts/
│   ├── python/                    ← DB utilities, test scripts, migration helpers
│   └── automation/                ← batch/PowerShell automation scripts
│
└── Agriease/                      ← application workspace
    ├── backend/                   ← Java Spring Boot backend
    │   ├── pom.xml
    │   ├── mvnw.cmd
    │   └── src/main/
    │       ├── java/com/agriease/
    │       │   ├── backend/
    │       │   │   ├── BackendApplication.java
    │       │   │   ├── config/        ← SecurityConfig, JwtFilter, JwtUtil
    │       │   │   ├── controller/    ← AuthController, FarmerController,
    │       │   │   │                     FarmerOrderController, SupplierController,
    │       │   │   │                     PaymentController, DiseaseController,
    │       │   │   │                     SmartAgricultureController, ProductController,
    │       │   │   │                     UserController
    │       │   │   ├── service/       ← AuthService, OrderService, DiseaseService,
    │       │   │   │                     RazorpayService, CropAdvisorService,
    │       │   │   │                     LandMeasurementService, WeeklyScheduleService,
    │       │   │   │                     EquipmentService, BookingService, ProductService,
    │       │   │   │                     WeatherGatewayService, UserAccountService
    │       │   │   ├── repository/    ← Spring Data JPA repositories
    │       │   │   ├── entity/        ← JPA entities (User, Order, Product, etc.)
    │       │   │   ├── dto/           ← Request/Response DTOs
    │       │   │   └── exception/     ← GlobalExceptionHandler, custom exceptions
    │       │   └── delivery/
    │       │       ├── controllers/   ← DeliveryAgentController, OrderDeliveryController
    │       │       ├── services/      ← DeliveryService
    │       │       ├── dto/           ← AgentOrderDto, OrderTrackingResponseDto, etc.
    │       │       ├── repositories/
    │       │       └── enums/         ← OrderStatus enum
    │       └── resources/
    │           ├── application.properties
    │           ├── application-h2.properties
    │           └── application-local.properties
    │
    ├── frontend/                  ← React + Vite frontend
    │   ├── package.json
    │   ├── vite.config.js
    │   ├── index.html
    │   ├── .env.example
    │   └── src/
    │       ├── App.jsx            ← routing and protected routes
    │       ├── main.jsx           ← entry point with providers
    │       ├── api/axios.js       ← Axios instance with JWT interceptors
    │       ├── auth/              ← AuthContext, ProtectedRoute
    │       ├── context/           ← CartContext, LanguageContext, ThemeContext
    │       ├── components/        ← DashboardLayout, Chatbot, WeatherWidget,
    │       │                         LoginForm, RegisterForm, LanguageSwitcher, etc.
    │       ├── pages/
    │       │   ├── Landing.jsx
    │       │   ├── AuthPage.jsx
    │       │   ├── farmer/        ← FarmerDashboard, FarmerHome, Market, Cart,
    │       │   │                     Checkout, Payment, Orders, FarmerDisease,
    │       │   │                     AICropAdvisor, LandMeasurement, WeeklySchedule,
    │       │   │                     Tools, Crops, FarmerProfile, OrderTracking
    │       │   ├── supplier/      ← SupplierDashboard, SupplierHome, SupplierProducts,
    │       │   │                     SupplierEquipment, SupplierOrders, SupplierProfile
    │       │   └── agent/         ← DeliveryAgentDashboard
    │       ├── services/          ← cloudinary, diseaseService, geminiService,
    │       │                         smartAgriService, weatherService
    │       ├── styles/            ← theme.css, dashboard.css, landing.css, Auth.css,
    │       │                         delivery-agent-dashboard.css
    │       └── utils/             ← geolocation, imageUtils, reverseGeocode
    │
    └── ai-backend/
        └── Flask Deployed App/    ← Python Flask AI service
            ├── app.py
            ├── CNN.py
            ├── requirements.txt
            ├── plant_disease_model_1_latest.pt  (git-ignored, ~200 MB)
            ├── disease_info.csv
            ├── supplement_info.csv
            └── templates/
```

---

## 🗄️ Database

The application uses **PostgreSQL** as the primary database. Hibernate's `ddl-auto=update` generates and updates the schema automatically on startup.

**Core tables** (managed via JPA entities):

| Table | Purpose |
|---|---|
| `users` | User accounts with role, contact info, farm/business details, profile photo |
| `user_roles` | Many-to-many user-role mapping (FARMER, SUPPLIER, DELIVERY_AGENT) |
| `products` | Supplier product listings |
| `equipment` | Supplier equipment rental listings |
| `bookings` | Equipment rental bookings |
| `orders` | Customer orders with shipping, payment, and status info |
| `order_items` | Line items within orders |
| `payments` | Payment records (Razorpay, UPI, COD) |
| `plant_disease_reports` | AI disease analysis results per user |
| `crop_recommendations` | Crop advisor recommendation records |
| `land_surveys` / `land_survey_points` | GPS land measurement data |
| `crop_schedules` / `crop_schedule_tasks` | Weekly crop schedule plans |
| `delivery_agents` | Delivery agent records |
| `delivery_tracking` | Delivery status tracking |

A reference schema is available at `database/schema.sql`. Additional SQL scripts for seeding data and migrations are in the `database/` directory.

---

## 🔐 Authentication & Security

| Aspect | Implementation |
|---|---|
| **Authentication** | JWT (JSON Web Tokens) via `jjwt` library |
| **Password Storage** | BCrypt hashing via Spring Security |
| **Token Handling** | Stateless sessions; JWT filter runs before `UsernamePasswordAuthenticationFilter` |
| **Token Payload** | Subject = user email, custom claim = active role |
| **Token Expiry** | Configurable via `jwt.expiration-ms` (default: 24 hours) |
| **CORS** | Configured for `localhost:5173`, `5174`, `5175` with credentials support |
| **Role-Based Access** | `@PreAuthorize` annotations on controllers; URL-pattern matching in `SecurityConfig` |
| **Role Switching** | Farmers and suppliers can switch roles via `POST /api/user/switch-role` |
| **Account Deletion** | Users can delete their own accounts via `DELETE /api/user/account` |

**Public endpoints** (no auth required):
- `POST /auth/register`
- `POST /auth/login`

All other endpoints require a valid JWT token in the `Authorization: Bearer <token>` header.

---

## ⚙️ Configuration

### Backend (`application.properties`)

The following properties must be configured. **Do not commit real secrets to version control.**

```properties
# Server
server.port=8080
server.servlet.context-path=/agriease

# Database (PostgreSQL)
spring.datasource.url=jdbc:postgresql://localhost:5432/agriease_dev
spring.datasource.username=your_db_username
spring.datasource.password=your_db_password
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA
spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect

# JWT
jwt.secret=your_base64_encoded_jwt_secret
jwt.expiration-ms=86400000

# Razorpay
razorpay.key.id=your_razorpay_key_id
razorpay.key.secret=your_razorpay_key_secret

# Weather API
weather.api.key=your_weather_api_key

# Cloudinary
cloudinary.cloud-name=your_cloudinary_cloud_name
cloudinary.upload-preset=your_cloudinary_upload_preset
```

**Spring Profiles:**

| Profile | Database | Use Case | Activate With |
|---|---|---|---|
| (default) | PostgreSQL (configured URL) | Production / hosted DB | `./mvnw.cmd spring-boot:run` |
| `local` | PostgreSQL `localhost:5432/agriease_dev` | Local development | `./mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"` |
| `h2` | H2 in-memory | Quick testing, no DB setup needed | `./mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=h2"` |

### Frontend (`.env`)

Copy the example environment file and fill in your keys:

```bash
cp .env.example .env
```

Required variables:

```env
# Groq API Key (for AI chatbot) — get from https://console.groq.com
VITE_GROK_API_KEY=your_groq_api_key

# Weather API Key — get from https://www.weatherapi.com/signup.aspx
VITE_WEATHER_API_KEY=your_weather_api_key

# Backend API URL
VITE_API_URL=http://localhost:8080
```

### AI Service

The Flask AI service uses local files only. No environment variables are needed. Ensure the model file `plant_disease_model_1_latest.pt` is placed in the `Flask Deployed App/` directory.

---

## 🚀 Getting Started

### Prerequisites

| Software | Version | Purpose |
|---|---|---|
| **Java JDK** | 17+ | Backend compilation and runtime |
| **Maven** | Bundled via `mvnw.cmd` | Backend dependency management |
| **Node.js** | 18+ | Frontend build and dev server |
| **npm** | 9+ | Frontend package management |
| **Python** | 3.8 – 3.10 recommended | AI service runtime |
| **pip** | Latest | AI service package management |
| **PostgreSQL** | 14+ | Application database (or use H2 profile for testing) |
| **Git** | Latest | Clone the repository |

### Clone the Repository

```bash
git clone https://github.com/your-username/Agriease.git
cd Agriease
```

### Database Setup

**Option A: PostgreSQL (recommended for full functionality)**

1. Install PostgreSQL and create a database:

```sql
CREATE DATABASE agriease_dev;
```

2. Update `Agriease/Agriease/backend/src/main/resources/application.properties` (or `application-local.properties`) with your database credentials.

3. The application will auto-create tables on first startup via `ddl-auto=update`.

4. (Optional) Seed sample products:

```bash
cd database
psql -U postgres -d agriease_dev -f add_supplier_products.sql
```

**Option B: H2 In-Memory (no database setup needed)**

Run the backend with the `h2` profile for quick testing. Data is lost on restart.

```powershell
cd Agriease/Agriease/backend
./mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=h2"
```

### Backend Setup

```powershell
cd Agriease/Agriease/backend
./mvnw.cmd clean install -DskipTests
```

### AI Service Setup

```powershell
cd "Agriease/Agriease/ai-backend/Flask Deployed App"
pip install -r requirements.txt
pip install flask-cors
```

> **Note:** `flask-cors` is required but not listed in `requirements.txt`. Install it separately as shown above.

> **Note:** The AI model file `plant_disease_model_1_latest.pt` (~200 MB) is git-ignored due to GitHub file size limits. If it is not present, you will need to obtain it separately. The AI disease detection feature will not work without this file.

### Frontend Setup

```powershell
cd Agriease/Agriease/frontend
npm install
copy .env.example .env
```

Edit `.env` and fill in your API keys.

---

## ▶️ Running the Application

Start all three services in separate terminals:

### 1. Backend (Spring Boot)

```powershell
cd Agriease/Agriease/backend
./mvnw.cmd spring-boot:run
```

Backend starts at: **http://localhost:8080/agriease**

### 2. AI Service (Flask)

```powershell
cd "Agriease/Agriease/ai-backend/Flask Deployed App"
python app.py
```

AI service starts at: **http://localhost:5000**

### 3. Frontend (Vite)

```powershell
cd Agriease/Agriease/frontend
npm run dev
```

Frontend starts at: **http://localhost:5173** (opens automatically in your browser)

### Service URLs Summary

| Service | URL | Notes |
|---|---|---|
| Frontend | `http://localhost:5173` | Vite dev server with hot reload |
| Backend API | `http://localhost:8080/agriease` | Spring Boot with `/agriease` context path |
| AI Service | `http://localhost:5000` | Flask dev server |
| H2 Console | `http://localhost:8080/agriease/h2-console` | Only available with `h2` profile |

---

## 🔌 API Overview

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/register` | Create a new user account |
| `POST` | `/auth/login` | Authenticate and receive JWT token |

### User Account

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/user/switch-role` | Switch active role (farmer ↔ supplier) |
| `DELETE` | `/api/user/account` | Delete own account |

### Farmer — Orders

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/farmer/orders` | Create a new order |
| `GET` | `/farmer/orders` | List farmer's orders |
| `PUT` | `/farmer/orders/{id}/cancel` | Cancel a pending order |
| `DELETE` | `/farmer/orders/{id}` | Delete an order |
| `POST` | `/farmer/orders/resequence` | Resequence display order numbers |

### Farmer — Marketplace & Equipment

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/farmer/products` | Browse marketplace products |
| `GET` | `/farmer/equipment` | List available rental equipment |
| `POST` | `/farmer/bookings` | Create equipment booking |
| `GET` | `/farmer/bookings` | List farmer's bookings |

### Farmer — AI & Smart Agriculture

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/farmer/disease/analyze` | Upload image for disease detection |
| `GET` | `/farmer/disease/reports` | Fetch disease analysis history |
| `POST` | `/farmer/smart/crop-advisor/recommendations` | Generate crop recommendations |
| `GET` | `/farmer/smart/crop-advisor/history` | Crop advisor history |
| `POST` | `/farmer/smart/land-measurements` | Save GPS land measurement |
| `GET` | `/farmer/smart/land-measurements` | List saved measurements |
| `POST` | `/farmer/smart/weekly-schedules` | Generate weekly crop schedule |
| `GET` | `/farmer/smart/weekly-schedules` | List weekly schedules |

### Farmer — Profile

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/farmer/profile` | Get farmer profile |
| `PUT` | `/farmer/profile` | Update farmer profile |

### Payment

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/payment/create-order` | Create Razorpay payment order |
| `POST` | `/payment/verify` | Verify Razorpay payment signature |
| `POST` | `/payment/confirm-upi` | Confirm UPI payment |
| `GET` | `/payment/config` | Get Razorpay public key for frontend |

### Supplier

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/supplier/orders` | List supplier's incoming orders |
| `PUT` | `/supplier/orders/{id}/status` | Update order status |
| `DELETE` | `/supplier/orders/{id}` | Delete an order |
| `POST` | `/supplier/products` | Add a new product |
| `GET` | `/supplier/products` | List supplier's products |
| `PUT` | `/supplier/products/{id}` | Update a product |
| `DELETE` | `/supplier/products/{id}` | Delete a product |
| `POST` | `/supplier/equipment` | Add equipment listing |
| `GET` | `/supplier/equipment` | List supplier's equipment |
| `PUT` | `/supplier/equipment/{id}` | Update equipment listing |
| `DELETE` | `/supplier/equipment/{id}` | Delete equipment listing |
| `GET` | `/supplier/profile` | Get supplier profile |
| `PUT` | `/supplier/profile` | Update supplier profile |

### Delivery

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/agent/orders` | Get agent's assigned orders |
| `GET` | `/api/agent/profile` | Get agent profile |
| `PUT` | `/api/agent/profile` | Update agent profile |
| `POST` | `/api/orders/{id}/confirm` | Supplier confirms order |
| `POST` | `/api/orders/{id}/assign-agent/{agentId}` | Assign delivery agent |
| `GET` | `/api/orders/delivery-agents/available` | List available delivery agents |
| `GET` | `/api/orders/{id}/tracking` | Get order tracking timeline |
| `PUT` | `/api/delivery/{id}/accept` | Agent accepts delivery |
| `PUT` | `/api/delivery/{id}/reject` | Agent rejects delivery |
| `PUT` | `/api/delivery/{id}/pickup` | Mark order picked up |
| `PUT` | `/api/delivery/{id}/out-for-delivery` | Mark out for delivery |
| `PUT` | `/api/delivery/{id}/delivered` | Mark delivered |
| `POST` | `/api/delivery/{id}/upload-proof` | Upload delivery proof image |
| `PUT` | `/api/delivery/{id}/collect-payment` | Collect COD payment |

### AI Service (Flask — Port 5000)

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/predict` | Upload image file directly for prediction |
| `POST` | `/predict-by-path` | Predict by local file path (used by Spring Boot) |

---

## 🧪 Testing

The repository includes Python utilities for scenario testing and order verification:

- `scripts/python/test_cancel_order.py` — test order cancellation flow
- `scripts/python/verify_order_status.py` — verify order status transitions
- `scripts/python/test_register.py` — test user registration
- `scripts/python/test_profile.py` — test profile operations
- `scripts/python/check_order_suppliers.py` — verify order-supplier associations

Additional database utilities in `scripts/python/`:

- `db_check.py`, `db_check_all.py` — database inspection
- `db_schema_check.py`, `show_table_columns.py` — schema verification
- `list_users.py`, `check_roles.py` — user and role queries
- `create_test_users.py` — seed test users
- `add_supplier_products.py` — seed supplier products

Automation scripts in `scripts/automation/`:

- `setup-prereqs.ps1` — install prerequisites
- `clear-all-orders.ps1` — clear all orders from database
- `migration-helper.bat` — run database migrations

---

## ⚠️ Limitations

- **No automated test suite** — the project does not include JUnit tests or frontend unit tests. Testing is done via Python helper scripts and manual verification.
- **AI model not in Git** — the PyTorch model file (~200 MB) exceeds GitHub limits and must be obtained separately.
- **Flask dependency versions** — `requirements.txt` pins older versions of Flask (1.1.2), PyTorch (1.8.1), and other packages. Newer Python versions (3.12+) may not be compatible.
- **`flask-cors` missing from requirements** — must be installed separately: `pip install flask-cors`.
- **Hardcoded Cloudinary config** — the Cloudinary cloud name and upload preset are hardcoded in the frontend `cloudinary.js` service.
- **Development-only CORS** — CORS is configured for `localhost` origins only.
- **No HTTPS** — all services run over HTTP in development.
- **Single-node deployment** — no containerization (Docker) or orchestration is currently configured.

---

## 🔮 Future Scope

- Docker Compose setup for one-command deployment of all three services.
- JUnit and React Testing Library test suites.
- Real-time order tracking with WebSocket notifications.
- Multilingual UI expansion (currently supports language switching via `LanguageContext`).
- Voice-assisted navigation for farmers (schema supports `voice_assist_enabled` flag).
- Market price integration for real-time crop pricing.
- Mobile-responsive progressive web app (PWA) packaging.
- CI/CD pipeline with GitHub Actions for automated builds and deployment.

---

## 💻 Engineering Highlights

| Area | Implementation |
|---|---|
| **Multi-module backend** | Separate `com.agriease.backend` and `com.agriease.delivery` packages with `scanBasePackages` covering both |
| **Stateless auth** | JWT-based authentication with custom filter chain, no server-side sessions |
| **Role-based security** | `@PreAuthorize` annotations on every controller; URL-pattern rules in `SecurityConfig` |
| **Multiple Spring profiles** | Default (Supabase PostgreSQL), `local` (local PostgreSQL), `h2` (in-memory) |
| **AI microservice** | Separate Flask service communicating via REST; CNN model inference decoupled from main backend |
| **Multi-provider AI chatbot** | Frontend `geminiService.js` supports Groq, xAI, and fallback responses |
| **Internationalization** | `LanguageContext` with extensive translation support |
| **Theme system** | Dark/light mode via `ThemeContext` with CSS custom properties |
| **Delivery workflow** | Complete state machine: PENDING → CONFIRMED → ASSIGNED → PICKED_UP → OUT_FOR_DELIVERY → DELIVERED |
| **Payment flexibility** | Three payment methods (Razorpay, UPI, COD) with separate flows and verification |
| **Global error handling** | `GlobalExceptionHandler` with custom exception classes |
| **PDF generation** | `jsPDF` integration for exportable reports |
| **Map integration** | Leaflet + React-Leaflet for GPS field boundary recording |

---

## 📚 Documentation

Additional documentation is available in the `docs/` directory:

| Document | Topic |
|---|---|
| `docs/DATABASE_FIX_GUIDE.md` | Database troubleshooting and fixes |
| `docs/WEATHER_WIDGET_SETUP.md` | Weather widget API setup |
| `docs/SUPABASE_CONFIG.md` | Supabase database configuration |
| `docs/CLEAR_ORDERS_README.md` | How to clear test orders |
| `docs/check_auth.html` | Browser-based auth debugging tool |

Additional documentation within `Agriease/Agriease/`:

| Document | Topic |
|---|---|
| `CANCEL_ORDER_FEATURE.md` | Order cancellation implementation details |
| `PAYMENT_GATEWAY_UPDATED.md` | Payment gateway integration details |
| `PAYMENT_SETUP.md` | Razorpay setup guide |
| `frontend/CHATBOT_SETUP.md` | AI chatbot configuration guide |

---

## 🤝 Contributing

Contributions are welcome. To contribute:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes: `git commit -m "Add your feature"`.
4. Push to the branch: `git push origin feature/your-feature`.
5. Open a Pull Request.

Please ensure your changes do not break existing functionality and follow the existing code style.

---

## 📄 License

This repository does not currently specify a license file.

---

## 👨‍💻 Author

**Abhay Kharat**
