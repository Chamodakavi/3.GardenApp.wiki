
# 1. System Overview

FarmOwn is a android mobile app (built in React Native) connected to Firebase services to provide plant-growing guidance and a simple agricultural marketplace. It emphasizes usability, real-time data access, and scalability.

2. System Architecture (C4 Model)

## Level 1 - Context

User → Mobile App → Firebase Services ( Firestore)

## Level 2 - Containers

### 1. Mobile App

* React Native app
* State management using Provider
* Firebase SDKs integrated for backend services

### 2. Firebase Services

* Auth: Handles user login/signup
* Firestore: Stores guides, products, and user profiles
* Storage: Manages images and media
* Crashlytics (optional): Monitors runtime errors
* Cloud Functions (planned): For backend logic

# 3. Technology Stack

* Frontend	        React Native
* Backend (BaaS)	Firebase (Firestore, Auth)
* State Management	Provider
* CI/CD	                GitHub Actions
* Infrastructure	Firebase CLI, GitHub

# 4. Data Model

Firestore Collections

users/
  └── {userId} → {name, email, password,address,tp}

instructions/
  └── {guideId} → {image, name, guide[] }

seeds/
  └── {itemId} → {name, price, description, image}

# 5. Development Workflow

* GitHub repository with main branch
* PR-based workflow with branch protection and reviews
* Issue templates for bugs/features
* GitHub Projects for planning and tracking
* CI/CD pipeline using GitHub Actions:
* Lint checks
* Unit/widget testing
* React Native builds

# 6. CI/CD Pipeline

## * GitHub Actions Pipeline

* build	        Pull dependencies, run tests, build app
* test	        Run unit and widget tests

# 7. Security

* Firebase Authentication used for secure access
* Firebase Firestore rules to control read/write access
* Role-based access planned for future (seller/admin)

8. Limitations

* No payment or order flow
* Basic seller view

# 9. Future Enhancements

Payment integrations.
Offline access & caching with Hive/Local Storage.
Analytics dashboard for admin.
