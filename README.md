# 🌺 Punam Polynesian & Indian Supermarket Website

## 🚀 Official Launch Update

We're excited to share an update on the upcoming launch of the **Punam Polynesian & Indian Supermarket Website**!

During our final code inspection and testing, we identified opportunities to improve several existing features and introduce new functionality.

These improvements include enhanced account management, role-based access, and a new manager-approved password reset system that allows users to recover access to their accounts without email verification.

To ensure the website meets our quality, functionality and security requirements, we have decided to extend the development timeline slightly.

**Our expected launch period is November to December 2026**, subject to the completion of final testing and deployment preparations.

Thank you for your continued support, patience and understanding. We look forward to sharing more updates as we approach the official launch.

---

## 🧭 Introduction

The **Punam Polynesian & Indian Supermarket Website** is being developed to provide customers, staff and managers with a convenient digital platform for supermarket services and daily operations.

The website currently operates through a **Node.js and Express.js backend**, using EJS templates to display its pages.

The active website files are located in the `backend` folder.

A modern **React-based frontend** is planned for a future release and will be developed in the `frontend` folder.

The system uses a MySQL database to manage customer accounts, product information, orders and password reset requests.

---

## 🎯 Purpose

The main purpose of this website is to:

- 🛒 Allow customers to explore Polynesian and Indian supermarket products online.
- 📦 Allow registered customers to place and track orders.
- 👥 Provide account management for customers, staff and managers.
- 🧑‍💼 Help staff manage supermarket products and orders.
- 🔐 Provide role-based access to different website features.
- 🔑 Allow users to request password resets with manager approval.
- 📱 Provide a simple and accessible website experience across different devices.

---

## 🌟 Key Features

### 👥 Customer Features

**1. Public Product Browsing**

Visitors can browse available products without needing to log in.

**2. Customer Registration and Login**

Customers can create accounts and securely log in to access member features.

**3. Online Ordering**

Registered customers can place orders through the website.

**4. Order Tracking**

Customers can view their order status, including:

- Pending
- Complete
- Cancelled

The existing order cancellation feature allows customers to cancel an order within 30 seconds, where applicable.

**5. Forgot Password**

Customers who cannot access their accounts can submit a password reset request.

**6. Password Reset Using a Temporary Code**

After a manager approves the request and verifies the user's identity, the customer can receive a temporary reset code.

The code is valid for 15 minutes and can only be used once.

**7. Contact and Information Pages**

Customers can access contact information, supermarket details and refund policy information.

**8. Mobile-Friendly Design**

The website is designed to support desktop, tablet and mobile users.

### 🛠️ Staff Features

**1. Product Management**

Staff can manage supermarket products according to their assigned permissions, including adding and updating product information.

**2. Order Management**

Staff can view and process customer orders.

**3. Staff Login**

Staff members have their own accounts with role-based access.

**4. Access Restrictions**

Staff access is limited to the website features permitted for their role.

### 🧑‍💼 Manager Features

**1. User Management**

Managers can access user management features to maintain registered accounts and customer information.

**2. Role-Based Account Management**

The website supports three user roles:

| Role | Main access |
|---|---|
| Manager | User management and password reset approvals |
| Staff | Assigned product and order management features |
| Customer | Product browsing, ordering and account features |

**3. Password Reset Request Management — New**

Managers can access a dedicated page to review pending password reset requests.

The manager page displays:

- User ID
- Customer or staff member's name
- Registered email address
- Account role
- Password reset approval option

**4. Manager-Approved Password Reset — New**

Managers can approve password reset requests after verifying the user's identity.

When a request is approved, the system generates a temporary reset code.

The manager can provide this code directly to the verified user.

**5. Temporary Code Security**

The password reset system includes:

- Securely generated temporary codes
- Hashed reset codes stored in MySQL
- A 15-minute expiration period
- Single-use codes
- Manager-only approval routes
- Password hashing using bcrypt

Additional security controls are planned before public deployment.

---

## 🔑 New Feature: Manager-Approved Password Reset

The website now includes a password reset system that does not require sending emails.

### How the Password Reset System Works

**Step 1 — Request Password Reset**

A customer or staff member visits:

`/forgot-password`

The user enters their registered email address and submits a password reset request.

**Step 2 — Save Request in MySQL**

If the account exists, the website creates a pending request in the database.

The system uses the `password_reset_requests` table.

**Step 3 — Manager Reviews Request**

An authorised manager logs into the website and visits:

`/manager/password-resets`

The manager can view pending requests and verify the user's identity.

**Step 4 — Manager Approves Request**

After verification, the manager selects **Approve**.

The system generates a temporary reset code and displays it to the manager.

**Step 5 — User Receives Code**

The manager provides the temporary code directly to the verified user.

No automated email is required.

**Step 6 — User Creates a New Password**

The user visits:

`/reset-password`

The user enters:

- Registered email address
- Temporary reset code
- New password
- Password confirmation

**Step 7 — Password Updated**

If the details are valid, the system updates the password in MySQL.

The temporary code is marked as used and cannot be reused.

### Password Reset Pages

| Page | URL |
|---|---|
| Forgot Password | `/forgot-password` |
| Reset Password | `/reset-password` |
| Manager Password Reset Requests | `/manager/password-resets` |

The manager approval page is restricted to authenticated manager accounts.

---

## 🔄 How the Website Works

1. Visitors open the supermarket website and browse products.
2. Customers register or log in to access ordering features.
3. Customers place orders and track their progress.
4. Staff access their permitted product and order management features.
5. Managers manage registered users and review password reset requests.
6. Users who forget their passwords request manager approval.
7. After identity verification, managers issue temporary reset codes.
8. Users enter the codes to create new passwords.

---

## 🗄️ Database Management

The website uses **MySQL** to store and manage its information.

The current development database is:

`punam_supermarket`

### Main Database Tables

| Table | Purpose |
|---|---|
| `user` | Stores registered customer, staff and manager accounts |
| `product` | Stores supermarket product information |
| `customer_orders` | Stores customer order information |
| `password_reset_requests` | Stores manager-approved password reset requests |

### Password Reset Database Information

The `password_reset_requests` table stores information such as:

- Request ID
- User ID
- Request status
- Hashed temporary reset code
- Code expiration time
- Request creation date
- Approval date
- Approving manager ID
- Password reset completion date

Temporary reset codes are stored as hashes rather than plain text.

---

## 🔐 Authentication and Security

The website uses several authentication and security features.

**Current features include:**

- Session-based login
- Customer, staff and manager roles
- Role-restricted website routes
- Password verification using bcrypt
- Hashed passwords in the database
- Manager-approved password reset requests
- Temporary reset codes
- Expiring and single-use reset codes

**Before public launch**, further security work is required, including secure session configuration, CSRF protection, rate limiting, HTTPS, secret management and additional testing.

---

## 🚧 Future Enhancements

The following improvements are planned for future development:

- ✨ **React Frontend** — Introduce a modern frontend for an improved user experience.
- 💳 **Online Payments** — Support online payment options.
- 📊 **Manager and Staff Dashboards** — Provide business analytics and operational reports.
- 🎁 **Loyalty Program** — Introduce customer rewards and special offers.
- 🔔 **Order Notifications** — Improve communication about order progress.
- 📱 **Mobile Experience Improvements** — Continue improving responsiveness and accessibility.
- 🔐 **Security Enhancements** — Strengthen authentication, account recovery and deployment security.

These features are planned and are not all available in the current development version.

---

## 🧾 Current Development Summary

The website currently includes the following implemented or developed features:

- ✅ Public product browsing
- ✅ Customer registration and login
- ✅ Customer, staff and manager account roles
- ✅ Product management
- ✅ Customer order management
- ✅ Order tracking
- ✅ MySQL database integration
- ✅ Forgot Password request page
- ✅ Manager password reset request page
- ✅ Manager approval functionality
- ✅ Temporary password reset code generation
- ✅ Password reset form
- ✅ Role-based access restrictions

The manager password reset request page and database request handling have been tested during development. Full end-to-end password reset testing and security checks should be completed before launch.

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | Runs the website backend |
| Express.js | Handles routes and requests |
| EJS | Displays dynamic website pages |
| MySQL | Stores accounts, products, orders and reset requests |
| mysql2 | Connects Node.js to MySQL |
| JavaScript | Website functionality and backend logic |
| HTML | Website page structure |
| CSS | Styling and responsive layouts |
| express-session | Manages login sessions |
| bcryptjs | Hashes and verifies passwords |
| Node.js Crypto | Generates and hashes reset codes |
| React (Planned) | Future frontend development |
| Cloud Deployment (Planned) | Future production hosting |

---

## 🚀 Getting Started

### 1. Install Requirements

Make sure the following software is installed:

- Node.js
- npm
- MySQL Server
- A code editor such as Visual Studio Code

### 2. Open the Project

Open the Punam Supermarket project folder in Visual Studio Code.

The active website is located inside the `backend` folder.

### 3. Install Dependencies

Open the terminal and run:

```bash
cd backend
npm install
```

On Windows PowerShell, `npm.cmd install` can be used if PowerShell blocks the `npm` command.

### 4. Set Up MySQL

Create the database:

```sql
CREATE DATABASE IF NOT EXISTS punam_supermarket;
```

Import the project's database tables and data, including:

- `user`
- `product`
- `customer_orders`
- `password_reset_requests`

Configure the database connection in:

`backend/models/databaseMoedel.mjs`

Database passwords and other credentials should be kept out of publicly shared source code.

### 5. Start the Website

From the backend folder, run:

```powershell
npm.cmd start
```

The development server runs at:

`http://localhost:8080`

### 6. Access the Website

**Homepage**

`http://localhost:8080/`

**Login**

`http://localhost:8080/login`

**Forgot Password**

`http://localhost:8080/forgot-password`

**Reset Password**

`http://localhost:8080/reset-password`

**Manager Password Reset Requests**

`http://localhost:8080/manager/password-resets`

The manager page requires an authorised manager account.

---

## 📅 Development and Launch Status

**Current Status:** Development and testing

**Expected Launch:** November–December 2026

**Active Website:** Node.js, Express.js and EJS

**Planned Frontend:** React

**Current Database:** MySQL

**Latest Feature Added:** Manager-approved password reset system without email

The official launch date will be confirmed after final testing, security improvements and deployment preparations.

---

## ⚠️ Disclaimer & License

This website is currently under development and may be updated, modified or improved before its official release.

The website and its associated software are provided subject to applicable laws and any agreed terms of use.

To the extent permitted by law, the creators are not responsible for losses arising from unauthorised modification, misuse or operation outside the intended environment. Nothing in this disclaimer excludes rights or guarantees that cannot lawfully be excluded.

**Copyright and Usage**

All original website code, designs, documentation and related materials remain the intellectual property of their respective copyright owners.

Unauthorised copying, redistribution, modification or commercial use of protected materials is prohibited except where permitted by law or an applicable licence.

For commercial permissions, prior written authorisation must be obtained from Mayur Bhagat.

**© 2026 Mayur Bhagat — Punam Polynesian & Indian Supermarket. All rights reserved.**

---
