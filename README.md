# Revathik_aiproject

Ai_project
API DOCUMENTATION
AI Customer Support Ticket System

Project Overview
This project is a Django REST API with JWT authentication and AI-powered ticket support system.

Authentication APIs
Register User
POST /api/register/

Request: { "username": "user", "email": "user@gmail.com", "password": "123456" }

Login (JWT)
POST /api/token/

Request: { "username": "user", "password": "123456" }

Response: { "access": "token", "refresh": "token" }

Ticket APIs
Create Ticket
POST /api/tickets/ Authorization: Bearer

Request: { "title": "Login issue", "description": "Cannot login" }

Response: { "id": 1, "title": "Login Issue", "description": "Cannot login", "category": "Authentication", "status": "RESOLVED", "ai_response": "Please reset your password..." }
Get All Tickets
GET /api/tickets/ Authorization: Bearer

Get Single Ticket
GET /api/tickets//

Delete Ticket
DELETE /api/tickets//

AI Features
Auto category detection: Authentication, Billing, Technical, Account, Other

AI response generation using Gemini API

Tech Stack
Django
Django REST Framework
JWT Authentication
Google Gemini AI
HTML/CSS/JS
How to Run

python manage.py runserver
Open http://127.0.0.1:8000
