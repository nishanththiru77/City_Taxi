# Taxi Booking Application

A comprehensive MERN stack application for booking taxis, designed to provide a seamless travel experience. This project includes a robust backend for managing bookings, routes, and taxi fleets, coupled with a responsive frontend user interface.

## Tech Stack

This project uses the **MERN** stack:

*   **MongoDB**: NoSQL database for storing user, taxi, booking, and route data.
*   **Express.js**: Web application framework for Node.js, handling API routing and middleware.
*   **React**: Modern frontend library for building user interfaces (powered by Vite).
*   **Node.js**: JavaScript runtime environment for the backend server.

### Additional Libraries & Tools
*   **Authentication**: JWT (JSON Web Tokens) for secure user authentication.
*   **Frontend**: `react-router-dom` for navigation, `axios` for API requests, `jspdf` for generating documents.
*   **Backend**: `mongoose` for object data modeling, `dotenv` for environment management.
*   **AI Integration**: Integrated AI Assistant for user support.

## Features

*   **User Authentication**: Secure Sign Up and Login for users and admins.
*   **Search & Booking**: Search for taxis by source, destination, and date. View availability and prices.
*   **Booking Management**: Users can view their booking history (`My Bookings`) and generate receipts.
*   **Admin Dashboard**:
    *   **Manage Taxis**: Add, update, or remove taxis from the fleet.
    *   **Manage Routes**: Define routes, prices, and schedules.
    *   **View Bookings**: Oversee all system bookings.
*   **AI Chat Assistant**: Built-in chat widget to assist users with inquiries using AI.

## Installation & Setup

1.  **Clone the repository**
    ```bash
    git clone <repository_url>
    cd MERN-PROJECT-FINAL
    ```

2.  **Install Dependencies**
    
    Backend:
    ```bash
    cd backend
    npm install
    ```

    Frontend:
    ```bash
    cd ../frontend
    npm install
    ```

3.  **Environment Variables**
    Create a `.env` file in the `backend` directory with the necessary configurations (Port, MongoDB URI, JWT Secret).
    
    **Note regarding AI Configuration:**
    *   The project uses an AI integration for the chat feature.
    *   **Important**: The API key used for the AI functionality has been generated from **Gemini**. Please ensure this key is correctly configured in your environment variables.

4.  **Run the Application**
    
    Start the backend server:
    ```bash
    cd backend
    npm run dev
    ```

    Start the frontend development server:
    ```bash
    cd frontend
    npm run dev
    ```

## API Endpoints Overview

*   **Auth**: `/api/auth/register`, `/api/auth/login`
*   **Taxis**: `/api/taxis` (Get all), `/api/taxis/search` (Search functionality)
*   **Bookings**: `/api/bookings`
*   **AI Chat**: `/api/ai/chat`
