# 🏨 BookMyStay – AI-Powered Hotel Booking Web Application

**BookMyStay** is a full-stack hotel booking web application built using **Python, Django, MySQL, HTML, CSS, JavaScript, and Bootstrap**. It provides a platform where customers can discover hotels, submit booking requests, and interact with an AI-powered Travel Concierge. Hotel providers can manage their properties, handle booking requests, and communicate with customers.

The application combines traditional hotel booking functionality with **Generative AI, database tool calling, automated email notifications, and complete booking workflows**.

---

## 🚀 Key Features

### 👤 Customer Features
- Customer registration and login
- Search hotels based on location
- Browse available hotels
- View detailed hotel information, including images, descriptions, pricing, addresses, and ratings
- Submit hotel booking requests
- Receive booking status updates through email
- View booking details and booking history
- Interact with the AI Travel Concierge

### 🏨 Hotel Provider Features
- Provider registration and login
- Add new hotel properties
- Edit and update hotel information
- Manage hotel pricing, addresses, descriptions, and other details
- Upload multiple hotel images
- Delete individual hotel images
- View customer booking requests
- Accept booking requests with room allotment
- Decline booking requests with automated email notifications
- Manage booking acceptance history

### 🤖 AI Travel Concierge
- AI-powered travel assistant integrated with Google Gemini
- Database tool calling using the `search_hotels` function
- Fetch hotel information directly from the MySQL database
- Destination recommendations based on travel preferences and budgets
- Personalized trip planning and itinerary generation
- Basic non-diagnostic travel health tips and packing suggestions
- Indian emergency helpline information:
  - 112 – Emergency response
  - 1363 – Tourist helpline
  - 108 – Ambulance
  - 1091 – Women helpline
- Domain guardrails to restrict unrelated queries

### 📩 Booking & Email Management
- Customer booking request workflow
- Provider-side booking request management
- Booking acceptance and room allotment
- Booking rejection notifications
- Automated email communication
- Booking confirmation emails
- Booking status and history management

### 🔎 Hotel Discovery
- Location-based hotel search
- Dynamic hotel listings
- Hotel cards with essential information
- Dedicated hotel details pages
- Star-based hotel classification
- Responsive hotel image display

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, Django |
| Database | MySQL |
| Frontend | HTML5, CSS3, JavaScript |
| UI Framework | Bootstrap 5, Bootstrap Icons |
| AI & LLM | Google GenAI SDK, Gemini |
| AI Integration | Function Calling / Tool Calling |
| Database Operations | Django ORM |
| Email | SMTP Email Integration |
| Image Handling | Django Media/Image Handling |
| Development Tools | Git, GitHub, VS Code / PyCharm |

---

## 🔄 Application Workflow

### Customer Booking Workflow

```text
          Customer
              |
              v
       Register / Login
              |
              v
       Search Hotels / AI
              |
              v
       View Hotel Details
              |
              v
       Submit Booking Request
              |
              v
     Hotel Provider Receives Request
              |
              v
       Provider Reviews Request
              |
        +-----+-----+
        |           |
        v           v
      Accept       Decline
        |           |
        v           v
   Room Allotment   Rejection Email
        |
        v
   Confirmation Email
        |
        v
   Booking History Updated
```

### AI Travel Concierge Workflow

```text
       Customer Message
              |
              v
       Gemini LLM Analysis
              |
              v
       Function Calling
              |
              v
       search_hotels(city)
              |
              v
       Django ORM Query
              |
              v
       MySQL Database
              |
              v
       Hotel Information
              |
              v
       Gemini Generates Response
              |
              v
       Response to Customer
```

---

## 📂 Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Gurappa41/BookMyStay-with-AI-Travel-Assitent.git
```

```bash
cd BookMyStay
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure MySQL Database

Create a MySQL database named `bookmystay`.

Update the database configuration in Django's `settings.py`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'bookmystay',
        'USER': 'root',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

### 6. Configure Email Settings

Add your SMTP configuration to `settings.py`:

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your_email@gmail.com'
EMAIL_HOST_PASSWORD = 'your_app_password'
```

**Note:** Use a Gmail App Password instead of your regular Gmail password.

### 7. Configure Gemini API Key

Set your Gemini API key as an environment variable.

**Windows CMD:**

```cmd
set GEMINI_API_KEY=your_gemini_api_key
```

### 8. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 9. Start the Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

---

## 📚 What I Learned

Developing BookMyStay provided practical experience in building a complete full-stack web application using Django.

Key learning outcomes:

- Implementing Django models, views, forms, URL routing, and templates.
- Working with Django ORM and MySQL database operations.
- Developing authentication and session management.
- Implementing complete CRUD operations for hotel management.
- Handling multiple image uploads and image deletion.
- Integrating SMTP-based email notifications.
- Implementing customer and hotel provider workflows.
- Integrating Generative AI using the Google GenAI SDK.
- Implementing function calling to connect an LLM with live database queries.
- Understanding how frontend, backend, database, and AI components interact in a real-world application.

One of the most valuable experiences was implementing the complete booking lifecycle, from hotel discovery and booking requests to provider approval, room allotment, email communication, and booking history.

---

## 🔮 Future Enhancements

Potential improvements planned for future versions:

- [ ] Online payment integration
- [ ] Room availability management
- [ ] Customer reviews and ratings
- [ ] Advanced hotel search filters
- [ ] Booking cancellation functionality
- [ ] Maps and location integration
- [ ] OTP verification and password reset
- [ ] REST API development using Django REST Framework
- [ ] Cloud deployment

---

## ⭐ Project Highlights

- Full-stack Django hotel booking application
- Separate customer and hotel provider workflows
- AI Travel Concierge with database tool calling
- Gemini-powered hotel search and travel recommendations
- MySQL database integration using Django ORM
- Hotel and multiple-image management
- Complete booking request and approval workflow
- Automated email communication
- Responsive Bootstrap user interface
- Real-world CRUD and database operations

---

## 👨‍💻 Developer

**Avula Gurappa**

B.Tech – Computer Science & Engineering (Artificial Intelligence)

**Technical Skills:** Python | Django | MySQL | JavaScript | HTML | CSS | Bootstrap | LLMs & Generative AI

- GitHub: [Gurappa41](https://github.com/Gurappa41)

---

⭐ If you find this project interesting, consider giving the repository a star!
