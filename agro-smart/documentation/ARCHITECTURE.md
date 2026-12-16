# AGRO SMART: System Architecture

AI Powered Smart Agriculture Monitoring System

## 1. Overview

```mermaid
flowchart LR
    APP["Flutter app<br/>(Web + Android)"]
    DEV["ESP32 device"]
    SIM["Python sensor simulator"]
    API["Spring Boot API :8080<br/>(single entry point)"]
    DB[("MySQL :3306")]
    AI["FastAPI disease service :8000<br/>TensorFlow"]
    OW["OpenWeather API"]

    APP -- "REST + JWT" --> API
    DEV -- "REST + device key" --> API
    SIM -- "REST + device key" --> API
    API -- "JPA" --> DB
    API -- "image (internal REST)" --> AI
    API -- "HTTPS" --> OW
```

**Core rule:** clients talk only to Spring Boot. The app never calls MySQL, the AI service or OpenWeather directly. API keys stay on the server, and security is enforced in one place.

## 2. Components

| Component | Technology | Responsibility |
|---|---|---|
| App | Flutter (Dart) | Screens for farmers and admin, charts, image capture and upload |
| Backend | Java 21, Spring Boot 4.x, Maven | Auth, business logic, alerts, integrations |
| Database | MySQL 8.4 | Persistent data |
| AI service | Python 3.12, FastAPI, TensorFlow | Leaf image classification |
| Device | ESP32, DHT22, DS18B20, capacitive soil moisture sensor | Air temperature, humidity, soil temperature, soil moisture |
| Simulator | Python | Sends the same JSON as the ESP32 |
| Weather | OpenWeather (current + 5 day / 3 hour forecast) | Weather data and rain alerts |

PHP is left out. Spring Boot covers every requirement, and a second backend would add setup and security work without adding a feature.

## 3. Backend layering

```
HTTP request
  -> Security filter (JWT or device key)
  -> Controller   validates input DTOs
  -> Service      business rules, transactions
  -> Repository   Spring Data JPA
  -> Entity       MySQL tables
```

Controllers never return entities. All errors go through one global exception handler. Every farmer query is scoped to the logged-in user, so one farmer cannot read another's farm by changing an ID.

## 4. Data flows

### 4.1 Sensor reading
1. The ESP32 or simulator posts to `POST /api/sensors/readings` with an `X-Device-Key` header.
2. The backend validates ranges and stores the reading with its source (`DEVICE` or `SIMULATED`).
3. The alert service compares it with thresholds.
4. A new alert is created only if no unresolved alert of that type exists for the field.
5. The app polls for the latest readings and unread alerts.

### 4.2 Disease detection
1. The app uploads a leaf image to Spring Boot.
2. The backend checks file type and size, then forwards it to the AI service.
3. The AI service returns the predicted class and confidence.
4. The backend adds symptoms, prevention and treatment text, stores the result and raises an alert if diseased.

### 4.3 Weather
The backend looks up the farm's coordinates, calls OpenWeather, caches the response for a short period and derives farming suggestions (for example, delay irrigation when rain is likely).

### 4.4 Fertilizer recommendation
A rule engine compares the soil test values with crop requirements held in a reference table. Each rule records its source (state agricultural university or ICAR guidance).

## 5. Honesty rules

| Situation | Behaviour |
|---|---|
| AI model not loaded | Response is marked `DEMO_MODE`; no disease or confidence is reported |
| Low model confidence | Result is shown as "uncertain", with advice to retake the photo or ask an expert |
| No weather API key | Sample data, clearly labelled |
| Simulated sensor data | Labelled "Simulated" on screen |
| Missing soil test (N, P, K, pH) | General advice only, no dosage |

The fertilizer module is rule-based, not machine learning, and should be described that way.

### Known limits of the disease model
The planned model is MobileNetV2 transfer learning on PlantVillage (38 classes, 14 crops). It does not include rice, sugarcane, cotton, banana or coconut. Its images were taken against plain backgrounds, so accuracy on field photos will be lower than test accuracy. A confidence threshold reduces wrong answers but cannot reliably reject every non-leaf image.

## 6. Security

- Passwords hashed with BCrypt.
- Short-lived JWT access tokens; roles `FARMER` and `ADMIN`.
- Public registration creates farmers only. The admin account is seeded.
- Password reset uses a hashed, single-use, expiring token sent by email.
- Each sensor device has its own key, stored hashed.
- Secrets come from environment variables. `.env` is never committed.

## 7. Folder structure

```
agro-smart/
├── README.md
├── .gitignore
├── .env.example
├── frontend/
│   └── flutter_app/
│       ├── pubspec.yaml
│       ├── assets/images/
│       └── lib/
│           ├── main.dart
│           ├── core/          # theme, router, API client, token storage
│           ├── widgets/       # reusable cards, charts, inputs
│           └── features/      # auth, dashboard, crops, sensors, disease,
│                              # weather, fertilizer, alerts, profile, admin
├── backend/
│   └── springboot/
│       ├── pom.xml
│       └── src/
│           ├── main/java/com/agrosmart/
│           │   ├── AgroSmartApplication.java
│           │   ├── config/
│           │   ├── security/
│           │   ├── controller/
│           │   ├── service/
│           │   ├── repository/
│           │   ├── entity/
│           │   ├── dto/
│           │   ├── exception/
│           │   └── client/    # AI service and OpenWeather clients
│           ├── main/resources/application.yml
│           └── test/java/com/agrosmart/
├── ai-service/
│   └── disease_detection/
│       ├── app.py
│       ├── train.py
│       ├── requirements.txt
│       ├── disease_info.json
│       └── model/             # weights, not committed if large
├── database/
│   ├── schema.sql
│   └── sample_data.sql
├── iot/
│   ├── esp32/agro_sensor/agro_sensor.ino
│   └── sensor_simulator/simulator.py
└── documentation/
    ├── ARCHITECTURE.md
    ├── API.md
    ├── SETUP.md
    └── postman_collection.json
```

## 8. Build order

| # | Module | Done when |
|---|---|---|
| 1 | Architecture and structure | You approve this document |
| 2 | Database | Scripts load into MySQL without errors |
| 3 | Spring Boot core | Project builds and starts; farm, field and crop APIs work |
| 4 | Authentication | Register, login, reset and role checks pass tests |
| 5 | Flutter app | All screens navigate and use the available APIs |
| 6 | AI disease detection | A real leaf image returns a real prediction |
| 7 | IoT | Simulator data appears on the dashboard and raises alerts |
| 8 | Weather | Current and 5 day forecast for a farm |
| 9 | Fertilizer | Recommendations with sources |
| 10 | Integration and API tests | Full demo path works end to end |
| 11 | Setup guide and GitHub polish | A fresh clone runs by following the README |

## 9. Tools to install

JDK 21, Maven, MySQL 8.4, Flutter SDK, Python 3.12, Git, Postman, and Arduino IDE (only with real hardware).
