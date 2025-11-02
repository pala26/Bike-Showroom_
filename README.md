# Bike-Showroom_
A Basic Online Bike Showroom 

# 🏍️ PalaBikes - Online Bike Showroom (Client-Side Simulation)

**PalaBikes** is a modern, responsive web application designed to showcase a range of motorcycles and scooters. It features a product carousel, user authentication simulation, a "Saved Bikes" feature, and a simulated bike booking process, all powered entirely by **HTML, Tailwind CSS, and vanilla JavaScript**.

> **Note:** This project is a **front-end simulation**. User data, including accounts, saved items, and bookings, are managed locally using **browser's Local Storage** and are **not** stored on a secure server or database.

## ✨ Features

* **Responsive Design:** Built with **Tailwind CSS** for a mobile-first, modern user experience.
* **Product Carousel:** Displays bikes categorized into sections like *Sports Bikes*, *Cruiser Bikes*, and *Off-Road Bikes*, with navigation arrows to move between categories.
* **Simulated Authentication:** Users can **Register** and **Log In** using placeholder logic that stores credentials in Local Storage for persistent session management.
* **User Dashboard:** Once logged in, a dropdown menu appears with access to:
    * **Saved Bikes:** Users can "like" or "bookmark" bikes, which are persisted locally.
    * **Book a Bike:** A modal form that simulates a booking process, including selection of model, state/city (using pre-defined Indian locations), and a simulated payment flow (UPI, Net Banking, Cash).
    * **My Bike:** Displays details of the most recent simulated booking.
    * **View Profile & Help/Support**
* **Custom Notifications:** Uses a custom `showCustomAlert` function instead of the native `alert()` for better UI integration.
* **India-Specific Logic:** The booking modal is pre-populated with **Indian States and Cities** data for a realistic location selection process.

## 🚀 Technologies Used

* **HTML5:** Structure and content.
* **Tailwind CSS:** Utility-first framework for rapid and responsive styling.
* **Vanilla JavaScript (ES6+):** All interactive logic, including carousel control, authentication handling, Local Storage management, and UI rendering.
* **Local Storage:** Used for client-side persistence of user data (`AUTH_STATE_KEY`, `SAVED_BIKES_KEY`, `BOOKED_BIKE_KEY`).

## ⚠️ Security Warning (For Developers)

The authentication logic in this file is purely for demonstration and **is not secure**. Sensitive information like passwords are saved directly in the browser's `localStorage` for functional simplicity.

```javascript
// *** SECURITY WARNING: Using localStorage for sensitive data (passwords) is NOT secure. 
// This method is only used here to provide the requested front-end functionality without a server/database. ***
const AUTH_STATE_KEY = 'palaBikesUser';
