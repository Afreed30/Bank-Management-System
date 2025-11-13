# 🏦 Bank Management System — Python + MySQL

A complete **Bank Management System** implemented using **Python** and **MySQL**, supporting both **User** and **Admin** operations.  
This project includes account creation, login, transactions, PIN update, statements, and admin-level management.

---

## 📌 Features

### 👤 **User Features**
- Create new bank account  
- Login using Account Number + PIN  
- View account details  
- Withdraw money  
- Deposit / Credit money  
- Change 4-digit PIN  
- View transaction history (date range)  
- Automatic transaction logs  

### 🛡 **Admin Features**
- Admin login  
- View all users  
- View a specific user  
- View all transactions of a user  
- View transactions of a particular date  

---

## 🧩 ER Diagram

Upload the file named **ER_Diagram.png** to your repo and the diagram will display here:

![ER Diagram](ER_Diagram.png)

---

## 🛢️ Database Setup (MySQL)

### **1️⃣ Create Database**
```sql
CREATE DATABASE bank;
USE bank;
```

---

### **2️⃣ Create `users` Table**
```sql
CREATE TABLE users (
    acc_no BIGINT PRIMARY KEY,
    acc_holder VARCHAR(100),
    pin INT,
    balance INT,
    addhar_no BIGINT,
    age INT,
    address VARCHAR(255),
    account_type VARCHAR(20),
    ph_no BIGINT,
    date DATE,
    gender VARCHAR(10)
);
```

---

### **3️⃣ Create `trans` Table**
```sql
CREATE TABLE trans (
    id INT AUTO_INCREMENT PRIMARY KEY,
    acc_no BIGINT,
    type VARCHAR(20),
    amount INT,
    date DATETIME
);
```

---

### **4️⃣ Create `admins` Table**
```sql
CREATE TABLE admins (
    admin_id INT PRIMARY KEY,
    pin INT
);
```

Insert a default admin:
```sql
INSERT INTO admins VALUES (101, 1234);
```

---

## ⚙️ Installation

### **1️⃣ Clone the repository**
```bash
git clone https://github.com/YourUsername/Bank-Management-System.git
cd Bank-Management-System
```

### **2️⃣ Install dependencies**
```bash
pip install mysql-connector-python
```

### **3️⃣ Configure MySQL connection**

Update this in your `Database` class:

```python
self.conn = db.connect(
    user='root',
    password='YOUR_PASSWORD',
    host='localhost',
    database='bank'
)
```

---

## ▶️ Run the Application
```
python bank_system.py
```

---

## ✨ Highlights
- CLI-based banking system  
- OOP structured code  
- Persistent MySQL storage  
- Secure user authentication  
- Clean module separation  

---

## 🚀 Future Enhancements
- GUI version using Tkinter/PyQt  
- Export transactions as PDF  
- Notifications (Email/SMS)  
- Loan/EMI system  
- Online web dashboard  

---

## 🤝 Contributing
Pull requests are welcome.  
Feel free to report issues or request features.