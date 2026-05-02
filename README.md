# 🌿 Ahara Mithra

**Ahara Mithra** (meaning "Food Friend" in Sanskrit) is a Smart Food Waste Management System built to bridge the gap between surplus high-quality food and those in need. It provides a real-time technology platform that connects verified food donors (restaurants/hotels) directly with NGOs on the ground.

This project is a fully functional **frontend prototype** built entirely with vanilla HTML, CSS, and JavaScript.

## 🚀 Features

- **Single Page Application (SPA):** Custom-built client-side routing for lightning-fast page transitions without browser reloads.
- **Role-Based Access Control (RBAC):** Distinct dashboards and capabilities based on user roles:
  - **Donors:** Can instantly post surplus food, set expiry times, and manage active listings.
  - **NGOs:** Can view a real-time feed of available food, filter by type, and claim donations before they expire.
  - **Admins:** Have access to a comprehensive dashboard to monitor platform statistics, manage users, and view incoming messages.
- **Dynamic Urgency Tracking:** The system automatically highlights food posts in orange if they are expiring within 2 hours, ensuring NGOs prioritize urgent pickups.
- **State Management:** Complex application state (Users, Food Posts, and Contact Messages) is managed efficiently in-memory.
- **Premium UI/UX:** A custom design system built with vanilla CSS featuring glassmorphism, responsive grids, staggered card animations, interactive form validation, and toast notifications.

## 🛠️ Technology Stack

- **HTML5** (Semantic structure)
- **CSS3** (Custom variables, flexbox/grid, keyframe animations, responsive design)
- **Vanilla JavaScript** (ES6+, DOM manipulation, state management)
- **Phosphor Icons** (Vector iconography)
- **Google Fonts** (DM Sans, Playfair Display)

## 💻 How to Run Locally

Because this project is built entirely as a single file with no build steps or backend dependencies, it is incredibly easy to run:

1. Clone this repository or download the source code.
2. Double-click the `ahara_mithra.html` file to open it in your web browser (Chrome, Firefox, Safari, Edge, etc.).
3. No local server required!

## 🔐 Demo Accounts

The platform is designed to be invite-only to prevent fraudulent activity. You can log in using the following hardcoded demo accounts:

| Role | Username | Password |
| :--- | :--- | :--- |
| **Donor** | `grandhotel` | `donor@123` |
| **NGO** | `hopefound` | `ngo@123` |
| **Admin** | `admin` | `admin@secure` |

## 📸 Screenshots

*(You can add screenshots here later by replacing these placeholders!)*

- **Home Page:** Showcase the hero section and live statistics.
- **NGO Dashboard:** Show the real-time food feed with urgent badges.
- **Admin Panel:** Show the user management table and message center.

## 🤝 Contact & Contributing

This project is a frontend prototype. Future iterations will involve integrating a backend service (like Node.js or Firebase) for persistent database storage and real-time WebSocket updates.

Feel free to fork this project, submit pull requests, or use it as inspiration!
