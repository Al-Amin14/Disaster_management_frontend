# Disaster Management System: Frontend

**DisasterSafe** is a React web app for monitoring disasters and alerting people near them. It uses the browser's location to show nearby emergencies such as floods, cyclones, earthquakes and fires, sends notifications when a disaster comes within range, and includes user signup and login.

The Express/MongoDB API is in a separate repo: [Disaster_management_backend](https://github.com/Al-Amin14/Disaster_management_backend).

## Features

- **Emergency alert dashboard**
  - Detects your location with the Geolocation API (falls back to a default location if access is denied)
  - Measures your distance to each disaster with the Haversine formula
  - Adjustable alert radius (10–300 km)
  - Filters: All, Nearby, Critical, High, Moderate
  - Severity levels (Critical, High, Moderate, Low), each with its own color and icon
  - In-app toast notifications and browser push notifications for disasters inside your radius
  - Live monitoring mode that adds a simulated new alert every 30 seconds
  - Stat cards for total, nearby and critical alerts
- **Authentication:** signup and login pages connected to the backend API, with the JWT stored in `localStorage`
- **Protected routes:** the `/dashboard` route requires login
- Home and About pages, plus a shared navigation bar

> Disaster data is currently mock/simulated data in `src/utils/Emergencyalertutils.js`.

## Tech Stack

- React 19
- Vite 7
- React Router 7
- Tailwind CSS plus custom CSS
- ESLint

## Pages

| Route | Page |
|-------|------|
| `/` | Home |
| `/about` | About |
| `/emergency-alerts` | Emergency Alert System |
| `/signup` | Create account |
| `/login` | Login |
| `/dashboard` | Dashboard (protected) |

## Project Structure

```
src/
├── components/
│   ├── AlertCart.jsx              # Alert card
│   ├── Navbar.jsx
│   ├── NotificationTemporary.jsx  # Toast notification
│   ├── ProtectedRoute.jsx
│   └── StatCard.jsx
├── pages/
│   ├── About.jsx
│   ├── Dashboard.jsx
│   ├── Emergencyalert.jsx
│   ├── Home.jsx
│   ├── Login.jsx
│   └── Signup.jsx
├── styles/                        # Page-level CSS
├── utils/
│   ├── api.js                     # Auth API calls
│   └── Emergencyalertutils.js     # Haversine, severity config, mock data
├── App.jsx                        # Routes
└── main.jsx
```

## Getting Started

### Prerequisites

- Node.js 18+
- The backend API running on `http://localhost:5000` (needed for signup and login)

### Installation

```bash
git clone https://github.com/Al-Amin14/Disaster_management_frontend.git
cd Disaster_management_frontend
npm install
```

### Run

```bash
npm run dev
```

Open the URL Vite prints, usually `http://localhost:5173`.

### Other Scripts

```bash
npm run build     # Production build
npm run preview   # Preview the production build
npm run lint      # Run ESLint
```

## Configuration

The API base URL is set in `src/utils/api.js`:

```js
const API_BASE_URL = "http://localhost:5000/api";
```

Change it if your backend runs somewhere else.
