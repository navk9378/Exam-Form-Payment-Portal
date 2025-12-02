# Exam-Form-Payment-Portal
A full-stack web application where students can register, log in, fill exam forms, and make online payments, while Admins can manage forms, submissions, and transactions.This project includes secure role-based authentication, payment integration, and PDF receipt generation.

**📌 Project Overview**
This system is designed to simplify the process of exam form submission and fee payment.
It includes two roles:
User (Student) — fills forms and makes payments
Admin — manages exam forms and monitors all submissions & payments
The platform supports secure payments (Razorpay/Stripe) and generates PDF receipts upon successful transactions.

**🔐 User Features (Student Portal)**

✔ Register and Login
✔ View available exam forms
✔ Fill and submit exam form details
✔ Pay exam fees via Razorpay / Stripe
✔ Download PDF receipt after successful payment
✔ View past submissions & payments

**🛠️ Admin Features (Admin Panel)**

✔ Create, update, delete exam forms
✔ View all user submissions
✔ Track payment records (Success / Failed)
✔ Dashboard showing:

Total Users
Total Forms
Total Submissions
Total Transactions

Revenue Summary
✔ Secure Admin-only access

**🧰 Tech Stack Used**
**Backend**

.NET / .NET Core (C#)
REST APIs
Entity Framework Core
MVC Pattern
SQL Server / MySQL

**Frontend**

Vue.js (Preferred) OR
React.js
Tailwind CSS / Bootstrap

**Other Integrations**

JWT Authentication (Role-based: User/Admin)
Payment Gateway: Razorpay / Stripe
PDF Generation: iTextSharp / QuestPDF
API Documentation: Swagger / Postman
