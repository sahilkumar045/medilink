# MediLink – Patient Healthcare Management Platform

MediLink is a full-stack healthcare management application built to make personal health information easier to organize, access, and manage.

It brings patient records, health tracking, medical reports, appointments, and clinician access together in one platform.

## Key Features

### Patient Dashboard
- View an overview of personal health information.
- Access medical reports and appointments.
- Navigate between healthcare services through a centralized dashboard.

### Patient Profile
- Manage personal details and health information.
- Maintain medical history and relevant patient records.

### Medical Records
- Upload and manage medical documents.
- Access previously stored reports.
- Keep important healthcare information organized.

### Health Tracking
- Calculate BMI using patient measurements.
- Monitor daily water intake.
- Track sleep schedules and consistency.
- View health information through dashboard indicators.

### Health Journal
- Record symptoms and health observations.
- Review previous journal entries.
- Maintain a history of personal health information.

### Appointment Management
- Browse available healthcare options.
- View appointment information.
- Access appointment-related details through the dashboard.

### Clinician Dashboard
- Separate clinician authentication and registration.
- Access assigned patient information.
- Review patient history and relevant medical records.

### Emergency QR Access
- Generate a secure QR credential for emergency access.
- Allow authenticated clinicians to access limited emergency information.
- Use time-limited, read-only emergency sessions.
- Maintain access logs through audit records.
- Regenerate or revoke QR credentials.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| Styling | Tailwind CSS |
| Build Tool | Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Authentication | JWT |
| API Testing | Postman |
| Version Control | Git, GitHub |

## Project Structure

```text
MediLink/
├── public/
├── server/
├── src/
├── index.html
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites
- Node.js
- npm
- MongoDB

### 1. Clone the Repository

```bash
git clone https://github.com/sahilkumar045/MedLink.git
cd MedLink
```

### 2. Install Frontend Dependencies

```bash
npm install
```

### 3. Install Backend Dependencies

```bash
npm --prefix server install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `server` directory and configure the required environment variables.

Use the variable names expected by the backend. Keep passwords, database credentials, and secret keys private.

### 5. Run the Application

Start the backend using its configured development script:

```bash
cd server
npm run dev
```

Start the frontend in another terminal from the project root:

```bash
npm run dev
```

Open the local URL displayed in the frontend terminal.

## Testing

Run backend tests:

```bash
npm --prefix server test
```

Create a production frontend build:

```bash
npm run build
```

A running MongoDB instance may be required for database-dependent tests.

## Project Objectives

- Centralize personal healthcare information.
- Improve accessibility of medical records.
- Encourage regular health monitoring.
- Simplify symptom and health-history tracking.
- Provide controlled emergency access to essential patient information.

## Disclaimer

MediLink is an educational healthcare management project. It is not a certified medical device and does not replace professional medical advice, diagnosis, or treatment.

**MediLink – Better Organized Healthcare.**
