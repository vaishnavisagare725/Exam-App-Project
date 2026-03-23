# 📚 ExamApp – Online Exam Management System

A web-based **Exam Management System** built using **Django** and **MySQL**. This application allows users to create, manage, and attempt exams online with secure authentication and result tracking.

---

## 🚀 Features

- 👤 User Registration & Login  
- 📝 Create and Manage Exams  
- ❓ Add, Update, Delete Questions  
- ⏱️ Attempt Exams  
- 📊 Automatic Result Calculation  
- 🔐 Secure Authentication System  
- 📂 Admin Panel for Full Control  

---

## 🛠️ Tech Stack

- **Backend:** Django (Python)  
- **Database:** MySQL  
- **Frontend:** HTML, CSS, Bootstrap  

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/your-username/examapp.git
cd examapp
```

### 2. Create virtual environment
```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure MySQL Database
Update `settings.py` with your MySQL credentials.

### 5. Apply migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Create superuser
```bash
python manage.py createsuperuser
```

### 7. Run the server
```bash
python manage.py runserver
```

---

## 🔑 Admin Access

http://127.0.0.1:8000/admin/

---

## 📌 Future Improvements

- 📱 Responsive UI  
- 📈 Analytics Dashboard  
- 📧 Email Notifications  
- 🌐 REST API Integration  

---


## 🙌 Acknowledgement

Developed as part of learning **Django Web Development**.
