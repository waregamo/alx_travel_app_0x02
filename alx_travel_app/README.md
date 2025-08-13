# ALX Travel App 0x02 – Chapa Payment Integration

## Objective
Integrate the **Chapa API** for handling secure online payments in a Django-based travel booking application.  
The integration enables users to make bookings and pay securely via Chapa, with payment status tracking and email confirmations.

---

## Features
- **Payment Initiation** – Triggered when a booking is made.
- **Secure API Calls** – Uses Chapa's API for payment processing.
- **Payment Status Tracking** – Payments marked as Pending, Completed, or Failed.
- **Email Notifications** – Sent upon successful payment (using Celery for background tasks).
- **Error Handling** – Graceful handling of failed transactions.
- **Environment Variables** – Stores API keys securely.

---

## Setup Instructions

### 1. Duplicate Project
Clone the existing `alx_travel_app_0x01` project into a new directory named `alx_travel_app_0x02`:
```bash
cp -r alx_travel_app_0x01 alx_travel_app_0x02
cd alx_travel_app_0x02






