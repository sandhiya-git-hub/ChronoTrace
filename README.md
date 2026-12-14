# ChronoTrace – Privacy-Preserving Activity Tracking & Productivity Intelligence

**ChronoTrace** is a privacy-conscious activity monitoring and productivity intelligence platform that passively captures desktop and browser activity, reconstructs it into meaningful work sessions, and provides insights into how users spend their time.

Instead of relying on continuous screen recording or intrusive monitoring, ChronoTrace uses lightweight activity signals from a desktop agent and browser extension to build a chronological picture of a user's digital activities.

It transforms raw activity data into structured timelines, daily productivity summaries, focus-session insights, and AI-powered recommendations through an interactive web dashboard.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Tech Stack](#tech-stack)
4. [System Architecture](#system-architecture)
5. [How the Project Works](#how-the-project-works)
6. [Project Structure](#project-structure)
7. [Prerequisites](#prerequisites)
8. [Installation and Setup](#installation-and-setup)
9. [How to Run the Project](#how-to-run-the-project)
10. [First-Time Usage](#first-time-usage)
11. [Understanding the Dashboard](#understanding-the-dashboard)
12. [Desktop Agent and Browser Extension](#desktop-agent-and-browser-extension)
13. [AI Assistant](#ai-assistant)
14. [Data Storage and Management](#data-storage-and-management)
15. [Backend and Frontend Ports](#backend-and-frontend-ports)
16. [Security and Privacy](#security-and-privacy)
17. [Troubleshooting](#troubleshooting)
18. [Future Improvements](#future-improvements)

---

## Project Overview

ChronoTrace is designed to help users understand their digital work habits without requiring manual time tracking.

It continuously collects lightweight activity information from supported monitoring components, processes the information into structured activity records, and presents meaningful productivity insights.

The platform consists of three major components:

- **Desktop Agent:** A Python-based monitoring agent that captures foreground application and window activity.
- **Browser Extension:** A Chrome extension that collects browser engagement signals, active-tab information, and page metadata.
- **Web Application:** A React-based dashboard supported by an Express backend that processes, stores, analyzes, and visualizes activity data.

ChronoTrace also integrates Google's Gemini AI to provide natural-language productivity analysis and daily activity synthesis.

### Main Goal

To convert raw digital activity into understandable productivity insights while keeping monitoring lightweight and privacy-conscious.

---

## Key Features

### 1. Passive Activity Monitoring
- Monitors foreground desktop applications and window activity through the desktop agent.
- Captures browser tab activity through the Chrome extension.
- Records application usage and activity durations.
- Tracks active and idle time.
- Collects lightweight interaction signals such as clicks and scrolling.

### 2. Automatic Activity Reconstruction
- Converts collected activity events into structured activity sessions.
- Groups related activities into meaningful work segments.
- Identifies primary applications and associated tasks.
- Organizes activities chronologically.
- Provides a clearer understanding of how time is distributed throughout the day.

### 3. Interactive Activity Timeline
- Displays reconstructed activity sessions.
- Shows application names, window titles, timestamps, and durations.
- Supports searching and filtering activities.
- Allows users to correct activity classifications.
- Organizes activities by productivity categories.

### 4. Productivity Dashboard
- Displays daily activity information.
- Provides activity and session statistics.
- Shows productivity categories and time distribution.
- Displays device connection status.
- Supports date-range-based activity analysis.

### 5. Daily Activity Synthesis
- Generates summarized reports of daily activity.
- Highlights major applications and work sessions.
- Provides an overview of productivity patterns.
- Helps users understand how their time was spent.

### 6. AI-Powered Productivity Assistant
- Provides a conversational interface for analyzing activity records.
- Answers questions about application usage and time distribution.
- Summarizes daily activity.
- Helps identify focus sessions and productivity patterns.
- Uses Gemini AI through the backend.

### 7. Re-entry Briefing
- Provides a briefing based on previously recorded activity.
- Helps users understand their recent work context.
- Makes it easier to resume interrupted tasks.

### 8. Device Management
- Supports desktop agent connection and status monitoring.
- Displays device connectivity and synchronization information.
- Allows users to pause and resume monitoring.
- Supports device-token regeneration.

### 9. User Authentication
- Supports account registration and login using email and password.
- Supports optional Google authentication.
- Maintains authenticated user sessions.
- Separates activity data by user.

### 10. Privacy-Conscious Data Collection
- Does not use continuous screenshot capture.
- Does not implement keystroke logging.
- Uses aggregated browser interaction counters rather than recording mouse coordinates.
- Sanitizes sensitive URL query parameters.
- Avoids collecting page metadata from several sensitive page categories.

---

## Tech Stack

| Component | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite 6 |
| Styling | Tailwind CSS 4 |
| Icons | Lucide React |
| Backend | Node.js, Express 4, TypeScript |
| Desktop Agent | Python 3 |
| Browser Extension | JavaScript, Chrome Extension APIs |
| AI Integration | Google Gemini API |
| Authentication | bcryptjs, Google OAuth verification |
| Data Storage | JSON-based local storage |
| Shared Types | TypeScript |

---

## System Architecture

ChronoTrace follows a modular architecture in which different components collect, process, and display activity information.

### Architecture Components

**1. Desktop Monitoring Layer**
- Python desktop agent.
- Foreground application and window monitoring.
- Activity and idle-time tracking.
- Event synchronization with the backend.

**2. Browser Monitoring Layer**
- Chrome Manifest V3 extension.
- Active-tab tracking.
- Browser engagement monitoring.
- URL sanitization and page metadata collection.

**3. Backend Processing Layer**
- Express REST API.
- User authentication and session management.
- Device management.
- Activity ingestion and storage.
- Session reconstruction and analytics.
- Gemini AI integration.

**4. Frontend Presentation Layer**
- React dashboard.
- Activity timeline.
- Productivity analytics.
- AI assistant.
- Device configuration and management.

### Data Flow

```text
        Desktop Agent
             |
             |
             v
      Foreground Activity
             |
             |
             v
       Express Backend
             ^
             |
             |
      Chrome Extension
             |
             |
        Browser Events


       Express Backend
             |
             v
      Activity Processing
             |
             v
       Session Analysis
             |
       +-----+------+
       |            |
       v            v
   JSON Storage   Gemini AI
       |            |
       +-----+------+
             |
             v
       React Dashboard
             |
       +-----+------+
       |            |
       v            v
 Activity Timeline  AI Insights
```

---

## How the Project Works

ChronoTrace follows a continuous activity collection and analysis workflow.

**Step 1: Activity Collection**

The desktop agent collects foreground application and window information. The browser extension independently captures browser activity and engagement signals.

**Step 2: Event Transmission**

Collected activity information is sent to the backend through the available ingestion and synchronization mechanisms.

**Step 3: Data Processing**

The backend validates incoming information, associates it with the appropriate user, and processes activity records.

**Step 4: Session Reconstruction**

Related activity events are organized into structured sessions containing information such as:

- Application name.
- Window title.
- Website domain.
- Start and end times.
- Activity duration.
- Idle duration.
- Activity classification.

**Step 5: Data Storage**

User information, device information, telemetry, sessions, and summaries are maintained in separate JSON-based storage files.

**Step 6: Productivity Analysis**

The backend provides activity information and summaries to the frontend. Gemini AI can additionally generate natural-language analysis and daily synthesis.

**Step 7: Dashboard Visualization**

The frontend displays reconstructed activities, productivity statistics, summaries, and AI-generated insights.

---

## Project Structure

```text
ChronoTrace/
│
├── agent/
│   └── chronotrace_agent.py
│
├── backend/
│   ├── data/
│   │   └── users/
│   │
│   ├── src/
│   │   ├── config/
│   │   │   └── env.ts
│   │   │
│   │   ├── routes/
│   │   │   ├── agent.routes.ts
│   │   │   ├── ai.routes.ts
│   │   │   ├── analytics.routes.ts
│   │   │   ├── auth.routes.ts
│   │   │   └── device.routes.ts
│   │   │
│   │   ├── services/
│   │   │   ├── authHelpers.ts
│   │   │   ├── dataStore.ts
│   │   │   └── userStore.ts
│   │   │
│   │   ├── types/
│   │   │   └── models.ts
│   │   │
│   │   ├── app.ts
│   │   └── server.ts
│   │
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
│
├── database/
│   └── migrations/
│
├── docs/
│   └── ARCHITECTURE.md
│
├── extension/
│   ├── background/
│   │   └── service-worker.js
│   │
│   ├── content/
│   │   └── content.js
│   │
│   ├── popup/
│   │   ├── popup.html
│   │   └── popup.js
│   │
│   ├── manifest.json
│   └── README.md
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   └── dashboard/
│   │   │
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   │
│   ├── package.json
│   ├── tsconfig.json
│   └── vite.config.ts
│
├── shared/
│   ├── classification/
│   │   └── classifier.ts
│   │
│   ├── types/
│   │   └── chronotrace.ts
│   │
│   └── validation/
│       └── auth.ts
│
└── package.json
```

---

## Prerequisites

Install the following software before running the project:

| Requirement | Version |
|---|---|
| Node.js | 20 or later |
| npm | Compatible with Node.js |
| Python | 3.10 or later |
| Google Gemini API Key | Required for AI-powered features |
| Google OAuth Client ID | Optional, for Google sign-in |
| Google Chrome | Required for browser extension |

---

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/sandhiya-git-hub/ChronoTrace.git
```

Navigate to the project directory:

```bash
cd ChronoTrace
```

### Step 2: Install Dependencies

Install the frontend and backend dependencies:

```bash
npm run install:all
```

This installs dependencies for both packages.

### Step 3: Configure Environment Variables

Navigate to the backend directory:

```bash
cd backend
```

Create a `.env` file using the provided example:

```bash
cp .env.example .env
```

Configure the required environment variables according to your setup.

For AI functionality, configure your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
```

For optional Google authentication:

```env
GOOGLE_CLIENT_ID=your_google_oauth_client_id
```

Return to the project root after configuration.

---

## How to Run the Project

ChronoTrace consists of two independently running applications: the backend and frontend.

### Option 1: Run Backend and Frontend Separately

**Terminal 1 – Start Backend**

```bash
cd backend
npm run dev
```

The backend runs on:

```text
http://localhost:3000
```

**Terminal 2 – Start Frontend**

```bash
cd frontend
npm run dev
```

The frontend runs on:

```text
http://localhost:5173
```

Open the frontend URL in your browser:

```text
http://localhost:5173
```

The Vite development server automatically forwards `/api` requests to the backend.

### Option 2: Production Build

Build the frontend:

```bash
npm run build
```

Start the backend in production mode:

```bash
npm start
```

The backend serves the built frontend and API through port 3000 by default.

---

## First-Time Usage

After starting the application:

1. Open the ChronoTrace website.
2. Create an account using your name, username, email, and password.
3. Alternatively, sign in using Google if Google authentication has been configured.
4. Navigate to the device setup section.
5. Download the desktop agent or browser extension.
6. Configure the monitoring component and connect it to your account.
7. Allow the agent or extension to collect activity information.
8. Return to the dashboard.
9. Wait for activity events to synchronize.
10. Explore your activity timeline and productivity insights.

**Note:** The dashboard may initially appear empty because activity information must first be collected and synchronized.

---

## Understanding the Dashboard

The ChronoTrace dashboard provides an overview of recorded digital activity.

### Dashboard
Displays daily productivity information, activity statistics, and device connectivity.

### Activity Timeline
Displays reconstructed activity sessions in chronological order, with filtering, searching, and activity classification correction.

### Raw Activity
Provides access to recorded telemetry information for examining underlying activity events.

### AI Assistant
Allows users to ask natural-language questions about their recorded activity.

### Device Management
Provides device connection information and monitoring controls.

---

## Desktop Agent and Browser Extension

ChronoTrace provides two monitoring components.

### Python Desktop Agent

The desktop agent is responsible for collecting desktop application activity.

Main responsibilities:
- Foreground application monitoring.
- Window activity tracking.
- Activity duration collection.
- Idle-time detection.
- Activity synchronization with the backend.

The agent can be downloaded through the application's device setup workflow.

Run the downloaded agent using:

```bash
python chronotrace_agent.py
```

Keep the agent running while you want desktop activity monitoring.

### Chrome Browser Extension

The browser extension collects browser-specific activity information.

Main responsibilities:
- Active browser tab monitoring.
- Website domain and page title collection.
- Active and idle dwell-time tracking.
- Aggregated click, scroll, and mouse-movement counters.
- Safe page metadata extraction.
- URL sanitization.

To install the extension manually:

1. Download the extension package through ChronoTrace.
2. Extract the downloaded ZIP file.
3. Open Chrome.
4. Navigate to `chrome://extensions/`.
5. Enable Developer mode.
6. Select **Load unpacked**.
7. Select the extracted extension folder.
8. Open the extension popup to configure its connection if required.

---

## AI Assistant

ChronoTrace integrates Google's Gemini AI to provide intelligent productivity analysis.

The AI assistant uses recorded activity information to answer questions about the user's digital work patterns.

Example questions:

```text
What did I spend the most time studying or coding today?

How much active time versus idle time was measured?

What were my longest uninterrupted focus sessions?

Summarize my day in chronological order.

Which applications did I use the most?
```

The AI functionality is handled through the backend, keeping the Gemini API integration server-side.

A valid Gemini API key must be configured for AI-powered functionality.

---

## Data Storage and Management

ChronoTrace uses local JSON-based storage to maintain application data.

The default storage location is:

```text
backend/data/
```

Important storage files include:

| File | Purpose |
|---|---|
| `users.json` | User account information |
| `auth_sessions.json` | Authentication sessions |
| `chronotrace_live.json` | Live activity synchronization data |
| `api_trace.log` | API tracing information |
| `device.json` | Per-user device information |
| `telemetry.json` | Collected activity events |
| `sessions.json` | Reconstructed activity sessions |
| `summary.json` | Daily activity summaries |
| `event_index.json` | Event indexing and duplicate tracking |

User-specific activity information is maintained under:

```text
backend/data/users/
```

The data directory can be customized using the `CHRONOTRACE_DATA_DIR` environment variable.

---

## Backend and Frontend Ports

| Component | Default Port | Description |
|---|---:|---|
| Backend | 3000 | Express API server |
| Frontend | 5173 | Vite development server |

The frontend uses a Vite proxy to forward API requests to the backend during development.

In production, the backend serves the built frontend application.

---

## Security and Privacy

ChronoTrace is designed around lightweight, privacy-conscious activity monitoring.

Key privacy considerations:

- No continuous screenshot recording.
- No keystroke logging.
- No recording of mouse coordinates.
- Browser interaction information is collected as aggregated counters.
- Sensitive URL query parameters are removed during sanitization.
- Page metadata collection is skipped for recognized sensitive page categories.
- Passwords are stored using bcrypt hashing.
- Google ID tokens are verified by the backend.
- Device tokens are used to authenticate device activity submissions.
- AI API credentials are maintained on the server side.

**Important:** Privacy-conscious collection does not mean that all collected information is automatically anonymous or free of sensitive context. Users should review the monitoring components and deployment configuration before using the application with sensitive activities.

---

## Troubleshooting

### 1. Frontend Cannot Connect to Backend

**Possible cause:** The backend server is not running.

**Solution:**

```bash
cd backend
npm run dev
```

Verify that the backend is available at:

```text
http://localhost:3000
```

### 2. Dashboard Shows No Activity

**Possible causes:**
- Desktop agent is not running.
- Browser extension is not installed or enabled.
- Device connection has not been established.
- Activity events have not synchronized.

**Solution:**
- Verify that the monitoring component is running.
- Check the device connection status.
- Verify the server URL and device token.
- Refresh the dashboard after synchronization.

### 3. AI Assistant Is Not Responding

**Possible cause:** Gemini API configuration is missing or invalid.

**Solution:**
- Verify `GEMINI_API_KEY` in `backend/.env`.
- Restart the backend.
- Check the backend logs for API errors.

### 4. Google Sign-In Is Unavailable

**Possible cause:** Google OAuth is not configured.

**Solution:**
- Configure `GOOGLE_CLIENT_ID`.
- Verify the authorized JavaScript origins in Google Cloud Console.
- Restart the backend.

Email and password authentication can still be used without Google OAuth.

### 5. Browser Extension Is Not Collecting Activity

**Possible causes:**
- Extension is disabled.
- Extension permissions are unavailable.
- The current page is a restricted browser-internal page.
- The monitoring component is paused.

**Solution:**
- Open `chrome://extensions/`.
- Ensure the extension is enabled.
- Verify its configuration and device connection.

---

## Future Improvements

Potential future enhancements for ChronoTrace include:

- Advanced productivity pattern detection.
- Improved automatic task and context classification.
- Enhanced focus-session and interruption analysis.
- Detailed weekly and monthly productivity reports.
- Advanced activity visualization and analytics.
- Improved cross-platform desktop monitoring.
- Customizable privacy and data-retention settings.
- Exportable productivity reports.
- Enhanced AI-generated productivity recommendations.
- Improved synchronization and scalable database storage.

---

## License

Add the appropriate license information before distributing the project publicly.

---

**ChronoTrace – Understand Your Digital Time. Reconstruct Your Work. Improve Your Focus.**
