# Login & Registration System using PHP and MySQL

This repository contains a **Login and Registration System** developed using **PHP**, **MySQL**, **Bootstrap** and **CSS**. The system includes functionality for both **user** and **admin** login, with redirection to appropriate dashboard pages upon successful authentication.

---

## 🔐 Features

- User registration with basic validation
- User login authentication
- Admin login with predefined credentials
- Session management for access control
- Role-based redirection (user/admin)
- Clean and responsive UI using custom CSS

---

## 🧑‍💼 Admin Credentials

To access the admin dashboard, use the following credentials:

- **Email:** `admin@hotel.com`  
- **Password:** `admin1234`

> Admins are redirected to `admin.php`, while registered users are redirected to `index.php`.

---

## 📸 Screenshots

### Login Page
<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/c1b9f8fd-324d-47c7-bbf8-4e67af11fe3f" />


### Registration Page
<img width="1901" height="1091" alt="image" src="https://github.com/user-attachments/assets/2e246f11-4b64-4557-950e-6eaab4529660" />

---

## ⚙️ Setup Instructions

1. **Clone the repository**
   ```bash
    git clone https://github.com/vaishnavi-parodkar/login-registration-php-mysql.git
   ```
2. Move to XAMPP htdocs folder:
  ```
    C:\xampp\htdocs\
  ```
3. Start Apache and MySQL from the XAMPP Control Panel.
4. Create the database:

  Open http://localhost/phpmyadmin

  Create a new database (e.g., login_register)

  Create a table named users with the following structure:

  ```
    CREATE TABLE users (
      id INT AUTO_INCREMENT PRIMARY KEY,
      name VARCHAR(100) NOT NULL,
      email VARCHAR(100) NOT NULL UNIQUE,
      password VARCHAR(255) NOT NULL,
      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  );
  ```
5. Update database credentials in database.php if necessary.

6. Open the login page in your browser:

  ```
    http://localhost/login-registration-php-mysql/login.php
  ```
---

## 🗂 Project Structure
  ```bash
  login-registration-php-mysql/
  │
  ├── login.php             # Login page
  ├── registration.php      # Registration page
  ├── index.php             # User dashboard
  ├── admin.php             # Admin dashboard
  ├── database.php          # DB connection
  ├── logout.php            # Logout and session destroy
  ├── style.css             # CSS styling
  └── README.md             # Project documentation
  ```

---

## 📌 Notes
- Passwords are stored in plain text for simplicity. For production, use password_hash() and password_verify().

- No email verification or password reset functionality included.

- This project is intended for educational and demonstration purposes.

---

## 📬 Contact

For any queries or collaborations, feel free to connect:

**Vaishnavi Parodkar**  
📧 Email: vaishnaviparodkar@gmail.com
🔗 GitHub: [@vaishnavi-parodkar](https://github.com/vaishnavi-parodkar)

---
