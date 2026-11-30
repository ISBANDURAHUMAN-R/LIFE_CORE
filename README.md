# ◈ LIFE_CORE — Neural Life Command OS

<p align="center">
  <img src="assets/banner.png" alt="LIFE_CORE Banner" width="100%">
</p>

<p align="center">
  A personal productivity and habit tracking platform combining focus sessions, cognitive analytics, and predictive performance insights.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-13%2B-black?logo=next.js" alt="Next.js">
  <img src="https://img.shields.io/badge/React-TypeScript-3178C6?logo=typescript" alt="React and TypeScript">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57" alt="SQLite">
</p>

---

## ✴︎ About

LIFE_CORE is a personal productivity, habit tracking, and cognitive telemetry platform built with Next.js and FastAPI. It integrates focus timing protocols, session logging, predictive what-if simulators, and performance analytics into a unified command center interface.

## ❖ Key Features

- **Productivity Dashboard:** Real-time productivity and focus output with animated telemetry gauges.
- **Focus Timer:** Pomodoro (25 minutes), Deep Work (50 minutes), and Rest intervals with distraction logging.
- **Activity Journal:** Session history with category filtering, duration tracking, and energy cost ratings.
- **Predictive Simulator:** Calculates burnout risk and habit velocity using customizable user parameters.
- **Secure Backend:** FastAPI backend featuring strict CORS validation, security header middleware, and parameterized SQLite storage.
- **Habit Building Cycle:** Supports choosing habits, setting goals, taking action, reviewing progress, and building consistency.

## ➴ System Architecture

```mermaid
flowchart TD
    A(["User Actions & Productivity Data"])

    subgraph HABIT["Habit Building Cycle"]
        H1["Choose a Habit"]
        H2["Set a Goal"]
        H3["Take Actions"]
        H4["Review Progress"]
        H5["Improve"]
        H6["Build Consistency"]

        H1 --> H2 --> H3 --> H4 --> H5 --> H6
        H6 --> H3
    end

    subgraph FRONTEND["Frontend - Next.js 13+"]
        B["Tailwind UI & Telemetry Dashboard"]
        C["TanStack React Query"]
        D["API HTTP Client"]
        B --> C --> D
    end

    subgraph SECURITY["Security Middleware"]
        E["CORS Validation"]
        F["Security Headers"]
        E --> F
    end

    subgraph BACKEND["Backend - FastAPI"]
        G["FastAPI Endpoints"]
        I["Focus Timer Service"]
        J["Cognitive Simulator Engine"]
        K["Habit & Burnout Analytics"]

        G --> I
        G --> J
        G --> K
    end

    subgraph STORAGE["Persistence Layer"]
        L["SQLAlchemy ORM"]
        M[("SQLite Database")]
        L --> M
    end

    N(["Productivity Analytics, Focus Metrics, History & Habit Predictions"])

    A --> B
    A --> H1
    H6 --> B
    D --> E
    F --> G
    I --> L
    J --> L
    K --> L
    M --> N
    N -.-> B
    N -.-> H4
```

## ➵ Quick Start

Follow these steps to launch LIFE_CORE locally.

**Step 1 — Install Frontend Dependencies**

```bash
npm install
```

**Step 2 — Install Backend Dependencies**

```bash
cd backend
pip install -r requirements.txt
```

**Step 3 — Start the Backend Server**

```bash
python -m uvicorn main:app --reload --port 8001
```

**Step 4 — Start the Frontend Server**

Open a second terminal in the project root:

```bash
npm run dev
```

**Step 5 — Open the Application**

Visit the frontend development address:

`http://localhost:3000`

The backend runs separately on port `8001`.

## ⬢ Technologies Used

- Next.js 13+ (App Router)
- React & TypeScript
- Tailwind CSS
- TanStack React Query
- Python 3.10+
- FastAPI & Pydantic v2
- SQLAlchemy
- SQLite

## ⟡ Requirements

- Node.js 18 or higher
- npm
- Python 3.10 or higher
- pip

## ▲ Installation

### 1. Clone the Repository

```bash
git clone <YOUR-REPOSITORY-URL>
```

### 2. Navigate to the Project

```bash
cd LIFE_CORE
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Install Backend Dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 5. Run the Development Servers

**Terminal 1 — Backend**

From the backend directory:

```bash
python -m uvicorn main:app --reload --port 8001
```

**Terminal 2 — Frontend**

From the project root:

```bash
npm run dev
```

### 6. Access LIFE_CORE

Open `http://localhost:3000` in your browser.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)


LIFE_CORE is a personal productivity and habit tracking command center designed to monitor focus, build consistency, and analyze performance.
