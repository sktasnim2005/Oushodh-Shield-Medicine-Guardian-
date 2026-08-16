# Oushodh-Shield (Medicine Guardian)

## AI-Powered Medicine Authentication & Counterfeit Detection System

---

## Project Overview

|                       |                                                                                                                                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Purpose**           | A web-based medicine authentication and counterfeit-detection platform designed to help consumers, manufacturers, administrators, and drug inspectors verify medicines and identify suspicious products. |
| **Primary Users**     | Consumers, Manufacturers, Drug Inspectors, and Administrators                                                                                                                                            |
| **Technology**        | HTML5, CSS3, Vanilla JavaScript, Bootstrap 5, PHP 8+, MySQL, Python, TensorFlow/Keras, EfficientNet-B0, OpenCV, Flask                                                                                    |
| **Authentication**    | Unique encrypted Code128 barcode + AI-powered package-image verification                                                                                                                                 |
| **Development Model** | Agile, incremental, one-week sprint development                                                                                                                                                          |
| **Deployment Target** | Local development on macOS using PHP Built-in Server, MySQL Server, and Python/Flask                                                                                                                     |
| **Core Goal**         | Provide a trustworthy second-level verification mechanism for medicines while creating an analytics and reporting platform for manufacturers and regulators.                                             |

---

# The System on One Screen

```mermaid
flowchart LR
    A["1 · REGISTER<br/>Medicine + Manufacturer"] -->
    B["2 · GENERATE<br/>Unique Code128 Barcode"]

    B --> C["3 · DISTRIBUTE<br/>Barcode on Package"]

    C --> D["4 · VERIFY<br/>Consumer Scans Barcode"]

    D --> E{"Barcode Valid?"}

    E -- "No" --> F["INVALID / SUSPICIOUS"]
    E -- "Yes" --> G["5 · CHECK SCAN HISTORY"]

    G --> H["6 · OPTIONAL AI VERIFICATION<br/>Upload Package Image"]

    H --> I["Flask AI API"]
    I --> J["OpenCV<br/>Preprocessing"]
    J --> K["EfficientNet-B0"]
    K --> L["Similarity + Confidence"]

    L --> M["7 · FINAL VERIFICATION"]

    M --> N["GENUINE"]
    M --> O["SUSPICIOUS"]
    M --> P["COUNTERFEIT"]

    N --> Q["8 · SAVE HISTORY<br/>+ REWARD USER"]
    O --> R["9 · CREATE ALERT"]
    P --> R

    R --> S["10 · ADMIN / INSPECTOR<br/>INVESTIGATION"]

    classDef blue fill:#dbeafe,stroke:#3b82f6,color:#0f172a
    classDef green fill:#dcfce7,stroke:#22c55e,color:#0f172a
    classDef amber fill:#fef3c7,stroke:#f59e0b,color:#0f172a
    classDef red fill:#fee2e2,stroke:#ef4444,color:#0f172a
    classDef purple fill:#f3e8ff,stroke:#a855f7,color:#0f172a

    class A,B,C blue
    class D,G,H,I,J,K,L purple
    class E,M amber
    class N,Q green
    class F,O,P,R red
    class S blue
```

| Step            | What happens                                                   | Module                 |
| --------------- | -------------------------------------------------------------- | ---------------------- |
| **Register**    | Manufacturer registers medicine, batch and package information | Manufacturer Portal    |
| **Generate**    | System generates a unique encrypted Code128 barcode            | Barcode Engine         |
| **Verify**      | Consumer scans barcode                                         | Consumer Portal        |
| **Validate**    | System checks existence, validity and scan history             | Verification Engine    |
| **Analyze**     | Consumer optionally uploads package image                      | AI Verification        |
| **Predict**     | EfficientNet-B0 compares package characteristics               | Flask AI API           |
| **Decide**      | System combines barcode and AI evidence                        | Verification Engine    |
| **Alert**       | Suspicious cases generate reports/notifications                | Reporting System       |
| **Investigate** | Inspector/admin investigates suspicious medicines              | Inspector/Admin Portal |
| **Reward**      | Legitimate verification/reporting earns points                 | Reward System          |

---

# 1. Product Scope

## 1.1 Core Verification Model

Oushodh-Shield uses **two complementary verification levels**.

### Level 1 — Code128 Barcode Authentication

Every registered medicine batch/package receives a unique encrypted Code128 barcode.

The barcode represents a secure verification identifier.

When a consumer scans it, the system checks:

* Whether the barcode exists
* Whether it belongs to a registered medicine
* Whether the barcode is active
* Whether the associated batch is valid
* Whether the medicine has expired
* How many times the barcode has been scanned
* Previous scan locations
* Suspicious duplicate activity
* Recall status

### Level 2 — AI Package Verification

The consumer can upload a photograph of the medicine package.

The image is sent from PHP to the separate Flask AI service.

```text
Consumer
   ↓
PHP Backend
   ↓
Flask REST API
   ↓
OpenCV Preprocessing
   ↓
EfficientNet-B0
   ↓
Feature Extraction
   ↓
Similarity Comparison
   ↓
Authenticity / Confidence Result
   ↓
PHP Backend
   ↓
Consumer
```

The AI result includes:

* Similarity Percentage
* Authenticity Score
* Confidence Score
* Prediction
* Possible Genuine
* Possible Counterfeit

---

# 2. Technology Architecture

## 2.1 Frontend

* HTML5
* CSS3
* Vanilla JavaScript
* Bootstrap 5 for responsive grid/layout
* Chart.js
* SweetAlert2
* Font Awesome

## 2.2 Backend

* PHP 8+
* Raw PHP
* PDO
* PHP Sessions
* MVC-like architecture
* REST-style internal endpoints
* CSRF protection
* Role-based authorization

## 2.3 Database

* MySQL
* Designed using MySQL Workbench
* Normalized relational schema
* Foreign keys
* Indexing
* Transaction support

## 2.4 AI

* Python
* TensorFlow/Keras
* EfficientNet-B0
* ImageNet pretrained weights
* OpenCV
* Flask REST API

## 2.5 Local Environment

```text
MacBook Pro M5
│
├── PHP Built-in Server
│       └── Oushodh-Shield Web Application
│
├── MySQL Server
│       └── Oushodh-Shield Database
│
└── Python
        └── Flask AI Service
```

No XAMPP.

No Laravel.

No QR Code.

Only **Code128 Barcode**.

---

# 3. System Modules

| Module                       | Main Responsibility                            |
| ---------------------------- | ---------------------------------------------- |
| **Landing Website**          | Public project information and education       |
| **Authentication**           | Login, registration, roles and sessions        |
| **Manufacturer Portal**      | Medicine registration and barcode generation   |
| **Consumer Dashboard**       | Verification, medicine information and rewards |
| **Admin Dashboard**          | Complete system management                     |
| **Drug Inspector Dashboard** | Investigation and counterfeit monitoring       |
| **Barcode Engine**           | Code128 generation and validation              |
| **Verification Engine**      | Combines barcode, scan and medicine status     |
| **AI Engine**                | Package-image analysis                         |
| **Counterfeit Detection**    | Suspicious activity detection                  |
| **Reward System**            | Points, badges and achievements                |
| **Analytics**                | Trends, statistics and dashboards              |
| **Search**                   | Medicine discovery                             |
| **Notification**             | Alerts and announcements                       |
| **Recall System**            | Medicine recall management                     |
| **Reporting**                | PDF, CSV and Excel reports                     |

---

# 4. User Roles

## 4.1 Consumer

A consumer can:

* Register/login
* Scan a Code128 barcode
* Upload package image
* Verify medicine
* View medicine information
* View manufacturer
* Check expiry
* View dosage
* View ingredients
* View warnings
* View side effects
* Save verification history
* Bookmark medicines
* Report suspicious medicines
* Earn reward points
* Earn badges
* Maintain verification streaks
* View notifications

---

## 4.2 Manufacturer

A manufacturer can:

* Register with the platform
* Manage company information
* Register medicines
* Create batches
* Generate unique Code128 barcodes
* Upload genuine package images
* Add ingredients
* Add dosage
* Add side effects
* Add warnings
* Add manufacturing date
* Add expiry date
* View barcode activity
* View verification history
* View suspicious scans
* View counterfeit reports
* Download reports

---

## 4.3 Drug Inspector

A drug inspector can:

* View counterfeit reports
* Review suspicious medicines
* Investigate suspicious batches
* View scan locations
* View counterfeit hotspots
* View inspection history
* Generate investigation reports
* Export reports
* Review manufacturers
* Approve manufacturers
* Suspend medicines
* Monitor recalled medicines

---

## 4.4 Administrator

The administrator manages:

* Users
* Roles
* Manufacturers
* Medicines
* Batches
* Barcodes
* Verification records
* AI predictions
* Reports
* Rewards
* Badges
* Notifications
* Announcements
* Recalls
* System settings

---

# 5. Database Architecture

## 5.1 Core Tables

```text
users
roles
manufacturers
medicines
medicine_images
medicine_batches
barcodes
barcode_scans
ai_predictions
verification_history
reports
rewards
badges
leaderboard
notifications
recalls
settings
```

## 5.2 Relationship Overview

```mermaid
erDiagram

    ROLES ||--o{ USERS : assigns
    USERS ||--o| MANUFACTURERS : owns
    MANUFACTURERS ||--o{ MEDICINES : registers
    MEDICINES ||--o{ MEDICINE_IMAGES : contains
    MEDICINES ||--o{ MEDICINE_BATCHES : has
    MEDICINE_BATCHES ||--o{ BARCODES : generates
    BARCODES ||--o{ BARCODE_SCANS : receives
    USERS ||--o{ BARCODE_SCANS : performs
    BARCODE_SCANS ||--o| AI_PREDICTIONS : may_generate
    USERS ||--o{ VERIFICATION_HISTORY : creates
    MEDICINES ||--o{ VERIFICATION_HISTORY : verified
    USERS ||--o{ REPORTS : submits
    MEDICINES ||--o{ REPORTS : reported
    USERS ||--o{ REWARDS : earns
    USERS ||--o{ NOTIFICATIONS : receives
    MEDICINES ||--o{ RECALLS : may_have
```

---

# 6. Barcode Verification Engine

## 6.1 Barcode Lifecycle

```mermaid
flowchart TD
    A["Manufacturer registers medicine"] -->
    B["Create medicine batch"] -->
    C["Generate secure unique identifier"] -->
    D["Generate Code128 barcode"] -->
    E["Store barcode hash/identifier"] -->
    F["Print barcode on package"] -->
    G["Consumer scans barcode"] -->
    H{"Exists?"}

    H -- "No" --> I["Invalid Barcode"]
    H -- "Yes" --> J["Check Batch"]
    J --> K["Check Expiry"]
    K --> L["Check Recall"]
    L --> M["Check Scan History"]
    M --> N["Return Verification Result"]

    classDef blue fill:#dbeafe,stroke:#3b82f6
    classDef green fill:#dcfce7,stroke:#22c55e
    classDef red fill:#fee2e2,stroke:#ef4444
    classDef amber fill:#fef3c7,stroke:#f59e0b

    class A,B,C,D,E,F,G blue
    class H,J,K,L,M amber
    class I red
    class N green
```

## 6.2 Verification States

| State                                | Result                    |
| ------------------------------------ | ------------------------- |
| Barcode not found                    | **Invalid / Suspicious**  |
| Barcode valid + first scan           | **Verified**              |
| Barcode valid + repeated normal scan | **Previously Verified**   |
| Excessive scans                      | **Suspicious**            |
| Distant geographical scans           | **Potential Counterfeit** |
| Expired batch                        | **Expired Medicine**      |
| Recalled medicine                    | **Medicine Recalled**     |
| AI mismatch                          | **Possible Counterfeit**  |

---

# 7. AI Verification Engine

## 7.1 AI Pipeline

```mermaid
flowchart LR
    A["Package Image"] -->
    B["Flask REST API"] -->
    C["OpenCV"] -->
    D["Resize / Normalize"] -->
    E["EfficientNet-B0"] -->
    F["Feature Vector"] -->
    G["Reference Image Comparison"] -->
    H["Similarity Score"] -->
    I["Authenticity Score"] -->
    J["Confidence"] -->
    K["Prediction"]
```

## 7.2 Reference Dataset

Each manufacturer provides multiple genuine package images.

Example:

```text
medicine_images/
│
├── paracetamol/
│   ├── front.jpg
│   ├── back.jpg
│   ├── side.jpg
│   └── blister.jpg
│
├── amoxicillin/
│   ├── front.jpg
│   ├── back.jpg
│   └── side.jpg
```

The system compares the consumer-uploaded image against the appropriate genuine reference images.

## 7.3 AI Output

```json
{
    "prediction": "possible_genuine",
    "similarity_percentage": 91.4,
    "authenticity_score": 89.7,
    "confidence_score": 94.2
}
```

The AI service remains independent of PHP.

PHP communicates with it through HTTP REST requests.

---

# 8. Counterfeit Detection Rules

The system should not rely on one signal alone.

A suspicious case may be created when one or more conditions occur.

| Signal                                      | Suspicion |
| ------------------------------------------- | --------- |
| Invalid barcode                             | Very High |
| Barcode scanned excessively                 | High      |
| Same barcode scanned from distant locations | High      |
| AI similarity very low                      | Very High |
| AI confidence very low                      | High      |
| Package mismatch                            | High      |
| Expired batch                               | High      |
| Recalled medicine                           | Very High |
| Suspicious batch information                | Medium    |
| Multiple abnormal scans                     | High      |

The final system can calculate an overall risk status:

```text
LOW RISK
   ↓
MEDIUM RISK
   ↓
HIGH RISK
   ↓
CRITICAL / POSSIBLE COUNTERFEIT
```

---

# 9. Verification Decision

```mermaid
flowchart TD
    A["Verification Request"] --> B["Barcode Result"]
    B --> C["Medicine / Batch Status"]
    C --> D["Scan History"]
    D --> E["AI Result"]
    E --> F["Risk Evaluation"]

    F --> G{"Risk Level"}

    G -- "Low" --> H["GENUINE / VERIFIED"]
    G -- "Medium" --> I["VERIFY WITH CAUTION"]
    G -- "High" --> J["SUSPICIOUS"]
    G -- "Critical" --> K["POSSIBLE COUNTERFEIT"]

    J --> L["Create Report"]
    K --> L
    L --> M["Notify Inspector/Admin"]

    classDef green fill:#dcfce7,stroke:#22c55e
    classDef amber fill:#fef3c7,stroke:#f59e0b
    classDef red fill:#fee2e2,stroke:#ef4444

    class H green
    class I amber
    class J,K,L,M red
```

---

# 10. Reward System

Consumers are encouraged to participate in medicine safety.

## 10.1 Rewards

Users can earn:

* Verification Points
* Reporting Points
* Daily Streaks
* Achievement Badges
* Levels
* Leaderboard Position

Example:

| Action                       | Reward |
| ---------------------------- | -----: |
| Verify a medicine            |     +5 |
| Complete daily verification  |    +10 |
| Report suspicious medicine   |    +25 |
| Report confirmed counterfeit |    +50 |
| Maintain 7-day streak        |    +50 |

The exact reward values should be configurable through system settings.

---

# 11. Notification System

Notifications include:

* Verification completed
* Possible counterfeit detected
* Reward earned
* Badge unlocked
* Medicine recalled
* Manufacturer announcement
* System announcement
* Investigation update

Critical notifications should be visually distinguished from normal notifications.

---

# 12. Medicine Recall System

When an administrator recalls a medicine or batch:

```text
⚠ MEDICINE RECALLED

Medicine: Example Medicine
Batch: BATCH-2026-001

Reason:
Quality/Safety issue

Recall Date:
16 August 2026

Action:
STOP USING IMMEDIATELY
```

The recall status must appear automatically during consumer verification.

---

# 13. Search System

Consumers and administrators can search by:

* Medicine Name
* Generic Name
* Manufacturer
* Barcode
* Batch Number
* Disease
* Medicine Category

Search should support indexed database fields for fast retrieval.

---

# 14. Analytics

## 14.1 Consumer Analytics

* Total verifications
* Genuine medicines
* Suspicious medicines
* Reports submitted
* Reward points
* Current streak
* Badges

## 14.2 Manufacturer Analytics

* Total medicines
* Total batches
* Total scans
* Genuine verification rate
* Suspicious scans
* Counterfeit reports
* Most scanned medicines

## 14.3 Admin Analytics

Dashboard charts:

* Monthly verification trends
* Most verified medicines
* Most suspicious medicines
* Top manufacturers
* Counterfeit reports
* Suspicious scan trends
* Active users
* Counterfeit hotspots
* Recall statistics

Chart.js will be used for visualization.

---

# 15. Security Policies

Security is part of the Definition of Done rather than an optional later feature.

| Security Area  | Requirement                                 |
| -------------- | ------------------------------------------- |
| Passwords      | `password_hash()` / secure password hashing |
| Database       | PDO prepared statements                     |
| Authentication | PHP Sessions                                |
| Authorization  | Role-based access control                   |
| CSRF           | CSRF tokens for state-changing forms        |
| XSS            | Output escaping                             |
| File Upload    | MIME/type/size validation                   |
| Sessions       | Secure session configuration                |
| SQL Injection  | Prepared statements                         |
| Barcode        | Secure unique identifiers                   |
| API            | Server-side validation                      |
| AI Upload      | Image validation and controlled storage     |

---

# 16. Project Structure

```text
oushodh-shield/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── consumer/
│   ├── manufacturer/
│   ├── inspector/
│   └── admin/
│
├── backend/
│   ├── config/
│   │   ├── database.php
│   │   └── config.php
│   │
│   ├── controllers/
│   ├── models/
│   ├── services/
│   │   ├── BarcodeService.php
│   │   ├── VerificationService.php
│   │   ├── AIService.php
│   │   └── RewardService.php
│   │
│   ├── middleware/
│   ├── helpers/
│   ├── api/
│   └── public/
│
├── ai/
│   ├── app.py
│   ├── requirements.txt
│   ├── models/
│   ├── preprocessing/
│   └── services/
│
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── er-diagram/
│
├── assets/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── icons/
│
├── uploads/
│   ├── medicine/
│   ├── verification/
│   └── reports/
│
├── docs/
│   ├── api-documentation.md
│   ├── installation.md
│   ├── testing.md
│   ├── dfd.md
│   ├── use-case.md
│   ├── sequence.md
│   └── class-diagram.md
│
├── tests/
│
├── README.md
└── .gitignore
```

---

# 17. Agile Development Strategy

The project should be developed incrementally rather than attempting every feature simultaneously.

## Epic 1 — Foundation

**Value: 5**

Stories:

* Project setup
* MySQL schema
* Database connection
* MVC structure
* Authentication
* Role management

## Epic 2 — Medicine Management

**Value: 5**

Stories:

* Manufacturer registration
* Medicine registration
* Batch management
* Medicine images
* Medicine information

## Epic 3 — Barcode Verification

**Value: 5**

Stories:

* Barcode generation
* Code128 rendering
* Barcode storage
* Barcode scanning
* Verification engine
* Scan history

## Epic 4 — Consumer Verification

**Value: 5**

Stories:

* Consumer dashboard
* Medicine verification
* Medicine details
* Verification history
* Suspicious medicine reporting

## Epic 5 — AI Verification

**Value: 5**

Stories:

* Flask API
* OpenCV preprocessing
* EfficientNet-B0 integration
* Reference-image comparison
* Similarity score
* Confidence score
* PHP ↔ Flask integration

## Epic 6 — Counterfeit Intelligence

**Value: 5**

Stories:

* Suspicious scan detection
* Geographic anomaly detection
* AI mismatch detection
* Risk scoring
* Counterfeit reports

## Epic 7 — Administration

**Value: 4**

Stories:

* Admin dashboard
* User management
* Manufacturer approval
* Medicine management
* Reports
* System settings

## Epic 8 — Inspector Platform

**Value: 4**

Stories:

* Counterfeit investigation
* Hotspot analytics
* Inspection history
* Investigation reports
* Medicine suspension

## Epic 9 — Gamification

**Value: 3**

Stories:

* Points
* Badges
* Levels
* Streaks
* Leaderboard

## Epic 10 — Recall & Notification

**Value: 4**

Stories:

* Medicine recall
* Recall notifications
* User notifications
* Announcements

---

# 18. Story Point Scale

Use:

**1, 2, 3, 5, 8, or 🔺 SPLIT**

| Points       | Meaning                                             |
| ------------ | --------------------------------------------------- |
| **1**        | Very small, isolated change                         |
| **2**        | Simple screen, endpoint or database operation       |
| **3**        | Standard feature with known implementation          |
| **5**        | Multi-step feature with integration                 |
| **8**        | Large feature with significant logic/risk           |
| 🔺 **SPLIT** | Too large or uncertain; investigate/decompose first |

When uncertain between two values, round upward.

Anything larger than 8 should be split before entering a sprint.

---

# 19. Example User Stories

## Story: Barcode Verification

**As a consumer, I want to scan a medicine's Code128 barcode so that I can verify whether the medicine is registered.**

### Acceptance Criteria

```text
Given a registered Code128 barcode

When the consumer scans it

Then the system should identify the medicine

And display the manufacturer

And display the batch information

And display the expiry status

And display the barcode verification status.
```

---

## Story: AI Verification

**As a consumer, I want to upload a medicine package image so that I can receive an additional authenticity assessment.**

### Acceptance Criteria

```text
Given a supported medicine package image

When the consumer uploads the image

Then PHP should validate the image

And send it to the Flask AI API

And the AI service should preprocess the image

And EfficientNet-B0 should generate features

And the system should calculate similarity

And return authenticity and confidence scores

And the consumer should see the result.
```

---

## Story: Counterfeit Report

**As a consumer, I want to report a suspicious medicine so that authorities can investigate it.**

### Acceptance Criteria

```text
Given a suspicious verification result

When the consumer submits a report

Then the report should be stored

And the medicine/batch should be associated with the report

And the relevant manufacturer should be notified

And the administrator/inspector should receive an alert.
```

---

# 20. Definition of Ready

A story can enter a sprint only when:

1. User role is identified.
2. User goal is clearly defined.
3. Acceptance criteria exist.
4. Dependencies are known.
5. Security requirements are understood.
6. Database changes are identified where applicable.
7. API requirements are identified where applicable.
8. AI dependencies are identified where applicable.
9. Story size is ≤ 8 points.
10. The feature can be demonstrated within one sprint.

---

# 21. Definition of Done

Every completed story must satisfy:

* [ ] Acceptance criteria pass.
* [ ] Feature works end-to-end.
* [ ] Database changes tested.
* [ ] Security validation completed.
* [ ] Input validation implemented.
* [ ] Error handling implemented.
* [ ] Responsive UI verified.
* [ ] JavaScript errors resolved.
* [ ] PHP errors resolved.
* [ ] API integration tested where applicable.
* [ ] AI result handling tested where applicable.
* [ ] Code reviewed.
* [ ] Test cases passed.
* [ ] Documentation updated.
* [ ] Feature demonstrated successfully.

A feature is not considered complete merely because the UI exists.

---

# 22. PoC / Spike Strategy

AI image verification is the highest-risk technical component.

Therefore, create a short PoC before building the complete AI module.

## PoC Question

> **Can EfficientNet-B0 produce sufficiently useful visual similarity between genuine medicine package images and intentionally altered/synthetic package images for this project's demonstration dataset?**

## Timebox

**1–3 days**

## PoC Output

The PoC should produce:

* Sample dataset
* Preprocessing pipeline
* EfficientNet-B0 feature extraction
* Similarity calculation
* Example genuine comparison
* Example suspicious comparison
* Preliminary accuracy observations
* Decision on the final AI implementation

The PoC itself is not automatically production code.

---

# 23. Sprint Strategy

For a small final-year project team:

**Sprint length: 1 week**

### Sprint 1

Foundation + database + authentication

### Sprint 2

Manufacturer + medicine management

### Sprint 3

Batch + Code128 barcode generation

### Sprint 4

Consumer verification + scan history

### Sprint 5

AI PoC + Flask API

### Sprint 6

EfficientNet-B0 integration

### Sprint 7

Counterfeit detection + risk scoring

### Sprint 8

Admin dashboard + analytics

### Sprint 9

Drug inspector dashboard

### Sprint 10

Rewards + notifications + recalls

### Sprint 11

Reports + security hardening

### Sprint 12

Testing + documentation + final demo

The actual sprint count should be adjusted according to team capacity and observed progress.

---

# 24. Sprint Planning Rules

Each sprint should follow:

```text
BACKLOG
   ↓
REFINEMENT
   ↓
ESTIMATION
   ↓
DEFINITION OF READY
   ↓
SPRINT PLANNING
   ↓
IMPLEMENTATION
   ↓
TESTING
   ↓
DEFINITION OF DONE
   ↓
DEMO
   ↓
FEEDBACK
   ↓
NEXT SPRINT
```

---

# 25. Testing Strategy

Testing should occur at multiple levels.

## Unit Testing

Test:

* Authentication functions
* Barcode validation
* Risk calculation
* Reward calculation
* Input validation

## Integration Testing

Test:

* PHP ↔ MySQL
* PHP ↔ Flask
* Barcode ↔ Database
* Verification ↔ AI
* Notification ↔ Events

## Security Testing

Test:

* SQL Injection
* XSS
* CSRF
* Unauthorized role access
* Invalid sessions
* Malicious file uploads

## AI Testing

Test:

* Genuine package
* Altered package
* Different lighting
* Different angles
* Partial package view
* Low-quality image
* Unsupported image

## User Acceptance Testing

Test complete scenarios for:

* Consumer
* Manufacturer
* Inspector
* Administrator

---

# 26. Reports

The system should support:

### Consumer

* Verification history

### Manufacturer

* Verification report
* Suspicious scan report
* Counterfeit report
* Medicine report

### Inspector

* Investigation report
* Counterfeit report
* Inspection history
* Hotspot report

### Admin

* System analytics
* Manufacturer report
* Medicine report
* Verification report
* Counterfeit report

Supported export formats:

* PDF
* CSV
* Excel

---

# 27. API Architecture

PHP remains the main application backend.

The AI service is independent.

Example:

```text
POST /ai/predict
```

Request:

```text
multipart/form-data

image = medicine_package.jpg
medicine_id = 15
```

Response:

```json
{
    "success": true,
    "prediction": "possible_genuine",
    "similarity_percentage": 91.4,
    "authenticity_score": 89.7,
    "confidence_score": 94.2
}
```

PHP stores the returned prediction in `ai_predictions`.

---

# 28. Important System Design Principle

The AI result should **not be treated as an absolute legal determination that a medicine is counterfeit**.

Instead, the platform should use terms such as:

* Verified
* Likely Genuine
* Suspicious
* Possible Counterfeit
* Requires Inspection

This allows the system to act as a **decision-support and screening platform** rather than falsely claiming that an AI model can guarantee pharmaceutical authenticity.

A suspicious result should trigger further investigation.

---

# 29. Final User Verification Experience

The ideal consumer experience is:

```text
SCAN CODE128
      ↓
┌──────────────────────────────┐
│ Medicine Found               │
│                              │
│ Paracetamol 500mg            │
│ Manufacturer: Example Pharma │
│ Batch: B2026-001             │
│ Expiry: 12/2028              │
└──────────────────────────────┘
      ↓
Barcode Status
      ↓
✓ Registered
      ↓
AI Package Verification
      ↓
Upload Image
      ↓
AI Analysis
      ↓
┌──────────────────────────────┐
│ AUTHENTICITY RESULT          │
│                              │
│ Similarity: 91.4%            │
│ Confidence: 94.2%            │
│ Status: LIKELY GENUINE       │
└──────────────────────────────┘
      ↓
Save Verification
      ↓
+5 Reward Points
```

If suspicious:

```text
⚠ SUSPICIOUS MEDICINE

Barcode: Previously scanned multiple times
AI Similarity: 42.1%
Confidence: 87.3%

Possible package mismatch detected.

Do not rely solely on this result.
Please report the medicine for inspection.
```

---

# 30. Final Deliverables

The completed project should contain:

1. Complete source-code repository
2. Frontend
3. PHP backend
4. MySQL database
5. Database schema
6. Seed/sample data
7. Code128 barcode generation
8. Barcode verification
9. Flask AI API
10. EfficientNet-B0 integration
11. OpenCV preprocessing
12. Sample medicine dataset
13. Genuine package reference images
14. Consumer dashboard
15. Manufacturer dashboard
16. Admin dashboard
17. Drug inspector dashboard
18. Counterfeit reporting
19. Reward system
20. Notification system
21. Recall system
22. Analytics
23. Search
24. PDF/CSV/Excel reports
25. Security implementation
26. README
27. macOS installation guide
28. API documentation
29. ER Diagram
30. Data Flow Diagram
31. Use Case Diagram
32. Sequence Diagram
33. Class Diagram
34. Testing documentation
35. Final demonstration dataset

---

# 31. Project Quality Gates

Before final submission, the system must satisfy:

| Gate              | Requirement                                                                        |
| ----------------- | ---------------------------------------------------------------------------------- |
| **Functional**    | Core verification flow works end-to-end                                            |
| **Security**      | Authentication, authorization, CSRF, XSS and SQL injection protections implemented |
| **Database**      | Normalized schema with foreign keys and indexes                                    |
| **Barcode**       | Code128 generation and verification work correctly                                 |
| **AI**            | Flask service successfully communicates with PHP                                   |
| **UI/UX**         | Responsive and consistent design                                                   |
| **Analytics**     | Dashboard charts display real database data                                        |
| **Reports**       | Required report formats generated                                                  |
| **Testing**       | Core workflows tested                                                              |
| **Documentation** | Installation, API and architecture documented                                      |
| **Demo**          | Complete consumer → verification → AI → result workflow demonstrated               |

---

# 32. Final Demo Workflow

The most important final-year-project demonstration should be:

```mermaid
sequenceDiagram
    participant C as Consumer
    participant PHP as PHP Backend
    participant DB as MySQL
    participant AI as Flask AI
    participant M as Manufacturer
    participant I as Inspector

    M->>PHP: Register Medicine
    PHP->>DB: Store Medicine
    PHP->>DB: Store Batch
    PHP->>PHP: Generate Code128 Barcode

    C->>PHP: Scan Barcode
    PHP->>DB: Validate Barcode
    DB-->>PHP: Medicine + Batch Data

    PHP-->>C: Barcode Verification Result

    C->>PHP: Upload Package Image
    PHP->>AI: Send Image
    AI->>AI: OpenCV + EfficientNet-B0
    AI-->>PHP: Similarity + Confidence

    PHP->>DB: Store AI Prediction
    PHP-->>C: Final Verification Result

    alt Suspicious
        PHP->>DB: Create Counterfeit Report
        PHP->>I: Send Investigation Notification
    else Genuine
        PHP->>DB: Save Verification
        PHP->>DB: Add Reward
    end
```

This single workflow demonstrates the project's most important technical components:

**Database + PHP + Code128 + REST API + Python + OpenCV + EfficientNet-B0 + Authentication + AI + Reporting + User Experience.**

---

# Quick-Reference Loop

| Cadence                 | Loop                                                                             |
| ----------------------- | -------------------------------------------------------------------------------- |
| **Per feature**         | Define user story → acceptance criteria → estimate → Definition of Ready         |
| **Per sprint**          | Select stories → implement → test → security check → Definition of Done          |
| **Per barcode**         | Generate → register → print/use → scan → validate → record history               |
| **Per AI verification** | Upload → validate → preprocess → EfficientNet → similarity → confidence → result |
| **Per suspicious case** | Detect → calculate risk → create report → notify → investigate                   |
| **Per medicine recall** | Admin recalls → database update → verification warning → consumer notification   |
| **Per sprint review**   | Demonstrate completed features → collect feedback → refine backlog               |
| **Per release**         | Functional testing → security testing → AI testing → documentation → final demo  |

---

# Project Success Definition

Oushodh-Shield is successful when a consumer can take a medicine package, scan its **Code128 barcode**, receive its registered information, optionally submit a package photograph for **AI-assisted visual verification**, receive an understandable authenticity assessment, and report suspicious results—while manufacturers, administrators, and drug inspectors can monitor the resulting data and investigate potentially counterfeit medicines.

The system should therefore be presented not as a simple CRUD application, but as an integrated **medicine verification, counterfeit-risk screening, reporting, analytics, and stakeholder-management platform**.
