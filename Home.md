# Moment of Us - Mobile App Wiki

This wiki provides documentation and information about the Moment of Us mobile app frontend project.

## Table of Contents

* [Project Overview](#project-overview)
* [Architecture](#architecture)
* [UI Design](#ui-design)
* [Code Style Guide](#code-style-guide)
* [API Integration](#api-integration)
* [Third-Party Libraries](#third-party-libraries)
* [Deployment](#deployment)
* [Troubleshooting](#troubleshooting)


## Project Overview

Moment of Us is a mobile journaling app designed for individuals and couples to capture and share their life experiences. This repository contains the frontend code for the mobile application, built using .NET MAUI.

**Key Features (MVP):**

* Journal entry creation and editing
* User authentication (login/signup)
* Sharing a journal with another user


## Architecture

The mobile app follows the Model-View-ViewModel (MVVM) architectural pattern.

* **Models:** Represent the data structures for journal entries, users, etc.
* **Views:** Define the user interface (screens and layouts).
* **ViewModels:**  Handle the presentation logic and data binding for the views.

The app communicates with a backend API (located in a separate repository) to perform actions such as user authentication, data storage, and sharing.

## UI Design

The UI design for Moment of Us prioritizes simplicity and user-friendliness.  

**Key Screens:**

* **Login/Signup:**  Allows users to create accounts or log in.
* **Journal Entry List:** Displays a list of the user's journal entries.
* **Entry Editor:**  Provides an interface for creating and editing entries.
* **Sharing:** Allows users to share a journal with another user.

**Design Principles:**

* Clean and minimalist aesthetic.
* Intuitive navigation.
* Clear and concise information hierarchy.

**[Link to design mockups or Figma prototypes (if available)]**

## Code Style Guide

* **C# Coding Conventions:** Follow the standard C# coding conventions and best practices.
* **Naming Conventions:** Use descriptive names for variables, methods, and classes.
* **Code Comments:**  Add clear and concise comments to explain complex logic or functionality.
* **XAML Styling:** Use consistent styling for XAML elements to maintain a unified look and feel.

## API Integration

The mobile app communicates with the backend API using HTTP requests.

**API Endpoints:**

* **[List the API endpoints and their purpose (e.g., `/api/users` for user registration)]**

**Authentication:**

* The app uses [authentication method (e.g., JWT)] to authenticate API requests.

**Data Serialization:**

* The app uses [JSON/XML] for data serialization when communicating with the API.

## Third-Party Libraries

* **[List any third-party libraries used in the project and their purpose (e.g., a library for image uploads)]**

## Deployment

**Build Process:**

* The app can be built using Visual Studio 2022.
* The build process generates separate APK (Android) and IPA (iOS) files for distribution.

**App Stores:**

* The app will be deployed to the Google Play Store and Apple App Store.

**[Add specific instructions for building and deploying the app to each platform]**

## Troubleshooting

**Common Issues:**

* **[List any known issues or common problems users might encounter and their solutions]**

**Debugging:**

* **[Provide tips for debugging the app (e.g., using the debugger in Visual Studio)]**

**Reporting Bugs:**

* **[Provide instructions for users to report bugs (e.g., through a feedback form or GitHub issues)]**
