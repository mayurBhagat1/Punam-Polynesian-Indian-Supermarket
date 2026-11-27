# 🌺 Punam Polynesian & Indian Supermarket

**A digital supermarket experience bringing Polynesian and Indian products closer to customers.**

[Website Status](#-development-and-launch-status) · [Key Features](#-key-features) · [Getting Started](#-getting-started) · [Security](#-authentication-and-security)

---

## 🚀 Official Website Launch Update

We’re excited to announce that the **Punam Polynesian & Indian Supermarket Website** has entered its final testing and validation stage.

Our development team is testing customer registration, login, online ordering, order tracking, product management, password recovery and website forms to identify and resolve any remaining issues before launch.

Recent improvements include role-based access control and a new **manager-approved password reset system**.

📅 **Estimated launch:** End of November 2026, subject to successful testing, validation and deployment preparations.

The official launch date will be confirmed once the website is ready.

### 🛒 Get Ready to Shop With Us!

Stay tuned for our official launch announcement! Once the website becomes available, customers will be able to browse our Polynesian and Indian products, create an account and place orders online.

Thank you for your patience, understanding and continued support. We look forward to sharing our new online supermarket with you!

---

## 🎥 Website Video Demonstrations

Explore the website through the following video demonstrations.

### 🌐 1. Public Website — Visitors Not Logged In

See how visitors can access the website and browse products without logging in.

https://github.com/user-attachments/assets/22b00a36-c5cc-4f1c-b869-6875626c109b

### 🛍️ 2. Customer Website

View the customer-facing pages and experience the website from a customer's perspective.

https://github.com/user-attachments/assets/62f28cb8-5ebd-4415-a52f-a305ec08a85a

---

## 🧭 About the Project

The Punam Polynesian & Indian Supermarket Website is being developed to provide customers, staff and managers with a convenient digital platform for supermarket services and daily operations.

The current website uses **Node.js, Express.js and EJS**, with a MySQL database to manage accounts, products, orders and password reset requests.

The active website files are located in the `backend` folder.

A modern React-based frontend is planned for future development and will be developed in the `frontend` folder.

## 🎯 Project Objectives

- 🛒 Allow customers to browse Polynesian and Indian supermarket products online.
- 📦 Enable registered customers to place and track orders.
- 👥 Provide account management for customers, staff and managers.
- 🧑‍💼 Support staff with product and order management.
- 🔐 Restrict access to features according to user roles.
- 🔑 Provide a manager-approved password recovery process.
- 📱 Create a simple, accessible and responsive website experience.

---

## 🌟 Key Features

### 👥 Customer Features

**1. Public Product Browsing**

Visitors can browse available products without creating an account or logging in.

**2. Customer Registration and Login**

Customers can register for an account and log in to access member features.

**3. Online Ordering**

Registered customers can place orders through the website.

**4. Order Tracking**

Customers can view their order status:

- Pending
- Complete
- Cancelled

The existing order cancellation feature allows customers to cancel an order within 30 seconds, where applicable.

**5. Forgot Password**

Customers who cannot access their accounts can submit a password reset request for manager review.

**6. Temporary Password Reset Codes**

Once a manager approves the request and verifies the user's identity, a temporary reset code can be issued.

- The code expires after 15 minutes.
- Each code can be used only once.
- The reset process does not require automated email delivery.

**7. Contact and Information Pages**

Customers can access supermarket contact information, business details and refund policy information.

**8. Responsive Website Design**

The website is designed to support desktop computers, tablets and mobile devices.

### 🛠️ Staff Features

- **Product management:** Add and update product information according to assigned permissions.
- **Order management:** View and process customer orders.
- **Staff accounts:** Log in using individual staff accounts.
- **Role-based restrictions:** Access only the website features permitted for the assigned role.

### 🧑‍💼 Manager Features

**1. User Management**

Managers can access user management features to maintain registered accounts and customer information.

**2. Role-Based Account Management**

The website supports three user roles.

| Role | Main access |
|---|---|
| Manager | User management and password reset approvals |
| Staff | Assigned product and order management features |
| Customer | Product browsing, ordering and account features |

**3. Password Reset Request Management**

Managers can access a dedicated page to review password reset requests.

The page displays information such as:

- User ID
- Customer or staff member's name
- Registered email address
- Account role
- Password reset approval option

**4. Manager-Approved Password Recovery**

Managers can review requests and approve them after verifying the user's identity. When a request is approved, the system generates a temporary reset code that the manager can provide directly to the verified user.

**5. Temporary Code Security**

The password reset system includes:

- Cryptographically generated temporary codes
- Hashed reset codes stored in MySQL
- A 15-minute expiration period
- Single-use reset codes
- Manager-only approval routes
- Password hashing using `bcryptjs`

Additional security controls are required before public deployment.

---

## 🔑 New Feature: Manager-Approved Password Reset

The website now includes a password reset process that does not depend on automated email delivery.

### How the Password Reset System Works

**Step 1 — Request a Password Reset**

The customer or staff member visits:

`/forgot-password`

They enter their registered email address and submit a password reset request.

**Step 2 — Save the Request in MySQL**

If the account exists, the system creates a pending request in the `password_reset_requests` table.

**Step 3 — Manager Reviews the Request**

An authorised manager logs in and visits:

`/manager/password-resets`

The manager reviews the request and verifies the user's identity.

**Step 4 — Manager Approves the Request**

After verification, the manager selects the approval option. The system generates a temporary reset code and displays it to the manager.

**Step 5 — User Receives the Code**

The manager provides the temporary code directly to the verified customer or staff member.

No automated email is required.

**Step 6 — User Creates a New Password**

The user visits:

`/reset-password`

They enter their registered email address, temporary reset code, new password and password confirmation.

**Step 7 — Password Is Updated**

If the details are valid, the system updates the password in MySQL and marks the temporary code as used.

The same code cannot be used again.

### Password Reset Pages

| Page | Route |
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
4. Staff use their permitted product and order management features.
5. Managers manage registered users and review password reset requests.
6. Users who forget their passwords submit reset requests.
7. Managers verify the user's identity and approve eligible requests.
8. Users enter their temporary codes to create new passwords.

---

## 🗄️ Database Management

The website uses **MySQL** to store and manage its information.

**Development database:** `punam_supermarket`

### Main Database Tables

| Table | Purpose |
|---|---|
| `user` | Stores customer, staff and manager accounts |
| `product` | Stores supermarket product information |
| `customer_orders` | Stores customer order information |
| `password_reset_requests` | Stores password reset requests and approval details |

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

The website currently includes the following authentication and security features:

- Session-based login
- Customer, staff and manager roles
- Role-restricted website routes
- Password verification using `bcryptjs`
- Hashed passwords stored in the database
- Manager-approved password reset requests
- Temporary password reset codes
- Expiring and single-use reset codes

### Security Improvements Before Public Launch

Further work and testing are required before production deployment, including:

- Secure session configuration and cookie settings
- Cross-site request forgery (CSRF) protection
- Rate limiting for login and password reset requests
- HTTPS configuration
- Secure environment variable and secret management
- Additional authentication and authorisation testing
- End-to-end testing of the password reset process

These checks are important before making the website publicly available.

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | Runs the website backend |
| Express.js | Handles routes and requests |
| EJS | Displays dynamic website pages |
| MySQL | Stores accounts, products, orders and reset requests |
| `mysql2` | Connects Node.js to MySQL |
| JavaScript | Provides website functionality and backend logic |
| HTML | Defines website page structure |
| CSS | Provides styling and responsive layouts |
| `express-session` | Manages login sessions |
| `bcryptjs` | Hashes and verifies passwords |
| Node.js Crypto | Generates and hashes temporary reset codes |
| React | Planned future frontend |
| Cloud hosting | Planned production deployment |

---

## 🚀 Getting Started

Follow these steps to run the website in a local development environment.

### 1. Install the Requirements

Install the following software:

- [Node.js](https://nodejs.org/)
- npm, included with Node.js
- MySQL Server
- [Visual Studio Code](https://code.visualstudio.com/) or another code editor

### 2. Open the Project

Open the Punam Supermarket project folder in Visual Studio Code.

The active website is located in the `backend` folder.

### 3. Install Dependencies

Open the terminal and run:

```bash
cd backend
npm install
```

On Windows PowerShell, use `npm.cmd install` if PowerShell blocks the `npm` command.

### 4. Set Up MySQL

Create the development database:

```sql
CREATE DATABASE IF NOT EXISTS punam_supermarket;
```

Import or create the required project tables:

- `user`
- `product`
- `customer_orders`
- `password_reset_requests`

Configure the database connection in the project's database configuration file.

The currently documented file path is:

`backend/models/databaseMoedel.mjs`

**Note:** Check the spelling of `databaseMoedel.mjs` against the actual filename in your project before running the application.

Keep database passwords and other credentials out of publicly shared source code. Use environment variables or another suitable secure configuration method.

### 5. Start the Website

From the `backend` folder, run:

```bash
npm.cmd start
```

The development server is expected to run at:

`http://localhost:8080`

This command assumes that the project's `package.json` defines a suitable `start` script.

### 6. Access the Website

Once the server is running, use the following local development routes.

| Page | Local URL |
|---|---|
| Homepage | [http://localhost:8080/](http://localhost:8080/) |
| Login | [http://localhost:8080/login](http://localhost:8080/login) |
| Forgot Password | [http://localhost:8080/forgot-password](http://localhost:8080/forgot-password) |
| Reset Password | [http://localhost:8080/reset-password](http://localhost:8080/reset-password) |
| Manager Password Resets | [http://localhost:8080/manager/password-resets](http://localhost:8080/manager/password-resets) |

The manager password reset page requires an authorised manager account.

These are local development URLs, not public website links.

---

## 🚧 Future Enhancements

The following improvements are planned for future development. They are not all available in the current version.

- ✨ **React Frontend:** Introduce a modern frontend to improve the user experience.
- 💳 **Online Payments:** Add online payment options.
- 📊 **Manager and Staff Dashboards:** Provide business analytics and operational reports.
- 🎁 **Loyalty Program:** Introduce customer rewards and special offers.
- 🔔 **Order Notifications:** Improve communication about order progress.
- 📱 **Mobile Experience:** Continue improving responsiveness and accessibility.
- 🔐 **Security Enhancements:** Strengthen authentication, account recovery and deployment security.
- ☁️ **Cloud Deployment:** Prepare the website for production hosting.

---

## 🧾 Current Development Summary

The following features have been implemented or developed in the current project.

- [x] Public product browsing
- [x] Customer registration and login
- [x] Customer, staff and manager account roles
- [x] Product management
- [x] Customer order management
- [x] Order tracking
- [x] MySQL database integration
- [x] Forgot Password request page
- [x] Manager password reset request page
- [x] Manager approval functionality
- [x] Temporary password reset code generation
- [x] Password reset form
- [x] Role-based access restrictions

The manager password reset request page and database request handling have been tested during development.

**Before launch:** Complete end-to-end password reset testing, form validation, security checks and deployment preparations. The checklist above describes developed features and does not mean every feature has completed production-level testing.

---

## 📅 Development and Launch Status

| Item | Current status |
|---|---|
| Website status | Final testing and form validation |
| Estimated launch | End of November 2026, subject to testing |
| Active backend | Node.js, Express.js and EJS |
| Database | MySQL |
| Latest feature | Manager-approved password reset without email |
| Planned frontend | React |
| Production deployment | Preparation required |

The official launch date will be confirmed after final testing, form validation, security improvements and deployment preparations.

Customers are encouraged to watch for the launch announcement and get ready to browse products, register and place orders online.

---

## ⚠️ Disclaimer and Copyright

This website is currently under development and may be updated, modified or improved before its official release.

The website and its associated software are subject to applicable laws and any agreed terms of use.

To the extent permitted by law, the creators are not responsible for losses arising from unauthorised modification, misuse or operation outside the intended environment. Nothing in this disclaimer excludes rights or guarantees that cannot lawfully be excluded.

### Copyright and Usage

All original website code, designs, documentation and related materials remain the intellectual property of their respective copyright owners.

Unauthorised copying, redistribution, modification or commercial use of protected materials is prohibited except where permitted by law or an applicable licence.

For commercial permissions relating to materials owned by Mayur Bhagat, prior written authorisation must be obtained.

© 2026 Mayur Bhagat — Punam Polynesian & Indian Supermarket. All rights reserved.

---

🌺 **Thank you for supporting Punam Polynesian & Indian Supermarket. We look forward to welcoming you to our online supermarket!**
