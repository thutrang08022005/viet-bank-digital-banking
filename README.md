# Green Bank Digital Banking

> Digital banking project referenced in my internship CV.

Green Bank Digital Banking is an academic team project developed as a web and mobile banking application. The system supports core customer banking workflows, including user authentication, account management, transaction history, money transfer, notifications, and mobile access.

## Project Overview

The application was designed to provide users with digital banking features through a responsive web interface and a mobile-packaged version. Core workflows focus on account access, viewing transaction information, performing fund transfers, and supporting secure user interactions.

## My Contribution — Do Thi Thu Trang

**Role:** Full-Stack Developer

My main contributions focused on the core banking workflows of the system:

- Developed most core modules of the digital banking application, excluding utility-service features.
- Implemented frontend flows for account management, transaction history, and money transfer.
- Worked with Firebase-backed authentication and application data handling for core user and transaction workflows.
- Packaged the React application for mobile deployment using Capacitor.

## Contribution Scope

This is an academic team project. The original repository was initially created by another team member. My contribution focused on the core banking workflows described above; utility-service modules were outside my implementation scope.

## Key Features

- User authentication and account access
- Account information management
- Transaction history viewing
- Money transfer workflows
- Notification support
- Mobile application packaging using Capacitor

## Tech Stack

| Area | Technologies |
|---|---|
| Frontend | ReactJS, TypeScript, Vite, Tailwind CSS |
| Backend / Services | Firebase Authentication, Firestore / Realtime Database, Cloud Functions |
| Mobile Packaging | Capacitor |
| Tools | Git, GitHub, Visual Studio Code |

## Repository Structure

```text
green-bank-app-main/
├── android/              # Mobile packaging project
├── functions/            # Firebase Cloud Functions
├── public/               # Static assets
├── src/                  # React/TypeScript application source
├── firebase.json         # Firebase project configuration
├── capacitor.config.ts   # Capacitor mobile configuration
└── package.json          # Project dependencies and scripts
