# AU Activity Record

A web app where university departments log their activities, and the Internal Quality Assurance Cell (IQAC) reviews and exports them.

## Who uses it

| Role | What they can do |
|---|---|
| **Head of department** | Add, edit and download activity records, and confirm that each reporting period is complete |
| **IQAC** | Create activity types with their own fields, view and export records, see department confirmations, and manage users |

## Features

- Activity types with custom fields, such as text, number, date, link or a fixed list
- Filters and CSV export for records
- Email and password or Google sign-in, with email verification
- Separate areas for each role

## Built with

React 19, TypeScript, Vite, Tailwind CSS, Redux Toolkit and React Router, with Appwrite for sign-in, data and server functions.

## Run it locally

You need Node.js and an Appwrite project with the collections and functions listed below.

```bash
git clone https://github.com/UDKARAN5684/AU_Activity_Record.git
cd AU_Activity_Record
npm install
cp .env.sample .env
npm run dev
```

Fill in `.env` before you start the app:

| Variable | Value |
|---|---|
| `VITE_APPWRITE_API_URL` | Appwrite API endpoint |
| `VITE_APPWRITE_PROJECT_ID` | Appwrite project ID |
| `VITE_DATABASE_ID` | Database ID |
| `VITE_USER_COLLECTION_ID` | Users collection |
| `VITE_DEPARTMENT_COLLECTION_ID` | Departments collection |
| `VITE_ACTIVITIES_COLLECTION_ID` | Activities collection |
| `VITE_CONFIRMATION_COLLECTION_ID` | Department confirmations collection |
| `VITE_APPWRITE_CREATE_COLLECTION_FUNCTION_ID` | Function that creates an activity type |
| `VITE_APPWRITE_UPDATE_COLLECTION_FUNCTION_ID` | Function that updates an activity type |
| `VITE_APPWRITE_DELETE_USER_FUNCTION_ID` | Function that deletes a user |

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Checks types and builds for production |
| `npm run lint` | Runs ESLint |
| `npm run preview` | Serves the production build locally |

## Project structure

```text
src/
  api/appwrite.ts   All Appwrite calls
  pages/hod/        Head of department screens
  pages/iqac/       IQAC screens
  pages/auth/       Sign-in, sign-up and email verification
  routes/           Routes for each role
  store/            Redux store
  components/       Shared UI
```
