# Asad Medical System

## Overview
A comprehensive Django-based medical management system for clinics/hospitals.
Manage Doctors, Employees, Clients, Bookings, and Departments efficiently.

## Features
- **Doctors & Departments**: Manage medical staff and specializations.
- **Clients & Medical History**: Track patient data and history.
- **Bookings**: Schedule appointments with services.
- **Employees & Contracts**: HR management.
- **Security**: Role-based access and authentication.

## Installation

1. **Clone the repository**:
   ```bash
   git clone <repository_url>
   cd asad
   ```

2. **Set up Environment Variables**:
   Copy `.env.example` to `.env` and fill in your secrets.
   ```bash
   copy .env.example .env
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Database Migrations**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

5. **Create Superuser**:
   ```bash
   python manage.py createsuperuser
   ```

6. **Run Server**:
   ```bash
   python manage.py runserver
   ```

## Usage
- Access `/login/` to sign in.
- Dashboard provides an overview of system status.
- Use the sidebar to navigate between modules.
