# 🩸 Blood Bank Management System

A web-based **Blood Bank Management System** that connects blood donors with patients and helps administrators manage blood stock and requests efficiently. ❤️

## Features

- Role-based login for Admin, Donor and Patient
- Donor and patient registration with blood group and location
- Blood stock management per blood group
- Blood request submission with stock availability check
- Donor matching by blood group and location
- Email notifications to matching donors (PHPMailer)
- Donor response ("I'll Donate") with email notification to the patient
- Admin dashboard to view donors, requests and committed donors, and to fulfil requests
- Landing page with eligibility criteria, do's and don'ts, and blood compatibility chart

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS |
| Backend | PHP (PDO) |
| Database | MySQL |
| Email | PHPMailer, Gmail SMTP |
| Server | Apache (XAMPP) |

## Database Tables

| Table | Purpose |
|---|---|
| `users` | Login credentials and role |
| `donors` | Donor details linked to users |
| `patients` | Patient details linked to users |
| `blood_stock` | Available units per blood group |
| `blood_requests` | Patient requests and status |
| `donor_responses` | Donor responses to requests |

## 📂 Project Structure

```text
Blood_Bank_Management_System/
├── css/style.css
├── PHPMailer/
├── config.php
├── index.php
├── register.php
├── logout.php
├── admin_dashboard.php
├── donor_dashboard.php
├── patient_dashboard.php
├── donor_respond.php
├── fulfill_request.php
├── update_stock.php
├── send_email.php
├── database.sql
└── logo.png
```

## 🚀 Setup

1. Install XAMPP and start Apache and MySQL.
2. Place this project in `C:\xampp\htdocs\bloodbank\`.
3. Open phpMyAdmin and import `database.sql`.
4. Open `send_email.php` and replace the placeholders with your own Gmail address and Gmail App Password.
5. Open `http://localhost/bloodbank` in your browser.

## 🔑 Default Admin Login

- **Email:** `admin@bloodbank.com`
- **Password:** `admin123`

## Workflow

1. Donors and patients register.
2. A patient submits a blood request; the system checks stock.
3. Matching available donors (same blood group and location) receive an email.
4. A donor logs in and clicks **"I'll Donate"**; the patient receives an email.
5. The admin sees the committed donor and fulfils the request, which reduces stock.

## Known Limitations

- Passwords are hashed with MD5 (to be replaced with `password_hash`).
- Exact blood group matching only (no compatibility matching).
- Email credentials are configured directly in `send_email.php`.

## Future Improvements

- Bcrypt password hashing and CSRF protection
- Blood group compatibility matching
- SMS notifications
- Donation history tracking

## 👩‍💻 Author

**Abarna Jeyabharathi L**  
B.Tech Information Technology  
Velammal College of Engineering and Technology

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file.

---

### ⭐ Support This Project

If you like this project or find it helpful:

- Give this repository a star.
- Fork the repository.
- Share it with others.

**Every star motivates further development! ❤️**

🩸 *Donate Blood, Save Lives!*
