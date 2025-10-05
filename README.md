# 🏛️ Event Management API Capstone Project

A RESTful API built with Django and Django REST Framework for managing events, user registration, and RSVPs.

## Project Goal
The goal of this project is to build a robust API that handles user-generated content, manages model relationships, and implements access control.

## Week 1 Progress (Initial Setup)

* **Project Setup:** Basic Django core, configuration, and apps (`users`, `events`) are initialized (files created locally after cloning).
* **Core Dependencies:** Django and Django REST Framework will be installed locally.
* **Custom User Model:** The `CustomUser` model is defined.

## API Endpoints Overview
(This section will be expanded as the project develops)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/register/` | Create a new user account. | Public |
| `POST` | `/api/login/` | Authenticate a user and get a token. | Public |
| `GET` | `/api/events/` | List all upcoming events. | Public |
