# 🗑️ Smart Waste Management System

A locality-based waste management platform designed to monitor waste levels, track collection locations, generate automated alerts, and support efficient waste collection planning.

## Overview

The system provides a centralized dashboard for monitoring waste bins across different localities. It uses simulated sensor data to demonstrate waste-level monitoring and helps identify areas that require collection.

## Features

- **Locality-Based Monitoring:** Monitor waste levels across multiple localities.
- **Automated Alerts:** Generate SMS and email alerts when the average waste level in a locality reaches the configured 70% threshold.
- **Dashboard:** View locality waste levels, alerts, and collection priorities.
- **IoT Simulation:** Simulate waste-bin sensor updates through API endpoints.
- **Map Integration:** Display bin locations with color-coded markers using Google Maps.
- **Route Planning:** Generate collection routes with distance and time estimates.
- **Notifications:** Support SMS notifications through Twilio and email notifications.
- **Collection Scheduling:** Classify collection requirements by priority.

## Tech Stack

**Backend**
- Node.js
- Express.js
- REST APIs

**Database**
- MongoDB
- Mongoose

**Integrations and Services**
- Google Maps
- Twilio
- Nodemailer
- Node-Cron

**Frontend**
- HTML
- CSS
- JavaScript

## Project Structure

```text
smart-waste-management/
├── models/
│   ├── Alert.js
│   ├── Bin.js
│   └── Locality.js
├── public/
├── routes/
│   ├── alerts.js
│   ├── bins.js
│   ├── localities.js
│   └── optimization.js
├── services/
│   └── notifications.js
├── .env.example
├── .gitignore
├── package.json
├── seed.js
└── server.js
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB (local installation or MongoDB Atlas)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/kushkhushi27-dev/smart-waste-management.git
```

2. Navigate to the application directory:

```bash
cd smart-waste-management/smart-waste-management-master
```

3. Install dependencies:

```bash
npm install
```

4. Create your environment file:

```bash
cp .env.example .env
```

On Windows PowerShell, you can use:

```powershell
Copy-Item .env.example .env
```

5. Configure your MongoDB connection and API credentials in `.env`.

6. Seed the sample data:

```bash
npm run seed
```

7. Start the application:

```bash
npm start
```

8. Open the dashboard:

```text
http://localhost:3000
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/bins` | Retrieve all bins |
| GET | `/api/bins/locality/:id` | Retrieve bins by locality |
| POST | `/api/bins` | Create a bin |
| PUT | `/api/bins/:binId/level` | Update waste level |
| GET | `/api/localities` | Retrieve localities and average waste levels |
| POST | `/api/localities` | Create a locality |
| GET | `/api/localities/:id` | Retrieve locality details |
| GET | `/api/alerts` | Retrieve alerts |
| PUT | `/api/alerts/:id/status` | Update alert status |
| POST | `/api/test-alert/:localityId` | Trigger a test alert |
| GET | `/api/routes/collection-needed` | Find localities requiring collection |
| GET | `/api/routes/optimize/:localityId` | Generate a collection route |

## Environment Variables

Configure the following variables in your `.env` file:

```env
MONGODB_URI=your_mongodb_connection_string

TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=your_twilio_phone_number

EMAIL_USER=your_email
EMAIL_PASS=your_email_app_password

GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

**Important:** Never commit your `.env` file or expose API keys and credentials publicly.

## Sample Data

The project includes sample data for three Mumbai localities:

- Downtown
- Bandra West
- Andheri East

The sample dataset contains bins with different waste levels to demonstrate monitoring and collection prioritization.

## Future Enhancements

- Integration with physical IoT waste sensors.
- Predictive waste-level forecasting.
- Native mobile applications for collection workers.
- Advanced historical analytics.
- Multi-city and multi-tenant support.

---

**Note:** IoT sensor readings are simulated for demonstration purposes. Actual hardware integration requires additional setup.
