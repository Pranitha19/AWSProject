# AWS Campus Events

A serverless event-registration application built with a React frontend and an AWS SAM backend. Users can view events and register for available slots; the registration flow uses a DynamoDB transaction to create the registration and decrement available slots together.

## What is implemented

- React + Vite frontend for listing events and starting registration
- Amazon Cognito hosted sign-in flow through AWS Amplify configuration
- API Gateway REST endpoints defined in an AWS SAM template
- Node.js Lambda handlers for:
  - listing events
  - creating an event
  - registering for an event
- DynamoDB tables for events and registrations
- Transactional registration write with a conditional slot decrement to avoid overbooking
- Frontend API client that sends a Cognito ID token when registering

## Architecture

```mermaid
flowchart LR
    User --> Frontend[React + Vite frontend]
    Frontend --> Cognito[Amazon Cognito hosted sign-in]
    Frontend --> APIGW[API Gateway]
    APIGW --> GetEvents[Lambda: getEvents]
    APIGW --> CreateEvent[Lambda: createEvent]
    APIGW --> Register[Lambda: registerEvent]
    GetEvents --> Events[(DynamoDB Events table)]
    CreateEvent --> Events
    Register --> Events
    Register --> Registrations[(DynamoDB Registrations table)]
```

The SAM template in `campus-events/backend/template.yaml` defines the API, Lambda functions, and DynamoDB tables. Frontend hosting is not defined in the template.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/events` | List events |
| `POST` | `/events` | Create an event |
| `POST` | `/events/{eventId}/register` | Register for an event and decrement available slots |

## Project structure

```text
AWSProject/
└── campus-events/
    ├── backend/
    │   ├── src/
    │   │   ├── common.js
    │   │   ├── createEvent.js
    │   │   ├── getEvents.js
    │   │   └── registerEvent.js
    │   ├── package.json
    │   └── template.yaml
    └── frontend/
        ├── src/
        │   ├── api.js
        │   ├── auth.js
        │   ├── App.jsx
        │   └── main.jsx
        ├── .env.example
        └── package.json
```

## Getting started

### Prerequisites

- Node.js and npm
- AWS SAM CLI
- AWS account and credentials configured for deployment
- Amazon Cognito user pool/app client values for the frontend environment

### Deploy the backend

```bash
cd campus-events/backend
sam build
sam deploy --guided
```

After deployment, copy the `ApiUrl` output from the SAM stack.

### Configure and run the frontend

```bash
cd campus-events/frontend
cp .env.example .env
npm install
npm run dev
```

Update `.env` with your deployed API URL and Cognito values:

```bash
VITE_API_BASE=https://YOUR_API.execute-api.REGION.amazonaws.com/prod
VITE_AWS_REGION=us-east-1
VITE_COGNITO_USERPOOL_ID=YOUR_USERPOOL_ID
VITE_COGNITO_APP_CLIENT_ID=YOUR_APP_CLIENT_ID
VITE_COGNITO_DOMAIN=your-domain.auth.us-east-1.amazoncognito.com
VITE_REDIRECT_SIGN_IN=https://yourdomain.com
VITE_REDIRECT_SIGN_OUT=https://yourdomain.com/logout
```

Build the frontend for production with:

```bash
npm run build
```

## Testing

No automated test suite is included in this repository. Manual verification should cover event listing, event creation through the API, Cognito sign-in, successful registration, registration when no slots remain, and the transactional slot decrement.

## Limitations and future improvements

- The SAM template does not define an API Gateway authorizer, even though the frontend sends a Cognito token for registration. Add and test an authorizer before relying on authenticated API access.
- Event update/delete and registration-management screens are not implemented in the current frontend/backend code.
- Frontend hosting, notifications, and production monitoring resources are not defined in the SAM template.
- The backend uses the AWS SDK for JavaScript v2; migrating to SDK v3 would modernize the Lambda code.
- Future work could add request validation, automated tests, CI/CD, and infrastructure for static hosting.
