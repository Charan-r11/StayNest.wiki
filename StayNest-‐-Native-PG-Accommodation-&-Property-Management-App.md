# Welcome to the StayNest wiki!

StayNest is a complete, native application for discovering and managing Paying Guest (PG) accommodations, built with **Kotlin**, **Jetpack Compose**, **Material 3**, **Navigation Compose**, and a maintainable **MVVM Architecture**.

---

## 🌟 App Roles & Features

StayNest provides role-tailored user experiences for three distinct user types:

### 1. 🏠 Resident Experience
- **Sign Up / Sign In**: Email/Password, Firebase Phone Auth, and secure server-side Email OTP.
- **PG Discovery**: Neighbourhood search, filters for rent range, room sharing types, amenities (WiFi, AC, Food, Gym), and safety features (CCTV, Guards, Biometric Gate).
- **Sorting & Property Details**: Sort by rent or rating, view detailed rules and room pricing.
- **Saved PGs & Visits**: Save favorite properties, schedule PG visits with preferred time slots, and manage room reservation requests.
- **Maintenance Ticket System ("Raise a Ticket")**:
  - Submit maintenance requests with issue title, room number, category (Plumbing, Electrical, Cleaning, Appliance), priority (Low, Medium, High, Urgent), and detailed description.
  - Automatically attaches signed-in resident's identity and timestamp.
  - Real-time ticket queue tracking with status timeline history updated live by maintenance staff.

### 2. 🏢 Property Owner Experience
- **Live Dashboard**: Summary cards for total properties, available rooms/beds, pending visit tours, pending reservations, and open maintenance tickets.
- **Property & Room Management**: Add/Edit PG listings, addresses, amenities, pricing, rules, and manage individual room units.
- **Bookings & Reviews**: Confirm or cancel visit requests and room reservations, inspect waitlist requests and resident reviews.
- **Maintenance Staff Access Control**: Add staff by email or phone number; approve or revoke operational access with server-side enforcement.
- **CSV Reports & Export**: Export property occupancy and maintenance summary reports directly as `.csv` files.

### 3. 🛠️ Maintenance Staff Experience
- **Operational Access Control**: Requires property owner approval before accessing operational data. Unapproved staff are directed to an access restriction screen with sign-out.
- **Real-Time Ticket Queue**: Live queue of resident tickets displaying requester info, property/room, priority, and description.
- **Status Updates with Audit Trail**: Update status (`OPEN`, `IN_PROGRESS`, `SCHEDULED`, `COMPLETED`, `CANCELLED`) with custom notes. Automatically records who updated it and when. Updates appear instantly on the resident's device.
- **Preventive Maintenance & Housekeeping**: Schedule and complete recurring service tasks (water tank cleaning, fire extinguisher checks) and room housekeeping tasks.
- **Inventory & Alerts**: Track spare parts (bulbs, valves, filters) with low-inventory threshold indicators and resolve operational alerts.
- **CSV Export**: Export maintenance ticket resolution logs.

---

## 🔒 Backend, Security & Cloud Functions
