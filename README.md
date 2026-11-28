# 🏦 OikkoBank – Advanced Digital Banking Management System

<p align="center">
  <img src="/images//Capture.PNG" alt="OikkoBank Dashboard Overview" width="100%" />
</p>

<p align="center">
  A modern, secure, and responsive digital banking management system built with Next.js, TypeScript, Redux Toolkit, and Node.js.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-Blue?logo=typescript" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-764ABC?logo=redux" alt="Redux Toolkit" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Node.js-339933?logo=node.js" alt="Node.js" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb" alt="MongoDB" />
</p>

---

## 🌐 Live Demo

- **Live Website:** [OikkoBank](https://oikko-bank-frontend.vercel.app/)
- **Frontend Repository:** [OikkoBank Frontend](https://github.com/khalekuzzamandev/OikkoBank-Frontend)
- **Backend Repository:** [OikkoBank Backend](https://github.com/khalekuzzamandev/OikkoBank-Backend)

---


## 📌 Project Overview

**OikkoBank** is an advanced digital banking management system designed to simulate a real-world banking environment.

The platform provides a complete banking workflow where customers can manage multiple bank accounts, transfer funds, submit deposit and withdrawal requests, apply for loans, and monitor their financial activities.

The system includes three primary roles: **Admin, Bank Staff, and Customer**. Each role has specific permissions and responsibilities to ensure secure banking operations and proper financial management.

The main goal of this project is to demonstrate secure authentication, role-based authorization, transaction consistency, database management, and professional fintech user experience.

---

## ✨ Key Features

### 🔐 Authentication & Authorization
- Secure user authentication.
- Three role-based dashboards.
- Role-based route protection.
- Protected API endpoints.
- Customer-specific financial data access.
- Demo login system for all three roles.

### 👨‍💼 Admin Dashboard
- Complete banking overview and analytics.
- Total customers and bank accounts.
- Total bank balance.
- Deposit and withdrawal statistics.
- Transaction monitoring.
- Customer management.
- Bank account management.
- Activate, deactivate, freeze, and unfreeze accounts.
- Loan application approval and rejection.
- Suspicious transaction monitoring.

### 🧑‍💻 Bank Staff Dashboard
- Register new customers.
- Create customer bank accounts.
- Verify customer information.
- View customer account details.
- Monitor banking transactions.
- Search transactions by transaction ID.
- Filter transactions by date and type.
- Review pending deposit and withdrawal requests.
- Flag suspicious transactions.
- Review loan applications.
- Add internal notes and forward loan applications for admin approval.

### 👤 Customer Dashboard
- Personalized banking dashboard.
- View total account balance.
- View total deposits and withdrawals.
- Manage multiple bank accounts.
- View account information.
- Check recent transactions.
- Transfer funds between accounts.
- Transfer money to other bank customers.
- Submit deposit requests.
- Submit withdrawal requests.
- Apply for loans.
- Track loan application status.
- View transaction history.
- Download account statements.

### 💸 Fund Transfer
- Transfer money between personal accounts.
- Transfer money to other customers.
- Recipient account number validation.
- Available balance validation.
- Transaction PIN verification.
- Account status verification.
- Transaction limit validation.
- Unique transaction ID generation.
- Sender and receiver transaction records.

### 💰 Deposit & Withdrawal
- Submit deposit requests.
- Submit withdrawal requests.
- Pending request management.
- Staff/Admin approval workflow.
- Request rejection workflow.
- Transaction status tracking.

### 🏦 Loan Management
- Apply for different loan types.
- Submit requested loan amount.
- Select loan duration.
- Provide monthly income and employment status.
- Track loan application status.
- Admin approval and rejection.
- Loan disbursement transaction records.
- Loan repayment history.

### 📊 Analytics & Data Visualization
- Banking overview statistics.
- Monthly transaction volume.
- Deposit vs withdrawal comparison.
- Account distribution.
- Loan application statistics.
- Customer financial activity.

### 📱 Responsive Design
- Desktop-friendly dashboard.
- Tablet-responsive layouts.
- Mobile-friendly navigation.
- Responsive tables and forms.
- Consistent banking design system.

---

## 👥 User Roles & Permissions

The application provides three primary roles.

### 1. Admin

**Admin has full control over the banking management system.**

Permissions:
- Access the admin dashboard.
- View banking analytics.
- Manage all customers.
- Create and manage bank accounts.
- Activate or deactivate customer accounts.
- Freeze or unfreeze accounts.
- Manage transaction limits.
- Approve or reject deposit requests.
- Approve or reject withdrawal requests.
- Approve or reject loan applications.
- Monitor suspicious transactions.
- View transaction history.

### 2. Bank Staff

**Staff handles daily banking operations and customer services.**

Permissions:
- Access the staff dashboard.
- Register new customers.
- Create customer bank accounts.
- Verify customer information.
- View customer details.
- Monitor banking transactions.
- Search and filter transactions.
- Review deposit and withdrawal requests.
- Flag suspicious transactions.
- Review loan applications.
- Add internal notes.
- Forward loan applications for admin approval.

**Restrictions:**
- Cannot approve their own loan applications.
- Cannot modify bank-wide financial settings.
- Cannot access admin-only management features.

### 3. Customer

**Customers can manage their personal banking activities.**

Permissions:
- Access their personal dashboard.
- View their bank accounts.
- Check account balances.
- Transfer funds.
- Submit deposit requests.
- Submit withdrawal requests.
- Apply for loans.
- View loan application status.
- View transaction history.
- Download account statements.
- Manage multiple accounts.

**Restrictions:**
- Cannot access other customers' financial information.
- Cannot modify account balances directly.
- Cannot approve their own deposit or withdrawal requests.
- Cannot access admin or staff dashboards.

---

## 🔑 Demo Login Credentials

Use the following credentials to explore all three dashboards.

| Role | Email | Password |
|---|---|---|
| Customer | customer@gmail.com | hello123 |
| Staff | ahad@gmail.com | HELLO123 |
| Admin | admin@gmail.com | Admin@123 |

### Demo Account Access

**Customer Login**
- Email: `customer@gmail.com`
- Password: `hello123`
- Access: Customer Dashboard

**Staff Login**
- Email: `ahad@gmail.com`
- Password: `HELLO123`
- Access: Staff Dashboard

**Admin Login**
- Email: `admin@gmail.com`
- Password: `Admin@123`
- Access: Admin Dashboard

> These are assessment demo credentials. Use only simulated banking data. Change or disable demo credentials before any production deployment.

---

## 🛠️ Technology Stack

### Frontend
- Next.js (App Router)
- React
- TypeScript
- Tailwind CSS
- Redux Toolkit
- React Redux
- Recharts
- Lucide React
- Framer Motion

### Backend
- Node.js
- Express.js
- TypeScript
- MongoDB
- Mongoose
- REST API

### Authentication & Security
- Better Auth
- Role-Based Access Control (RBAC)
- Protected API routes
- Transaction PIN validation
- Server-side validation

### State Management
- Redux Toolkit
- Feature-based Redux slices
- Centralized authentication state
- Account state management
- Transaction state management
- Loan state management

---

## 🏗️ Redux Toolkit Architecture

Redux Toolkit is used for centralized global state management.

The application organizes Redux logic into separate feature-based modules.

Example structure:

```text
src/
├── redux/
│   ├── store.ts
│   ├── hooks.ts
│   └── features/
│       ├── auth/
│       │   └── authSlice.ts
│       ├── users/
│       │   └── userSlice.ts
│       ├── accounts/
│       │   └── accountSlice.ts
│       ├── transactions/
│       │   └── transactionSlice.ts
│       ├── deposits/
│       │   └── depositSlice.ts
│       ├── withdrawals/
│       │   └── withdrawalSlice.ts
│       └── loans/
│           └── loanSlice.ts
```

### Redux Responsibilities

- Authentication state management.
- Logged-in user information.
- Account information.
- Transaction data.
- Deposit and withdrawal requests.
- Loan application data.
- Loading and error states.

---

## 🔄 Banking Transaction Workflow

### Fund Transfer Workflow

1. Customer selects a sender account.
2. Enters the recipient account number.
3. Provides the transfer amount.
4. Enters a transaction description.
5. Provides the transaction PIN.
6. Backend validates the sender and recipient accounts.
7. Backend verifies account status, available balance, transaction PIN, and limits.
8. The transfer is processed.
9. Both sender and receiver transaction records are created.
10. A unique transaction reference is generated.

### Deposit Workflow

1. Customer submits a deposit request.
2. Request status becomes Pending.
3. Staff/Admin reviews the request.
4. Admin/authorized staff approves or rejects it.
5. Approved deposits update the account balance and generate a transaction record.

### Withdrawal Workflow

1. Customer submits a withdrawal request.
2. Request status becomes Pending.
3. Staff/Admin reviews the request.
4. The request is approved or rejected.
5. Approved withdrawals update the account balance and generate a transaction record.

### Loan Workflow

1. Customer submits a loan application.
2. Application status becomes Pending.
3. Staff reviews customer information.
4. Staff adds internal notes.
5. Application is forwarded for admin approval.
6. Admin approves or rejects the application.
7. Approved loans are disbursed through a recorded banking transaction.

---

## 🔒 Security Implementation

Security and financial data integrity are essential parts of OikkoBank.

Implemented security principles include:

- Role-based authorization.
- Protected dashboard routes.
- Server-side API authorization.
- Account ownership verification.
- Server-side balance validation.
- Transaction PIN verification.
- Duplicate transaction prevention.
- Transaction history preservation.
- Validation of recipient account information.
- Prevention of unauthorized balance modifications.
- Proper error handling.

> Financial operations should use database transactions or atomic operations wherever supported. Frontend validation alone is never sufficient for banking security.

---

## 🗄️ Database Structure

The system uses MongoDB for storing banking data.

Main data models:

| Model | Purpose |
|---|---|
| User | Stores user information and roles |
| Account | Stores customer bank accounts |
| Transaction | Stores financial transaction records |
| Deposit | Stores deposit requests |
| Withdrawal | Stores withdrawal requests |
| Loan | Stores loan applications and details |
| Notification | Stores banking notifications |

### Account Types
- Savings Account
- Current Account
- Business Account

### Transaction Types
- Deposit
- Withdrawal
- Fund Transfer
- Loan Disbursement
- Loan Repayment

### Transaction Statuses
- Pending
- Completed
- Failed
- Reversed

### Loan Statuses
- Pending
- Under Review
- Approved
- Rejected
- Active
- Completed

---

## ⚙️ Environment Variables

Create a `.env` file in the backend project and configure the required environment variables.

Example:

```env
PORT=5000
DATABASE_URL=your_mongodb_connection_string
BETTER_AUTH_SECRET=your_auth_secret
BETTER_AUTH_URL=http://localhost:3000
```

Frontend `.env.local`:

```env
NEXT_PUBLIC_BASE_URL=http://localhost:5000
```

> Configure the actual variables required by your project. Never commit `.env` or `.env.local` files to GitHub.

---

## 🚀 Local Installation & Setup

### Prerequisites

- Node.js 20+
- npm
- MongoDB
- Git

### 1. Clone the Frontend Repository

```bash
git clone https://github.com/khalekuzzamandev/OikkoBank-Frontend.git

cd OikkoBank-Frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create `.env.local` and add the required frontend environment variables.

### 4. Run the Frontend

```bash
npm run dev
```

Frontend will run at:

```text
http://localhost:3000
```

### 5. Run the Backend

Clone your backend repository and install dependencies.

```bash
npm install
```

Configure the backend `.env` file, then run:

```bash
npm run dev
```

Backend will run at:

```text
http://localhost:5000
```

---

## 🌍 Deployment

### Frontend Deployment
The Next.js frontend can be deployed using Vercel.

1. Push the frontend code to GitHub.
2. Import the repository into Vercel.
3. Configure frontend environment variables.
4. Deploy the application.
5. Verify all dashboard routes and API integrations.

### Backend Deployment
The Express.js backend can be deployed using a Node.js hosting provider.

1. Push the backend code to GitHub.
2. Configure backend environment variables.
3. Connect MongoDB.
4. Deploy the backend.
5. Update the frontend API URL with the deployed backend URL.

---

## 📂 Project Repositories

| Project | Repository |
|---|---|
| Frontend | [OikkoBank-Frontend](https://github.com/khalekuzzamandev/OikkoBank-Frontend) |
| Backend | Add Backend Repository URL |

---

## 🎯 Project Goals

OikkoBank aims to demonstrate:

- Real-world banking workflow implementation.
- Secure authentication and authorization.
- Modular Next.js application architecture.
- Redux Toolkit global state management.
- REST API integration.
- Financial transaction consistency.
- Database design and management.
- Professional fintech UI/UX.
- Responsive web application development.

---

## 👨‍💻 Developer

**Md. Khalekuzzaman**

- GitHub: [@khalekuzzamandev](https://github.com/khalekuzzamandev)
- LinkedIn: [Md. Khalekuzzaman](https://www.linkedin.com/in/khalekuzzamandev/)
- Portfolio: [khalekuzzaman.vercel.app](https://khalekuzzaman.vercel.app/)

---

<p align="center">
  <b>OikkoBank – Banking Made Simple, Secure & Smart.</b>
</p>

<p align="center">
  Built with ❤️ using Next.js, TypeScript, Redux Toolkit, and Node.js.
</p>
