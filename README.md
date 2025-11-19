# Django Framework Project
A complete Django-based eCommerce/product management application with user authentication, cart system, category filtering, search, and admin functionalities.

## Features

* User Registration & Login
* Add to Cart functionality
* Cart Quantity & Total Calculation
* Product Search (by name, description, or price)
* Category filtering
* Trending & Offer product filtering
* Add Products (Admin functionality)
* Profile Management
* Secure Django Authentication System

## Tech Stack

* **Backend:** Django 5
* **Frontend:** HTML, CSS, Bootstrap
* **Database:** SQLite3
* **Authentication:** Django Auth

## Project Structure

```
myproject/
│
├── base/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── templates/
│
├── user_auth/
│   ├── views.py
│   ├── urls.py
│
└── myproject/
    ├── settings.py
    ├── urls.py
```

## How to Run the Project

### 1. Create Virtual Environment

```
python -m venv myenv
myenv\Scripts\activate
```

### 2. Install Requirements

```
pip install -r requirements.txt
```

### 3. Run Migrations

```
python manage.py makemigrations
python manage.py migrate
```

### 4. Start the Server

```
python manage.py runserver
```

## Deployment

Deployment steps will be added based on platform selected (PythonAnywhere / Render).

## Screenshots

(Add screenshots here later)

## License

This project is open-source.
